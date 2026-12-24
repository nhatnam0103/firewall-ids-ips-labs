# Thực hành cấu hình Custom Rules và kiểm thử IDS/IPS với Suricata

## 1. Tổng quan dự án

Dự án tập trung vào việc triển khai và kiểm thử khả năng phát hiện, cảnh báo và ngăn chặn lưu lượng HTTP của **Suricata IDS/IPS** thông qua các quy tắc phát hiện tùy chỉnh (Custom Rules).

Môi trường thực hành sử dụng Kali Linux để xây dựng Web Server giả lập và Windows Server đóng vai trò máy khách. Từ đó, mô phỏng các hoạt động truy cập HTTP và tải xuống tệp thực thi `.exe` nhằm đánh giá khả năng giám sát và phản ứng của Suricata.

**Các nội dung chính:**

- Xây dựng Web Server giả lập bằng Python trên Kali Linux.
- Kiểm tra kết nối và giám sát lưu lượng HTTP giữa Client và Server.
- Xây dựng Custom Rules để phát hiện các yêu cầu HTTP cụ thể.
- Phát hiện yêu cầu tải xuống tệp có phần mở rộng `.exe`.
- Kiểm thử hành động `drop` nhằm ngăn chặn lưu lượng đáng ngờ.
- Kiểm tra cảnh báo và danh sách địa chỉ IP bị chặn trên giao diện Suricata.

## 2. Môi trường triển khai

| Thành phần | Vai trò | Địa chỉ IP |
|---|---|---|
| Kali Linux | Web Server giả lập | `192.168.10.100` |
| Windows Server | Client kiểm thử | `192.168.30.100` |
| pfSense/OPNsense + Suricata | Firewall, IDS/IPS | Theo cấu hình Lab |

**Công nghệ và công cụ sử dụng:**

- Suricata IDS/IPS.
- pfSense/OPNsense.
- Kali Linux.
- Windows Server.
- Python 3 HTTP Server.
- `tcpdump` để bắt và phân tích gói tin.
- Custom Rules theo cú pháp Suricata.

## 3. Xây dựng Web Server giả lập

### 3.1. Khởi tạo cấu trúc thư mục

Trên Kali Linux, tạo thư mục `lab-site` để lưu trữ nội dung của Web Server giả lập.

Cấu trúc thư mục:

```text
Desktop/
└── lab-site/
    ├── index.html
    └── lab/
        └── demo
```

Trong đó:

- `index.html`: Trang nội dung mặc định của Web Server.
- `lab/demo`: Tệp mẫu phục vụ kiểm thử truy cập một đường dẫn URL cụ thể.
- `update.exe`: Tệp được bổ sung trong quá trình kiểm thử kịch bản tải xuống.

Nội dung mẫu của `index.html`:

```text
fake target - lesson demo
```

Nội dung tệp `demo`:

```text
ok
```

**Ảnh minh chứng:**

![Cấu trúc thư mục Web Server giả lập](images/01-fake-webserver-directory.png)

### 3.2. Khởi động Web Server

Sử dụng Python 3 để khởi chạy HTTP Server tại cổng `8080`, cho phép dịch vụ lắng nghe trên tất cả các giao diện mạng.

Lệnh thực thi:

```bash
sudo python3 -m http.server 8080 --bind 0.0.0.0
```

Sau khi khởi động thành công, Web Server có thể tiếp nhận các yêu cầu HTTP từ những thiết bị có khả năng kết nối đến Kali Linux.

**Ảnh minh chứng:**

![Khởi động Python HTTP Server](images/02-python-http-server.png)

## 4. Kiểm tra kết nối và lưu lượng HTTP ban đầu

### 4.1. Kiểm tra truy cập từ Windows Server

Từ Windows Server, gửi yêu cầu HTTP đến Web Server trên Kali Linux:

```powershell
Invoke-WebRequest http://192.168.10.100:8080/
```

Có thể sử dụng trình duyệt để truy cập trực tiếp:

```text
http://192.168.10.100:8080/
```

Kiểm tra khả năng truy cập thư mục `lab`:

```text
http://192.168.10.100:8080/lab/
```

Nếu kết nối thành công, trình duyệt hiển thị nội dung trang hoặc danh sách thư mục tương ứng.

**Ảnh minh chứng:**

![Windows Server truy cập Web Server Kali Linux](images/03-client-http-access.png)

### 4.2. Giám sát lưu lượng bằng tcpdump

Trên Kali Linux, sử dụng `tcpdump` để theo dõi lưu lượng HTTP tại cổng `8080`.

```bash
sudo tcpdump -i any -nn 'tcp port 8080'
```

Có thể giới hạn việc theo dõi theo địa chỉ IP của máy Windows Server:

```bash
sudo tcpdump -i any -nn 'host 192.168.30.100 and tcp port 8080'
```

Thông qua kết quả bắt gói tin, xác nhận các kết nối TCP và lưu lượng HTTP được gửi từ Windows Server đến Web Server giả lập.

**Ảnh minh chứng:**

![tcpdump ghi nhận lưu lượng HTTP](images/04-tcpdump-http-traffic.png)

## 5. Cấu hình Custom Rules trên Suricata

### 5.1. Truy cập khu vực cấu hình luật

Trên giao diện quản trị pfSense/OPNsense, truy cập khu vực cấu hình Suricata:

```text
Services > Suricata > Interface Settings > LAN > Rules
```

Tại danh mục `custom.rules`, tiến hành bổ sung các quy tắc phát hiện và ngăn chặn theo yêu cầu thực hành.

Các luật được thiết kế nhằm kiểm tra những hành vi sau:

1. Phát hiện yêu cầu HTTP GET sử dụng curl từ Windows Server.
2. Phát hiện truy cập đến đường dẫn `/lab/demo`.
3. Phát hiện yêu cầu tải xuống tệp có phần mở rộng `.exe`.
4. Ngăn chặn yêu cầu tải xuống tệp `.exe` bằng hành động `drop`.

### 5.2. Nội dung Custom Rules

**Rule 1 – Phát hiện yêu cầu HTTP sử dụng curl**

```suricata
alert http 192.168.30.100 any -> 192.168.10.100 8080 (msg:"Detect WinServer curl to Kali fake web server"; flow:established,to_server; http.method; content:"GET"; http.user_agent; content:"curl/"; startswith; classtype:misc-activity; sid:1000001; rev:1;)
```

- Hành động: `alert`.
- Nguồn: Windows Server `192.168.30.100`.
- Đích: Kali Linux `192.168.10.100`, cổng `8080`.
- Điều kiện: Yêu cầu HTTP GET có User-Agent bắt đầu bằng `curl/`.
- Mục đích: Ghi nhận hoạt động truy cập HTTP bằng công cụ curl.

**Rule 2 – Phát hiện truy cập đường dẫn `/lab/demo`**

```suricata
alert http any any -> 192.168.10.100 8080 (msg:"LAB HTTP GET /lab/demo to Kali fake web server"; flow:established,to_server; http.method; content:"GET"; http.uri; content:"/lab/demo"; startswith; classtype:misc-activity; sid:1000020; rev:1;)
```

- Hành động: `alert`.
- Đích: Kali Linux `192.168.10.100`, cổng `8080`.
- Điều kiện: Yêu cầu HTTP GET có URI bắt đầu bằng `/lab/demo`.
- Mục đích: Phát hiện hoạt động truy cập vào đường dẫn được chỉ định.

**Rule 3 – Phát hiện yêu cầu tải xuống tệp EXE**

```suricata
alert http any any -> 192.168.10.100 8080 (msg:"Detect EXE Download"; flow:established,to_server; http.method; content:"GET"; http.uri; content:".exe"; endswith; classtype:misc-activity; sid:1000040; rev:1;)
```

- Hành động: `alert`.
- Điều kiện: Yêu cầu HTTP GET có URI kết thúc bằng `.exe`.
- Mục đích: Ghi nhận các yêu cầu truy cập đến tài nguyên có phần mở rộng `.exe`.

**Rule 4 – Chặn yêu cầu tải xuống tệp EXE**

```suricata
drop http any any -> 192.168.10.100 8080 (msg:"BLOCK vi thay EXE download"; flow:established,to_server; http.method; content:"GET"; http.uri; content:".exe"; endswith; classtype:misc-activity; sid:1000050; rev:1;)
```

- Hành động: `drop`.
- Điều kiện: Yêu cầu HTTP GET có URI kết thúc bằng `.exe`.
- Mục đích: Ngăn chặn lưu lượng phù hợp với điều kiện của luật khi Suricata hoạt động ở chế độ IPS inline.

**Lưu ý:** Các luật trên nhận diện yêu cầu HTTP dựa trên phương thức GET và URI, không kiểm tra nội dung thực tế của tệp để xác định mã độc. Do đó, đây là kịch bản kiểm thử chặn theo phần mở rộng tệp, không phải cơ chế phân tích mã độc.

**Ảnh minh chứng:**

![Cấu hình Custom Rules trên Suricata](images/05-suricata-custom-rules.png)

### 5.3. Lưu cấu hình và kích hoạt luật

Sau khi bổ sung các luật:

- Kiểm tra nội dung và SID của từng quy tắc.
- Lưu cấu hình.
- Áp dụng hoặc tải lại bộ luật theo giao diện quản trị.
- Kiểm tra trạng thái hoạt động của Suricata trên giao diện LAN.

**Ảnh minh chứng:**

![Trạng thái cấu hình và kích hoạt Suricata](images/06-suricata-rule-status.png)

## 6. Kiểm thử hoạt động của hệ thống

### 6.1. Kịch bản 1 – Phát hiện truy cập đường dẫn `/lab/demo`

**Mục tiêu:** Kiểm tra khả năng nhận diện yêu cầu HTTP GET truy cập vào đường dẫn được xác định trước.

**Thực hiện:**

Từ Windows Server, truy cập:

```text
http://192.168.10.100:8080/lab/demo
```

**Kết quả ghi nhận:**

Suricata ghi nhận cảnh báo tương ứng với luật `LAB HTTP GET /lab/demo to Kali fake web server`.

Thông tin sự kiện:

| Thuộc tính | Giá trị |
|---|---|
| Mô tả cảnh báo | `LAB HTTP GET /lab/demo to Kali fake web server` |
| GID:SID | `1:1000020` |
| Priority | `3` |
| Giao thức | TCP |
| Source IP | `192.168.30.100` |
| Destination IP | `192.168.10.100` |
| Destination Port | `8080` |

Kết quả cho thấy Suricata có thể nhận diện yêu cầu HTTP truy cập đến URI đã được xác định trong Custom Rules và ghi nhận sự kiện trên hệ thống Alerts.

**Ảnh minh chứng:**

![Suricata phát hiện truy cập /lab/demo](images/07-alert-http-lab-demo.png)

### 6.2. Kịch bản 2 – Phát hiện và ngăn chặn tải xuống tệp EXE

**Mục tiêu:** Kiểm tra khả năng phát hiện yêu cầu tải xuống tệp `.exe` và thực hiện hành động ngăn chặn thông qua luật IPS.

#### Bước 1: Chuẩn bị tệp kiểm thử

Bổ sung tệp `update.exe` vào thư mục `lab` trên Kali Linux.

Cấu trúc thư mục sau khi bổ sung:

```text
lab-site/
└── lab/
    ├── demo
    └── update.exe
```

Đây là tệp phục vụ kiểm thử, không đại diện cho một mẫu mã độc thực tế.

#### Bước 2: Thực hiện yêu cầu tải xuống

Trên Windows Server, truy cập:

```text
http://192.168.10.100:8080/lab/
```

Tại giao diện danh sách thư mục, xác nhận sự xuất hiện của tệp `update.exe`, sau đó thực hiện yêu cầu tải tệp.

**Ảnh minh chứng:**

![Danh sách thư mục chứa update.exe](images/08-exe-file-directory.png)

![Windows Server thực hiện yêu cầu tải update.exe](images/09-exe-download-request.png)

#### Bước 3: Kiểm tra cảnh báo trên Suricata

Khi Windows Server gửi yêu cầu HTTP GET đến tài nguyên `update.exe`, Suricata kiểm tra lưu lượng dựa trên các Custom Rules đã cấu hình.

Các sự kiện cần ghi nhận:

| Luật | SID | Hành động | Mục đích |
|---|---:|---|---|
| Detect EXE Download | 1000040 | Alert | Phát hiện yêu cầu tải tệp `.exe` |
| BLOCK vi thay EXE download | 1000050 | Drop | Ngăn chặn lưu lượng phù hợp với điều kiện luật |

Kết quả trên giao diện Alerts cho thấy các luật tương ứng được kích hoạt khi xuất hiện yêu cầu tải xuống tệp thực thi.

**Ảnh minh chứng:**

![Suricata ghi nhận cảnh báo và luật Drop](images/10-alert-exe-download.png)

#### Bước 4: Kiểm tra danh sách Blocks

Truy cập tab `Blocks` trên giao diện Suricata để kiểm tra thông tin chặn.

Thông tin ghi nhận:

| Thuộc tính | Giá trị |
|---|---|
| Blocked IP | `192.168.30.100` |
| Block Rule GID:SID | `1:1000050` |
| Mô tả | `BLOCK vi thay EXE download` |

Kết quả này cho thấy địa chỉ IP của máy Windows Server đã được ghi nhận trong danh sách chặn tương ứng với luật kiểm thử.

**Ảnh minh chứng:**

![Suricata Blocks ghi nhận địa chỉ IP bị chặn](images/11-suricata-blocks.png)

## 7. Tổng kết và đánh giá

### 7.1. Kết quả đạt được

Thông qua quá trình triển khai và kiểm thử, dự án đã thực hiện được các nội dung sau:

- Xây dựng thành công Web Server giả lập trên Kali Linux bằng Python 3.
- Kiểm tra khả năng giao tiếp HTTP giữa Windows Server và Kali Linux.
- Sử dụng `tcpdump` để quan sát lưu lượng TCP/HTTP.
- Xây dựng các Custom Rules nhằm nhận diện những yêu cầu HTTP theo điều kiện cụ thể.
- Ghi nhận cảnh báo khi Client truy cập đường dẫn `/lab/demo`.
- Kiểm thử khả năng phát hiện yêu cầu tải xuống tệp `.exe`.
- Kiểm tra hành động `drop` và thông tin địa chỉ IP được ghi nhận trong danh sách Blocks.

### 7.2. Đánh giá

Suricata cung cấp khả năng giám sát lưu lượng mạng và phát hiện các hoạt động phù hợp với những điều kiện được định nghĩa trong Custom Rules.

Việc kết hợp các luật `alert` và `drop` giúp minh họa hai chức năng quan trọng của hệ thống:

- **IDS:** Phát hiện và ghi nhận các hoạt động đáng chú ý thông qua cảnh báo.
- **IPS:** Ngăn chặn lưu lượng phù hợp với luật khi được triển khai trong môi trường inline và cấu hình đúng chế độ IPS.

Qua bài thực hành, có thể thấy việc xây dựng Custom Rules giúp quản trị viên chủ động bổ sung các điều kiện giám sát phù hợp với đặc điểm và yêu cầu bảo vệ của hệ thống mạng.

### 7.3. Hướng phát triển

- Xây dựng thêm các luật phát hiện hành vi truy cập bất thường.
- Mở rộng kiểm thử với nhiều loại giao thức và dịch vụ mạng.
- Kết hợp Suricata với hệ thống SIEM như Wazuh để tập trung hóa và phân tích cảnh báo.
- Tối ưu luật nhằm hạn chế cảnh báo sai và nâng cao hiệu quả giám sát.

## 8. Cấu trúc thư mục

```text
suricata-custom-rules/
├── README.md
├── custom.rules
└── images/
    ├── 01-fake-webserver-directory.png
    ├── 02-python-http-server.png
    ├── 03-client-http-access.png
    ├── 04-tcpdump-http-traffic.png
    ├── 05-suricata-custom-rules.png
    ├── 06-suricata-rule-status.png
    ├── 07-alert-http-lab-demo.png
    ├── 08-exe-file-directory.png
    ├── 09-exe-download-request.png
    ├── 10-alert-exe-download.png
    └── 11-suricata-blocks.png
```

Tệp `custom.rules` lưu trữ các quy tắc phát hiện tùy chỉnh được sử dụng trong bài thực hành.

---

**Lưu ý về phạm vi kiểm thử:** Kết quả chặn cần được đánh giá trong đúng chế độ triển khai IPS inline. Việc một địa chỉ IP xuất hiện trong tab Blocks là bằng chứng hệ thống ghi nhận hành động chặn theo cơ chế cấu hình, nhưng không nên chỉ dựa vào đó để kết luận toàn bộ phiên tải xuống đã bị ngăn chặn. Cần đối chiếu thêm kết quả tải tệp trên Client và lưu lượng thực tế để xác nhận hiệu quả chặn.
