# 02 – SYSTEM ARCHITECTURE (KIẾN TRÚC HỆ THỐNG)

## 1. Kiến trúc tổng thể (Lab Topology)
Hệ thống được xây dựng trên máy chủ vật lý Windows 11 Home (Intel Core i5-12500H, 16 GB RAM) sử dụng VMware Workstation để chạy các máy ảo Linux/Windows trong phân vùng mạng cô lập.

```
+-----------------------------------------------------------------------------------+
|                        WINDOWS 11 HOME (PHYSICAL HOST)                            |
|                  CPU: i5-12500H | RAM: 16 GB | VMware Workstation                 |
|                  VMnet1 Host Adapter IP: 192.168.179.1/24                         |
+-----------------------------------------------------------------------------------+
                 │                                              │
                 │ HTTPS (TCP 443) / SSH (TCP 22)               │ Agent Channels
                 ▼                                              ▼ (Planned Phase 03+)
+-----------------------------------------+    +------------------------------------+
|       WAZUH SERVER (All-in-One)         |    |     MONITORED ENDPOINTS (LAB)      |
|  OS: Ubuntu Server 24.04.5 LTS          |    |  - Linux Endpoint (Ubuntu Server)  |
|  Spec: 4 vCPU | 8 GB RAM | 69 GiB LVM   |    |  - Windows Endpoint + Sysmon       |
|  VMnet1 (ens33): 192.168.179.10/24      |    |                                    |
|  VMnet8 (ens34): 192.168.253.129/24     |    |  [ Wazuh Agent ]                   |
+-----------------------------------------+    +------------------+-----------------+
                                                                  │
                                  Enrollment (TCP 1515) ──────────┤
                                  Events/Logs (TCP 1514) ─────────┘
```

---

## 2. Kiến trúc nội bộ Wazuh SIEM (All-in-One)
Trên máy ảo `wazuh-server`, cả 4 thành phần cốt lõi của Wazuh 4.14.10 được triển khai tích hợp và giao tiếp nội bộ bảo mật qua SSL/TLS:

1. **Wazuh Manager**:
   - Đóng vai trò bộ não xử lý trung tâm.
   - Các daemon trọng yếu:
     - `wazuh-authd` (Port `1515/TCP`): Tiếp nhận yêu cầu đăng ký (enrollment) và cấp khóa xác thực cho Agent mới.
     - `wazuh-remoted` (Port `1514/TCP`): Duy trì kết nối mã hóa với các Agent để nhận log sự kiện liên tục.
     - `wazuh-analysisd`: Giải mã (Decode) log thô, đối chiếu với bộ Detection Rules và sinh ra Alert (JSON).
     - `wazuh-apid` (Port `55000/TCP`): Cung cấp REST API phục vụ quản trị và truy vấn từ Dashboard.
2. **Filebeat**:
   - Đọc dữ liệu cảnh báo từ `alerts.json` của Wazuh Manager, định dạng và chuyển tiếp an toàn vào Wazuh Indexer.
3. **Wazuh Indexer (OpenSearch Core)**:
   - Lắng nghe tại `127.0.0.1:9200` (REST API) và `9300` (Node transport).
   - Lưu trữ, đánh chỉ mục (indexing) toàn bộ sự kiện bảo mật để truy vấn tốc độ cao.
   - Quản lý cơ sở dữ liệu xác thực `internal_users` (bảo vệ bằng OpenSearch Security Plugin).
4. **Wazuh Dashboard (OpenSearch Dashboards)**:
   - Tiến trình Node.js lắng nghe tại `0.0.0.0:443` (HTTPS).
   - Cung cấp giao diện Web cho SOC Analyst phân tích cảnh báo, kiểm tra trạng thái Agent, săn tìm mối đe dọa (Threat Hunting) và ánh xạ MITRE ATT&CK.

---

## 3. Luồng dữ liệu giám sát (SOC Data Pipeline)
Mọi sự kiện an ninh đi qua chuỗi xử lý chuẩn xác:

$$\text{Endpoint Log Source} \xrightarrow{\text{Agent}} \text{Wazuh Manager (1514)} \xrightarrow{\text{Decoders + Rules}} \text{Alert (JSON)} \xrightarrow{\text{Filebeat}} \text{Wazuh Indexer (9200)} \xrightarrow{\text{API}} \text{Wazuh Dashboard (443)} \to \text{SOC Analyst}$$

---

## 4. Quản trị tài nguyên & Độ tin cậy
- **LVM Storage Management**: Root Logical Volume (`/dev/ubuntu-vg/ubuntu-lv`) được mở rộng từ ~39 GiB lên ~69 GiB để tránh tình trạng OpenSearch chạm ngưỡng `disk watermark` (khóa ghi index khi ổ đĩa đầy).
- **Memory Allocation**: Phân bổ 8 GB RAM cho `wazuh-server` (trong đó JVM Heap của Indexer và tiến trình Manager chiếm phần lớn) trên tổng số 16 GB RAM vật lý, để lại đủ quỹ RAM cho Windows Host và các Endpoint VM ở các giai đoạn tiếp theo.
