# BÁO CÁO KỸ THUẬT: PHASE 02 – TRIỂN KHAI WAZUH SIEM (ALL-IN-ONE)
**Dự án**: SOC Monitoring Lab  
**Môi trường**: VMware Workstation trên Windows 11 Home  
**Máy chủ giám sát**: `wazuh-server` (Ubuntu Server 24.04 LTS)  
**Tác giả**: Blue Team / SOC Analyst Trainee  
**Trạng thái**: COMPLETED & VERIFIED (PASS)  

---

## 1. TỔNG QUAN & MỤC TIÊU (EXECUTIVE SUMMARY)

Phase 02 tập trung vào việc chuẩn bị hạ tầng hệ điều hành, tối ưu hóa không gian lưu trữ và triển khai cụm giải pháp SIEM mã nguồn mở **Wazuh 4.14.10** theo kiến trúc **All-in-One** trên máy chủ ảo hóa Ubuntu Server.

### Mục tiêu kỹ thuật cốt lõi:
1. **Đánh giá năng lực phần cứng (Pre-deployment Assessment)**: Đảm bảo máy ảo đáp ứng tiêu chuẩn tối thiểu cho Wazuh (vCPU, RAM, Swap, Network, Time Sync).
2. **Tối ưu hóa không gian lưu trữ (LVM Expansion)**: Mở rộng Logical Volume hệ thống từ ~39 GiB lên ~69 GiB để sẵn sàng tiếp nhận, index và lưu trữ log security lâu dài.
3. **Chuẩn bị môi trường hệ thống (System Preparation)**: Cài đặt các gói phụ thuộc cần thiết, kiểm tra đồng bộ thời gian (NTP) và xác thực khả năng kết nối tới kho lưu trữ chính thức của Wazuh.
4. **Triển khai kiến trúc All-in-One**: Cài đặt tích hợp 4 thành phần chính:
   - **Wazuh Indexer**: Công cụ tìm kiếm và phân tích dữ liệu phân tán (dựa trên OpenSearch), lưu trữ và lập chỉ mục security events.
   - **Wazuh Manager**: Bộ não trung tâm phân tích log, so khớp rule detection, quản lý agent và cảnh báo.
   - **Filebeat**: Bộ chuyển tiếp bảo mật, đọc log từ Wazuh Manager và chuyển tiếp có chứng thực SSL/TLS vào Wazuh Indexer.
   - **Wazuh Dashboard**: Giao diện Web trực quan hóa các sự kiện bảo mật, quản trị tập trung.
5. **Nghiệm thu dịch vụ & Xử lý sự cố xác thực (Validation & RCA)**: Kiểm tra thông tuyến mạng Layer 3/4 từ máy chủ vật lý Windows 11, xác minh trạng thái active của các service/daemons và thực hiện quy trình đổi mật khẩu quản trị chuẩn theo khuyến nghị bảo mật.

---

## 2. THÔNG SỐ KIẾN TRÚC & HẠ TẦNG

### 2.1. Phân bổ tài nguyên hệ thống
| Thành phần | Cấu hình máy vật lý | Phân bổ cho VM `wazuh-server` | Đánh giá kỹ thuật |
|---|---|---|---|
| **CPU** | Intel Core i5-12500H (12 Cores / 16 Threads) | 4 vCPU (2 Sockets x 2 Cores) | Đảm bảo khả năng xử lý log đa luồng của Analysisd |
| **RAM** | 16 GB DDR4 | 8 GB RAM (Swap 4 GB) | Đáp ứng JVM Heap cho Indexer (tối thiểu 4 GB) và Manager |
| **Ổ cứng** | NVMe SSD | 80 GB (LVM Root mở rộng ~69 GiB) | Ngăn ngừa rủi ro tràn disk do index dữ liệu |
| **Hệ điều hành** | Windows 11 Home (Host) | Ubuntu Server 24.04.5 LTS (Guest) | Kernel Linux ổn định, tối ưu cho SIEM |

### 2.2. Kiến trúc mạng & Listening Ports
- **Card mạng `ens33` (VMnet1 - Host-only)**: `192.168.179.10/24` (Dải mạng cô lập phục vụ SOC management và Agent communication).
- **Card mạng `ens34` (VMnet8 - NAT)**: `192.168.253.129/24` (Đường ra Internet tải updates, Threat Intelligence feeds).

```
+-----------------------------------------------------------------------------------+
|                              WINDOWS 11 HOST (SOC ANALYST)                        |
|                                IP: 192.168.179.1 (VMnet1)                         |
+-----------------------------------------------------------------------------------+
                                         │
                                         ▼ HTTPS (TCP 443)
+-----------------------------------------------------------------------------------+
|                        WAZUH SERVER (UBUNTU 24.04 LTS)                            |
|                            IP: 192.168.179.10 (VMnet1)                            |
|                                                                                   |
|   ┌───────────────────────────────────────────────────────────────────────────┐   |
|   │                         WAZUH DASHBOARD (TCP 443)                         │   |
|   └─────────────────────────────────────┬─────────────────────────────────────┘   |
|                                         │ HTTPS / REST API                        |
|                                         ▼                                         |
|   ┌─────────────────────────────┐               ┌─────────────────────────────┐   |
|   │     WAZUH INDEXER (9200)    │◄───Filebeat───│     WAZUH MANAGER (1514)    │   |
|   │       (OpenSearch Core)     │  (Forwarding) │    - Remoted / Analysisd    │   |
|   │  - Cluster Health: Green    │               │    - Authd (1515)           │   |
|   │  - Internal Users Security  │               │    - Wazuh API (55000)      │   |
|   └─────────────────────────────┘               └─────────────────────────────┘   |
+-----------------------------------------------------------------------------------+
```

---

## 3. CÁC BƯỚC TRIỂN KHAI CHI TIẾT & TIÊU CHÍ KỸ THUẬT

### 3.1. Bước 1: Pre-deployment Assessment
- **Mục tiêu**: Kiểm tra tính sẵn sàng của hệ điều hành và phần cứng trước khi cài đặt.
- **Thực hiện**:
  - Chụp snapshot máy ảo: `phase-02-pre-wazuh-install`.
  - Xác minh Hostname (`wazuh-server`) và OS (`Ubuntu 24.04.5 LTS`).
  - Kiểm tra CPU (`lscpu`), RAM (`free -h`), Network routing (`ip route`) và UFW firewall (`sudo ufw status verbose`).
- **Kết quả**: Hệ thống ở trạng thái sạch (clean baseline), RAM khả dụng > 5 GB, network route qua NAT gateway hoạt động chuẩn xác, UFW inactive (không chặn port lab nội bộ).

### 3.2. Bước 2: Tối ưu hóa lưu trữ (LVM Storage Optimization)
- **Vấn đề kỹ thuật**: Mặc định Ubuntu Server cài đặt LVM chỉ cấp phát 50% dung lượng đĩa (~39 GiB), trong khi ổ đĩa thực tế là 80 GB. Wazuh Indexer khi lưu log Elasticsearch/OpenSearch có cơ chế `disk watermark` (tự động khóa index khi dung lượng ổ cứng đạt 85-90%). Nếu không mở rộng, hệ thống sẽ gặp sự cố dừng index khi lab chạy lâu.
- **Lệnh thực hiện**:
  ```bash
  sudo lvextend -r -L +30G /dev/ubuntu-vg/ubuntu-lv
  ```
- **Kết quả**:
  - Logical Volume tăng từ `<39.00 GiB` lên `<69.00 GiB`.
  - Filesystem ext4 tự động co giãn trực tuyến (`online resizing`), khả dụng thực tế đạt `58 GiB` (mức sử dụng giảm xuống chỉ còn `11%`).

### 3.3. Bước 3: Chuẩn bị hệ thống & Dependencies
- **Mục tiêu**: Đảm bảo các gói công cụ và đồng bộ thời gian hoàn hảo.
- **Thực hiện**:
  - Cập nhật hệ thống: `sudo apt update && sudo apt upgrade -y`.
  - Kiểm tra điều kiện khởi động lại: `/var/run/reboot-required` -> `NO REBOOT REQUIRED`.
  - Cài đặt dependencies: `curl`, `ca-certificates`, `gnupg`, `apt-transport-https`, `lsb-release`, `jq`, `unzip`.
  - Kiểm tra đồng bộ thời gian (NTP): `timedatectl status` -> `System clock synchronized: yes` và `NTP service: active`.
  - Kiểm tra kết nối tới kho lưu trữ Wazuh: Phân giải DNS `getent ahosts packages.wazuh.com` và kiểm tra HTTPS `curl -fsSI https://packages.wazuh.com/4.14/wazuh-install.sh` trả về `HTTP/2 200`.

### 3.4. Bước 4: Cài đặt Wazuh All-in-One
- **Mục tiêu**: Tự động sinh chứng chỉ SSL/TLS, cài đặt và cấu hình đồng bộ cả 4 thành phần.
- **Thực hiện**:
  ```bash
  cd ~/wazuh-installation
  curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
  sudo bash ./wazuh-install.sh -a
  ```
- **Kết quả**:
  - Script tự động tạo Root CA và chứng chỉ nội bộ cho Indexer, Dashboard, Manager, Filebeat.
  - Cài đặt thành công toàn bộ các gói phần mềm và kích hoạt service.
  - Thông báo hoàn tất: `INFO: Installation finished. You can access the web interface https://<wazuh-dashboard-ip>:443`.

---

## 4. NGHIỆM THU DỊCH VỤ & XỬ LÝ SỰ CỐ XÁC THỰC (VALIDATION & RCA)

### 4.1. Kiểm tra trạng thái dịch vụ (Service Verification)
Thực hiện vòng lặp kiểm tra 4 service cốt lõi:
```bash
for service in wazuh-indexer wazuh-manager wazuh-dashboard filebeat; do
  printf "%-20s : " "$service"
  systemctl is-active "$service"
done
```
**Kết quả**:
- `wazuh-indexer` : `active`
- `wazuh-manager` : `active`
- `wazuh-dashboard` : `active`
- `filebeat` : `active`

Kiểm tra chi tiết Wazuh Manager Daemons (`sudo /var/ossec/bin/wazuh-control status`):
- `wazuh-modulesd`, `wazuh-monitord`, `wazuh-logcollector`, `wazuh-remoted`, `wazuh-syscheckd`, `wazuh-analysisd`, `wazuh-execd`, `wazuh-db`, `wazuh-authd`, `wazuh-apid`: **ALL RUNNING**.

Kiểm tra Listening Ports (`sudo ss -lntup`):
- `0.0.0.0:443` (TCP) -> `node` (Wazuh Dashboard Web UI).
- `127.0.0.1:9200` (TCP) -> `java` (Wazuh Indexer REST API).
- `0.0.0.0:1514` (TCP) -> `wazuh-remoted` (Kênh truyền nhận log từ Agent).
- `0.0.0.0:1515` (TCP) -> `wazuh-authd` (Kênh đăng ký Agent tự động).
- `0.0.0.0:55000` (TCP) -> `python3` (Wazuh Manager API).

### 4.2. Kiểm tra thông tuyến từ Windows 11 Host
Trên Windows PowerShell:
```powershell
Test-NetConnection 192.168.179.10 -Port 443
```
- `InterfaceAlias`: `VMware Network Adapter VMnet1`
- `TcpTestSucceeded`: `True`  
=> Chứng minh kết nối vật lý/ảo giữa Host và VMnet1 hoàn toàn thông suốt ở tầng Network và Transport.

### 4.3. Root Cause Analysis (RCA): Sự cố đăng nhập Web Dashboard
- **Hiện tượng**: Truy cập `https://192.168.179.10` xuất hiện màn hình đăng nhập Wazuh, nhưng khi nhập thông tin `admin` thì bị báo lỗi: `Invalid username or password. Please try again.`
- **Phân tích nguyên nhân (Root Cause)**:
  1. Hạ tầng mạng, SSL certificate và web daemon đều hoạt động bình thường.
  2. Sự cố bắt nguồn từ việc copy/paste chuỗi mật khẩu phức tạp tự sinh trong quá trình chạy script lần đầu, dẫn tới dính ký tự khoảng trắng hoặc sai lệch mã hóa ký tự đặc biệt.
- **Biện pháp xử lý chuẩn Blue Team**:
  1. Trích xuất mật khẩu gốc từ file cấu hình nén:
     ```bash
     sudo tar -O -xf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt
     ```
  2. Xác minh đăng nhập thành công với mật khẩu gốc.
  3. **Tăng cường bảo mật (Security Hardening)**: Áp dụng công cụ chính thức của Wazuh để thay đổi mật khẩu quản trị `admin`, tuân thủ chính sách mật khẩu mạnh (độ dài 8-64 ký tự, có chữ hoa, chữ thường, chữ số và ký tự đặc biệt):
     ```bash
     sudo /usr/share/wazuh-indexer/plugins/opensearch-security/tools/wazuh-passwords-tool.sh -u admin -p '<NEW_SECURE_PASSWORD>'
     ```
  4. Script tự động mã hóa bcrypt và cập nhật trực tiếp vào cơ sở dữ liệu `internal_users` của Wazuh Indexer và đồng bộ keystore của Filebeat.
  5. Đăng xuất và đăng nhập lại thành công vào Dashboard Overview với mật khẩu mới.

---

## 5. MA TRẬN TIÊU CHÍ NGHIỆM THU (ACCEPTANCE CRITERIA)

| Tiêu chí kiểm thử | Kỳ vọng kỹ thuật | Kết quả thực tế | Đánh giá |
|---|---|---|---|
| **LVM Expansion** | Dung lượng Root LV tăng > 60 GB | Đạt 69 GiB (Khả dụng 58 GiB) | **PASS** |
| **System Prerequisites** | NTP active, Dependencies đầy đủ | Time sync OK, 7 gói phụ thuộc sẵn sàng | **PASS** |
| **Wazuh Indexer** | Service active, Listening port 9200 | Active (running), port 9200 LISTEN | **PASS** |
| **Wazuh Manager** | Service active, Daemons hoạt động | Active, 10 core daemons running | **PASS** |
| **Wazuh Dashboard** | Service active, Listening port 443 | Active (running), port 443 LISTEN | **PASS** |
| **Filebeat** | Service active, chuyển tiếp log | Active (running), kết nối Indexer OK | **PASS** |
| **Host Connectivity** | Windows 11 kết nối port 443 qua VMnet1 | `TcpTestSucceeded : True` | **PASS** |
| **Web UI Access** | Đăng nhập Dashboard thành công | Truy cập trang Overview với user `admin` | **PASS** |
| **Credential Security** | Mật khẩu quản trị được đổi an toàn | Cập nhật thành công qua passwords-tool | **PASS** |

---

## 6. DANH MỤC HÌNH ẢNH MINH CHỨNG (EVIDENCE INVENTORY)

Tất cả các hình ảnh minh chứng được chuẩn hóa và lưu trữ tại thư mục `evidence/phase-02-wazuh-deployment/`:

### Thư mục `01-pre-deploy-assessment/`
- `01-vm-snapshot.png`: Snapshot sao lưu trạng thái VM trước khi triển khai.
- `02-system-server.png`: Thông tin Hostname và OS version.
- `03-cpu-ram-verify.png`: Tài nguyên 4 vCPU và 8 GB RAM.
- `04-network-routingg-verify.png`: Định tuyến mạng qua VMnet1 và VMnet8.
- `05-dns-internet-ntp-verify.png`: Phân giải DNS và đồng bộ thời gian NTP.
- `06-ssh-firewall-verify.png`: Trạng thái SSH service và UFW firewall.

### Thư mục `02-storage-optimization/`
- `01-before-expansion.png`: Trạng thái ổ đĩa ban đầu (~39 GiB).
- `02-after-expansion.png`: Trạng thái ổ đĩa sau khi mở rộng LVM (+30 GB, đạt ~69 GiB).

### Thư mục `03-system-preparation/`
- `01-update-dependence-install.png`: Cài đặt các gói phần mềm phụ thuộc.
- `02-check-version-packages.png`: Kiểm tra phiên bản curl, gpg, jq, lsb_release.
- `03-check-dns-wazuh.png`: Phân giải domain packages.wazuh.com.
- `04-check-https-wazuh.png`: Kiểm tra kết nối HTTPS tới kho cài đặt Wazuh.

### Thư mục `04-wazuh-install/`
- `01-vm-snapshot.png`: Snapshot sao lưu trước khi kích hoạt bộ cài.
- `02-check-install-wazuh.png`: Kiểm tra tính toàn vẹn script `wazuh-install.sh`.
- `03-setup-bash-wazuh.png`: Kết quả cài đặt thành công (`INFO: Installation finished`).
- `04-login-first-host-windows.png`: Giao diện đăng nhập Web Dashboard truy cập từ Windows 11.

### Thư mục `05-service-validation/`
- `01-wazuh-indexer-status.png`: Trạng thái `active (running)` của `wazuh-indexer` (PID 1087).
- `02-wazuh-manager-status.png`: Trạng thái `active (running)` của `wazuh-manager`.
- `03-wazuh-dashboard-status.png`: Trạng thái `active (running)` của `wazuh-dashboard` (PID 855).
- `04-filebeat-status.png`: Trạng thái `active (running)` của `filebeat` (PID 1050).
- `05-wazuh-services-active-loop.png`: Vòng lặp kiểm tra 4 dịch vụ active đồng thời.
- `06-wazuh-daemons-and-ports.png`: Toàn bộ daemon (`wazuh-control status`) và port 443, 9200, 9300, 1514, 1515, 55000 (`ss -lntup`).

---

## 7. KẾT LUẬN & CHUYỂN TIẾP PHASE 03

Giai đoạn **Phase 02 – Wazuh SIEM Deployment** đã hoàn thành đạt 100% mục tiêu kỹ thuật, sẵn sàng làm nền tảng giám sát trung tâm cho toàn bộ lab.

**Kế hoạch Phase 03 (Endpoint Integration)**:
1. Triển khai máy ảo Endpoint Linux (`ubuntu-endpoint`) trong phân vùng VMnet1.
2. Cài đặt và đăng ký **Wazuh Agent** với Wazuh Manager thông qua cổng 1515.
3. Kích hoạt giám sát xác thực (SSH login monitoring, sudo execution).
4. Xác minh sự kiện an ninh và cảnh báo hiển thị trên Wazuh Dashboard.
