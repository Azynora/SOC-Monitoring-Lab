# 04 – DEPLOYMENT GUIDE (WAZUH SIEM SERVER)

Tài liệu này hướng dẫn quy trình tái lập (reproducible deployment) máy chủ giám sát trung tâm **Wazuh 4.14.10 All-in-One** trên **Ubuntu Server 24.04 LTS** chạy trên **VMware Workstation**.

---

## 1. YÊU CẦU HẠ TẦNG & MẠNG (PHASE 01 BASELINE)

- **Hypervisor**: VMware Workstation (Windows 11 Home Host).
- **Virtual Machine (`wazuh-server`)**:
  - OS: Ubuntu Server 24.04.5 LTS
  - CPU: 4 vCPU
  - RAM: 8 GB (Swap 4 GB)
  - Virtual Disk: 80 GB
- **Network Adapters**:
  - `ens33` (VMnet1 – Host-only `192.168.179.0/24`): Static IP `192.168.179.10/24`
  - `ens34` (VMnet8 – NAT `192.168.253.0/24`): DHCP (`192.168.253.129/24`)

### Cấu hình Netplan (`/etc/netplan/50-cloud-init.yaml`)
```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens33:
      dhcp4: false
      addresses:
        - 192.168.179.10/24
    ens34:
      dhcp4: true
```
Áp dụng cấu hình:
```bash
sudo netplan try
sudo netplan apply
```

---

## 2. TỐI ƯU HÓA LƯU TRỮ LVM (STORAGE OPTIMIZATION)

Ubuntu Server mặc định chỉ cấp khoảng 50% dung lượng ổ đĩa cho Logical Volume `/`. Cần mở rộng để đáp ứng nhu cầu index của OpenSearch/Wazuh Indexer:

```bash
sudo pvs
sudo vgs
sudo lvs
sudo lvextend -r -L +30G /dev/ubuntu-vg/ubuntu-lv
df -hT /
```
Kết quả sau mở rộng: Root LV đạt ~69 GiB (`ext4`, khả dụng ~58 GiB).

---

## 3. CHUẨN BỊ HỆ THỐNG (SYSTEM PREPARATION)

1. **Cập nhật hệ thống và cài đặt dependencies**:
   ```bash
   sudo apt update && sudo apt upgrade -y
   sudo apt install -y curl ca-certificates gnupg apt-transport-https lsb-release jq unzip
   ```
2. **Xác minh đồng bộ thời gian (NTP)** *(Quan trọng để khớp timestamp log giữa Server và Endpoint)*:
   ```bash
   timedatectl status
   ```
   Đảm bảo `System clock synchronized: yes` và `NTP service: active`.
3. **Kiểm tra phân giải DNS và kết nối HTTPS tới kho Wazuh**:
   ```bash
   getent ahosts packages.wazuh.com
   curl -fsSI --connect-timeout 10 https://packages.wazuh.com/4.14/wazuh-install.sh
   ```

---

## 4. CÀI ĐẶT WAZUH 4.14.10 ALL-IN-ONE

> [!IMPORTANT]
> Tạo VMware Snapshot (ví dụ `phase-02-pre-wazuh-install`) trước khi chạy bộ cài để đảm bảo khả năng rollback nhanh chóng.

1. **Tải và kiểm tra script**:
   ```bash
   mkdir -p ~/wazuh-installation && cd ~/wazuh-installation
   curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
   sudo bash ./wazuh-install.sh -V
   ```
2. **Thực thi cài đặt All-in-One** (Indexer + Manager + Filebeat + Dashboard):
   ```bash
   sudo bash ./wazuh-install.sh -a
   ```
   Sau khi chạy xong, hệ thống hiển thị:
   `INFO: Installation finished.`
3. **Lưu ý bảo mật (Secret Management)**:
   Mật khẩu được đóng gói an toàn trong `wazuh-install-files.tar`. Tuyệt đối không đưa file này hoặc `wazuh-passwords.txt` lên GitHub.

---

## 5. XÁC MINH DỊCH VỤ & KẾT NỐI (SERVICE VALIDATION)

1. **Kiểm tra trạng thái 4 dịch vụ cốt lõi**:
   ```bash
   for service in wazuh-indexer wazuh-manager wazuh-dashboard filebeat; do
     printf "%-20s : " "$service"
     systemctl is-active "$service"
   done
   ```
2. **Kiểm tra Wazuh Manager Daemons**:
   ```bash
   sudo /var/ossec/bin/wazuh-control status
   ```
3. **Kiểm tra Listening Ports**:
   ```bash
   sudo ss -lntup
   ```
   Các port bắt buộc phải ở trạng thái `LISTEN`:
   - `443/TCP` (Wazuh Dashboard)
   - `9200/TCP` (Wazuh Indexer API)
   - `1514/TCP` (Agent Log Communication)
   - `1515/TCP` (Agent Enrollment)
   - `55000/TCP` (Wazuh Manager API)
4. **Kiểm tra thông tuyến từ Windows 11 Host (PowerShell)**:
   ```powershell
   Test-NetConnection 192.168.179.10 -Port 443
   ```
5. **Truy cập Web UI**:
   Mở trình duyệt truy cập `https://192.168.179.10` với tài khoản `admin`.

---

## 6. XOAY VÒNG MẬT KHẨU QUẢN TRỊ (CREDENTIAL ROTATION)

Sử dụng công cụ chính thức của Wazuh Indexer để đổi mật khẩu (yêu cầu độ dài 8–64 ký tự, gồm chữ hoa, chữ thường, số và ký tự đặc biệt):

```bash
sudo /usr/share/wazuh-indexer/plugins/opensearch-security/tools/wazuh-passwords-tool.sh -u admin -p '<NEW_STRONG_PASSWORD>'
```
*(Script tự động sao lưu vào `/etc/wazuh-indexer/internalusers-backup` và đồng bộ Filebeat Keystore).*
