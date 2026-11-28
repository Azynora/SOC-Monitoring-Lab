# 03 – NETWORK DESIGN (THIẾT KẾ MẠNG LAB)

## 1. Chiến lược phân vùng mạng (Dual-NIC Design)
Để đảm bảo tính cô lập an toàn cho phòng lab giám sát (không làm lộ dịch vụ SIEM ra mạng gia đình/công cộng) nhưng vẫn cho phép máy ảo cập nhật phần mềm và tải Threat Intelligence feeds, hệ thống sử dụng thiết kế **2 card mạng (Dual-NIC)** trên VMware Workstation:

1. **VMnet1 (Host-only Network)**:
   - **Mục đích**: Kênh giao tiếp nội bộ an toàn giữa máy chủ Windows 11 (SOC Analyst Workstation), `wazuh-server` và các Endpoint VM.
   - **Đặc điểm**: Không có kết nối trực tiếp ra Internet; cô lập hoàn toàn lưu lượng lab và các kịch bản mô phỏng tấn công.
2. **VMnet8 (NAT Network)**:
   - **Mục đích**: Cung cấp đường ra Internet cho `wazuh-server` để chạy `apt update`, cài đặt Wazuh packages và đồng bộ thời gian NTP.
   - **Đặc điểm**: Sử dụng cơ chế NAT qua máy chủ Windows 11, giữ vai trò Default Gateway của VM.

---

## 2. Quy hoạch địa chỉ IP (IP Addressing Plan)

| Thiết bị / VM | Interface | VMware Network | Chế độ IP | Địa chỉ IP / Subnet | Vai trò |
|---|---|---|---|---|---|
| **Windows 11 Host** | VMnet1 Adapter | VMnet1 (Host-only) | Static | `192.168.179.1/24` | Máy trạm quản trị & truy cập Dashboard |
| **wazuh-server** | `ens33` | VMnet1 (Host-only) | Static | `192.168.179.10/24` | IP tĩnh của SIEM Server (SSH, Dashboard, Agent) |
| **wazuh-server** | `ens34` | VMnet8 (NAT) | DHCP | `192.168.253.129/24` | Đường ra Internet (Gateway: `192.168.253.2`) |
| **ubuntu-endpoint** *(Phase 03)* | `ens33` | VMnet1 (Host-only) | Static (Dự kiến) | `192.168.179.20/24` | Máy trạm Linux được giám sát |

---

## 3. Ma trận cổng kết nối (Ports & Protocols Matrix)

| Cổng / Giao thức | Nguồn (Source) | Đích (Destination) | Dịch vụ | Mục đích |
|---|---|---|---|---|
| **22 / TCP** | Windows Host (`192.168.179.1`) | `wazuh-server` (`192.168.179.10`) | OpenSSH | Quản trị dòng lệnh từ xa (SSH) |
| **443 / TCP** | Windows Host (`192.168.179.1`) | `wazuh-server` (`192.168.179.10`) | Wazuh Dashboard | Truy cập Web UI qua HTTPS |
| **1514 / TCP** | Endpoints (`192.168.179.0/24`) | `wazuh-server` (`192.168.179.10`) | `wazuh-remoted` | Truyền nhận log & sự kiện từ Agent |
| **1515 / TCP** | Endpoints (`192.168.179.0/24`) | `wazuh-server` (`192.168.179.10`) | `wazuh-authd` | Đăng ký & cấp khóa xác thực Agent |
| **9200 / TCP** | `localhost` (`127.0.0.1`) | `wazuh-indexer` (`127.0.0.1`) | OpenSearch REST | Dashboard & Filebeat đẩy/đọc dữ liệu |
| **55000 / TCP** | `localhost` / Dashboard | `wazuh-apid` (`0.0.0.0`) | Wazuh API | Giao tiếp điều khiển giữa Dashboard & Manager |

---

## 4. Xác minh định tuyến & Thông tuyến mạng
- **Default Route**: `default via 192.168.253.2 dev ens34 proto dhcp src 192.168.253.129 metric 100` (đảm bảo mọi lưu lượng Internet đi qua card NAT, không xung đột với card Host-only).
- **Host-to-VM Connectivity**: Đã kiểm chứng thông qua PowerShell (`Test-NetConnection 192.168.179.10 -Port 443` và `-Port 22`) trả về `TcpTestSucceeded : True` qua `VMware Network Adapter VMnet1`.
