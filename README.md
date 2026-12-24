# FIREWALL & IDS/IPS SECURITY LABS

## 1. Giới thiệu

Repository này tổng hợp các bài thực hành về triển khai và cấu hình hệ thống bảo mật mạng, tập trung vào giải pháp tường lửa (Firewall), lọc lưu lượng mạng, lọc tên miền (DNS Filtering) và hệ thống phát hiện/ngăn chặn xâm nhập (IDS/IPS).

Các bài thực hành được triển khai trong môi trường mạng ảo hóa, nhằm tìm hiểu nguyên lý hoạt động, khả năng cấu hình và hiệu quả bảo vệ của các giải pháp bảo mật khi đối mặt với những tình huống truy cập và lưu lượng mạng đáng ngờ.

## 2. Danh sách bài thực hành

| STT | Bài thực hành | Nội dung chính | Công nghệ |
|---|---|---|---|
| 01 | [pfSense Security Gateway](./pfsense-security-gateway/) | Triển khai Firewall, cấu hình chính sách lọc lưu lượng, DNS Filtering bằng pfBlockerNG và tích hợp Suricata IDS/IPS. | pfSense, pfBlockerNG, Suricata |
| 02 | [Suricata Custom Rules](./suricata-custom-rules/) | Xây dựng luật phát hiện truy cập HTTP, nhận diện hành vi tải tệp thực thi và kiểm thử khả năng ngăn chặn của Suricata. | Suricata, Kali Linux, Windows Server |

## 3. Mục tiêu thực hiện

- Triển khai và cấu hình hệ thống Firewall để kiểm soát lưu lượng mạng.
- Xây dựng chính sách lọc truy cập và kiểm soát các kết nối giữa các phân vùng mạng.
- Cấu hình DNS Filtering nhằm hạn chế truy cập đến các tên miền không mong muốn.
- Tích hợp và triển khai hệ thống IDS/IPS để giám sát, phát hiện và ngăn chặn lưu lượng đáng ngờ.
- Xây dựng các luật phát hiện tùy chỉnh (Custom Rules) phù hợp với từng kịch bản kiểm thử.
- Thực hiện mô phỏng các tình huống truy cập và kiểm tra hiệu quả của các giải pháp bảo mật thông qua cảnh báo, nhật ký và kết quả thực tế.

## 4. Môi trường và công nghệ sử dụng

| Thành phần | Công nghệ |
|---|---|
| Nền tảng ảo hóa mạng | PNETLab, VMware |
| Firewall | pfSense |
| DNS Filtering | pfBlockerNG |
| IDS/IPS | Suricata |
| Máy kiểm thử | Kali Linux |
| Máy khách và máy chủ | Windows Server, Linux |
| Phân tích và xác minh | WebGUI, CLI, Syslog, Security Alerts |

## 5. Kỹ năng thể hiện

- Triển khai và quản trị hệ thống Firewall.
- Cấu hình và kiểm soát chính sách truy cập mạng.
- Thiết lập cơ chế lọc tên miền bằng DNSBL.
- Cấu hình và quản lý tập luật IDS/IPS.
- Phân tích cảnh báo và nhật ký sự kiện an ninh mạng.
- Xây dựng Custom Rules và kiểm thử khả năng phát hiện/ngăn chặn.
- Mô phỏng tình huống và đánh giá hiệu quả của các biện pháp bảo mật.

## 6. Cấu trúc Repository

```text
firewall-ids-ips-labs/
│
├── README.md
│
├── pfsense-security-gateway/
│   ├── README.md
│   ├── screenshots/
│   └── configs/
│
└── suricata-custom-rules/
    ├── README.md
    ├── screenshots/
    └── configs/
```

## 7. Kết quả thực hiện

Các bài thực hành tập trung vào việc triển khai giải pháp bảo mật, mô phỏng tình huống kiểm thử và xác minh kết quả thông qua các bằng chứng thực tế như:

- Trạng thái hoạt động và cấu hình của hệ thống Firewall.
- Kết quả lọc và chặn truy cập tên miền bằng pfBlockerNG.
- Cảnh báo phát hiện lưu lượng đáng ngờ từ Suricata.
- Kết quả thực thi các luật IDS/IPS tùy chỉnh.
- Nhật ký và thông tin xác minh các hành động ngăn chặn.

---

**Ghi chú:** Repository được xây dựng nhằm phục vụ mục đích học tập, nghiên cứu và thực hành an toàn thông tin trong môi trường mạng mô phỏng.
