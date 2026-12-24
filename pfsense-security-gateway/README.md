# PFSENSE SECURITY GATEWAY

## 1. Tổng quan dự án

### 1.1. Giới thiệu

Dự án triển khai hệ thống tường lửa pfSense trong môi trường mạng ảo hóa, kết hợp các giải pháp bảo mật bổ sung nhằm tăng cường khả năng kiểm soát lưu lượng và bảo vệ hệ thống mạng nội bộ.

Các thành phần chính được triển khai bao gồm:

- **pfSense Firewall:** Đóng vai trò cổng bảo mật trung tâm, kiểm soát lưu lượng mạng giữa các giao diện và áp dụng các chính sách truy cập.
- **pfBlockerNG:** Hỗ trợ lọc địa chỉ IP và tên miền, triển khai cơ chế DNSBL để hạn chế truy cập đến các tên miền nằm trong danh sách chặn.
- **Suricata IDS/IPS:** Giám sát lưu lượng mạng, phát hiện các hoạt động đáng ngờ và áp dụng các quy tắc bảo mật tùy chỉnh.

### 1.2. Mục tiêu

- Triển khai pfSense làm Firewall Gateway trong mô hình mạng mô phỏng.
- Cấu hình các giao diện mạng và chính sách lọc lưu lượng.
- Triển khai DNS Resolver và DHCP Server phục vụ mạng nội bộ.
- Cấu hình pfBlockerNG để lọc địa chỉ IP và chặn truy cập tên miền bằng DNSBL.
- Tích hợp Suricata nhằm giám sát lưu lượng mạng và phát hiện các hoạt động đáng ngờ.
- Xây dựng và kiểm thử các quy tắc phát hiện tùy chỉnh trên Suricata.
- Xác minh hiệu quả của các giải pháp thông qua cảnh báo và kết quả kiểm thử thực tế.

## 2. Môi trường triển khai

| Thành phần | Thông tin |
|---|---|
| Nền tảng ảo hóa | PNETLab |
| Hệ điều hành Firewall | pfSense 2.7.0-RELEASE |
| Firewall | pfSense |
| DNS Filtering | pfBlockerNG |
| IDS/IPS | Suricata |
| Máy chủ nội bộ | Windows Server, Linux |
| Giao diện quản trị | pfSense WebGUI và CLI |

## 3. Mô hình mạng

### 3.1. Sơ đồ topology

Mô hình sử dụng pfSense làm thiết bị bảo mật trung tâm, kết nối với mạng bên ngoài và các máy chủ nội bộ thông qua các giao diện mạng riêng biệt.

Các giao diện được sử dụng:

- **WAN (vtnet0):** Kết nối pfSense với mạng bên ngoài thông qua Net Cloud0.
- **LAN (vtnet1):** Kết nối với phân vùng mạng nội bộ.
- **OPT1 (vtnet2):** Kết nối với một phân vùng mạng hoặc máy chủ nội bộ bổ sung.

![Sơ đồ topology mạng](images/01-network-topology.png)

### 3.2. Các thành phần trong mô hình

| Thiết bị | Vai trò |
|---|---|
| pfSense | Firewall Gateway và trung tâm quản lý bảo mật |
| Winserver | Máy chủ nội bộ phục vụ kiểm thử |
| Linux | Máy chủ Linux trong mô hình |
| Net Cloud0 | Kết nối mạng bên ngoài |

## 4. Triển khai pfSense Firewall

### 4.1. Cài đặt và cập nhật hệ thống

Triển khai pfSense trên PNETLab, kiểm tra trạng thái các giao diện mạng và phiên bản hệ điều hành.

Thực hiện cập nhật từ phiên bản pfSense 2.6.0 lên pfSense 2.7.0 thông qua giao diện dòng lệnh.

Lệnh kiểm tra phiên bản:

```bash
cat /etc/version
```

Lệnh kiểm tra và thực hiện quá trình nâng cấp được sử dụng trong môi trường lab:

```bash
pfSense-upgrade -d -c
```

Sau khi cập nhật, kiểm tra lại phiên bản hệ thống để xác nhận quá trình nâng cấp.

![Kiểm tra phiên bản pfSense](images/02-pfsense-interfaces.png)

### 4.2. Truy cập giao diện quản trị

Sau khi hoàn tất cấu hình ban đầu, truy cập WebGUI của pfSense để quản lý hệ thống.

![pfSense Dashboard](images/03-pfsense-dashboard.png)

### 4.3. Cấu hình Firewall Rules

Sử dụng mục Firewall > Rules để quản lý các chính sách lọc gói tin trên từng giao diện mạng.

Các quy tắc được sử dụng nhằm kiểm soát lưu lượng đi vào và đi ra khỏi các phân vùng mạng theo yêu cầu của mô hình.

![Cấu hình Firewall Rules](images/04-firewall-rules.png)

### 4.4. Cấu hình dịch vụ mạng

**DNS Resolver**

Kích hoạt DNS Resolver trên pfSense để cung cấp dịch vụ phân giải tên miền cho các thiết bị nội bộ.

**DHCP Server**

Kích hoạt DHCP Server trên giao diện LAN, cấu hình dải cấp phát địa chỉ IP và chỉ định địa chỉ DNS Server cho các máy khách.

Các thông số cần được đối chiếu với cấu hình thực tế trong mô hình trước khi công bố.

![Cấu hình DNS Resolver](images/05-dns-resolver.png)

## 5. Triển khai pfBlockerNG

### 5.1. Giới thiệu

pfBlockerNG là gói mở rộng được tích hợp trên pfSense, hỗ trợ lọc địa chỉ IP và tên miền dựa trên các danh sách được cấu hình.

Trong dự án này, pfBlockerNG được sử dụng để triển khai DNSBL (DNS-based Blackhole List), phục vụ việc hạn chế truy cập đến các tên miền được xác định trước.

### 5.2. Cấu hình pfBlockerNG

Cài đặt và kích hoạt pfBlockerNG, sau đó cấu hình các thành phần cần thiết:

- Kích hoạt chức năng pfBlockerNG.
- Cấu hình giao diện áp dụng chính sách lọc IP.
- Thiết lập DNSBL và các thông số liên quan.
- Cấu hình danh sách tên miền cần chặn.
- Thực hiện cập nhật danh sách chặn.

![Cấu hình pfBlockerNG](images/06-pfblockerng-settings.png)

### 5.3. Cấu hình DNSBL

DNSBL được triển khai ở chế độ Unbound mode.

Hai nhóm danh sách chặn được xây dựng để phục vụ kiểm thử:

| Nhóm DNSBL | Mục đích | Tên miền kiểm thử |
|---|---|---|
| ADs_Basic | Kiểm tra khả năng chặn tên miền được chỉ định | dantri.com.vn, www.dantri.com.vn |
| BlockYoutubeTestcase | Kiểm tra khả năng chặn nhóm tên miền YouTube | youtube.com, www.youtube.com, m.youtube.com, youtu.be |

Các nhóm được cấu hình hành động Unbound và thiết lập lịch cập nhật phù hợp.

![Cấu hình các nhóm DNSBL](images/07-dnsbl-groups.png)

### 5.4. Kiểm thử DNSBL

Sau khi cấu hình và cập nhật danh sách chặn, tiến hành truy cập các tên miền đã khai báo từ máy khách nội bộ.

**Kết quả ghi nhận:**

- Truy cập dantri.com.vn: Trình duyệt hiển thị trang thông báo bị chặn bởi Network Administrator.
- Truy cập www.youtube.com: Trình duyệt hiển thị trang thông báo bị chặn bởi Network Administrator.

Kết quả cho thấy cơ chế DNSBL đã hoạt động đối với các tên miền được cấu hình trong kịch bản kiểm thử.

![Kết quả kiểm thử DNSBL](images/08-dnsbl-blocking.png)

## 6. Triển khai Suricata IDS/IPS

### 6.1. Giới thiệu

Suricata được tích hợp vào pfSense nhằm bổ sung khả năng giám sát và phát hiện các hoạt động đáng ngờ trên lưu lượng mạng.

Trong dự án này, Suricata được cấu hình trên giao diện WAN, sử dụng các bộ quy tắc phát hiện có sẵn và một số quy tắc tùy chỉnh phục vụ kiểm thử.

### 6.2. Cài đặt và cấu hình

Thực hiện cài đặt gói Suricata trên pfSense, sau đó truy cập Services > Suricata để cấu hình.

Các nội dung cấu hình chính:

- Kích hoạt Suricata trên giao diện WAN.
- Cấu hình các thông số giám sát và ghi nhật ký.
- Kích hoạt chức năng Block Offenders.
- Thiết lập chế độ IPS theo cấu hình Legacy Mode.
- Lựa chọn và cập nhật các bộ quy tắc phát hiện.
- Cấu hình Automatic Flowbit Resolution khi cần thiết.

![Cấu hình Suricata](images/09-suricata-settings.png)

### 6.3. Xây dựng Custom Rules

Bổ sung các quy tắc tùy chỉnh nhằm phát hiện và kiểm thử một số loại lưu lượng cụ thể.

Các quy tắc được sử dụng:

| SID | Nội dung | Hành động |
|---|---|---|
| 1000001 | Phát hiện ICMP Echo Request đi ra mạng ngoài | Alert |
| 1000003 | Phát hiện DNS Query đến tên miền evil-lab.local | Alert |
| 1000003 (rev 2) | Quy tắc thử nghiệm chặn DNS đến 9.9.9.9 với truy vấn evil-lab.local | Drop |

Các quy tắc được lưu trong thư mục `configs/`.

![Cấu hình Suricata Custom Rules](images/10-suricata-rules.png)

### 6.4. Kiểm thử và xác minh

Thực hiện các truy vấn DNS từ máy khách để kiểm tra khả năng phát hiện của Suricata.

Theo báo cáo thực hành, Suricata ghi nhận cảnh báo liên quan đến quy tắc `BLOCK DNS to 9.9.9.9`, với thông tin:

- Địa chỉ nguồn: 192.168.200.131
- Địa chỉ đích: 9.9.9.9
- Giao thức: UDP
- Cổng đích: 53

Các sự kiện được ghi nhận trong mục Services > Suricata > Alerts.

![Suricata Alerts](images/11-suricata-alerts.png)

**Lưu ý về kết quả kiểm thử:** Ping đến 9.9.9.9 không thành công chưa đủ để chứng minh quy tắc DNS đã chặn lưu lượng thành công, vì ping sử dụng ICMP chứ không phải DNS/UDP cổng 53. Cần xác minh thêm bằng truy vấn DNS và nhật ký hoặc bản ghi gói tin tương ứng trước khi kết luận về hiệu quả chặn.

## 7. Tổng kết và đánh giá

### 7.1. Kết quả đạt được

Thông qua quá trình triển khai, dự án đã thực hiện:

- Cài đặt và cấu hình pfSense làm Firewall Gateway.
- Thiết lập các giao diện mạng và chính sách Firewall Rules.
- Kích hoạt DNS Resolver và DHCP Server cho mạng nội bộ.
- Triển khai pfBlockerNG và cấu hình các nhóm DNSBL tùy chỉnh.
- Kiểm thử khả năng chặn truy cập các tên miền đã khai báo.
- Tích hợp Suricata, cấu hình bộ quy tắc và xây dựng Custom Rules.
- Ghi nhận các sự kiện cảnh báo trên giao diện quản trị Suricata.

### 7.2. Kỹ năng đạt được

- Triển khai và quản trị Firewall trên pfSense.
- Cấu hình chính sách kiểm soát lưu lượng mạng.
- Triển khai DNS Filtering bằng pfBlockerNG.
- Cấu hình và quản lý hệ thống IDS/IPS.
- Xây dựng và phân tích các quy tắc phát hiện tùy chỉnh.
- Kiểm thử và xác minh hoạt động của các giải pháp bảo mật mạng.

## 8. Hướng phát triển

- Hoàn thiện các kịch bản kiểm thử và xác minh khả năng chặn của Suricata bằng truy vấn DNS thực tế.
- Mở rộng bộ quy tắc tùy chỉnh để phát hiện các hành vi truy cập bất thường.
- Bổ sung giám sát lưu lượng giữa các phân vùng LAN, WAN và OPT1.
- Tích hợp hệ thống thu thập và phân tích nhật ký tập trung để hỗ trợ giám sát an ninh mạng.

---

**Ghi chú:** Mô hình được xây dựng trong môi trường ảo hóa phục vụ mục đích học tập, nghiên cứu và kiểm thử các giải pháp bảo mật mạng.
