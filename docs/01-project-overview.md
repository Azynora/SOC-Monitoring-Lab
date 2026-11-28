# 01 – PROJECT OVERVIEW (TỔNG QUAN DỰ ÁN)

## 1. Giới thiệu dự án
**SOC Monitoring Lab** là dự án thực hành xây dựng và vận hành Trung tâm Giám sát An toàn Thông tin (Security Operations Center – SOC) thu nhỏ trong môi trường ảo hóa cục bộ. Dự án tập trung vào năng lực thực chiến của **Blue Team / SOC Analyst**: từ thiết kế hạ tầng mạng phân tách, triển khai nền tảng SIEM (Wazuh), thu thập telemetry từ các Endpoint, xây dựng luật phát hiện (Detection Engineering), điều tra sự cố (Incident Response) cho tới tự động hóa phản ứng.

- **Repository**: https://github.com/Azynora/SOC-Monitoring-Lab
- **Nền tảng cốt lõi**: Wazuh 4.14.10 All-in-One (Indexer, Manager, Dashboard, Filebeat).
- **Môi trường triển khai**: VMware Workstation trên máy chủ vật lý Windows 11 Home.

---

## 2. Mục tiêu kỹ thuật & Nghiệp vụ
1. **Triển khai & Vận hành SIEM**: Cài đặt, tối ưu lưu trữ (LVM), kiểm chứng dịch vụ và bảo mật thông tin xác thực trên hệ thống Wazuh.
2. **Giám sát Endpoint tập trung**: Thu thập log hệ thống, xác thực (SSH/PAM/Windows Event Log), File Integrity Monitoring (FIM) và giám sát tiến trình.
3. **Kỹ thuật phát hiện (Detection Engineering)**: Hiểu cơ chế Decoders/Rules của Wazuh, viết luật phát hiện hành vi tấn công và ánh xạ theo khung **MITRE ATT&CK**.
4. **Điều tra & Phản ứng sự cố (Incident Response)**: Thực hành quy trình Alert Triage, Root Cause Analysis (RCA), dựng Timeline tấn công và lập Incident Report chuẩn mực.
5. **Bằng chứng & Tài liệu hóa (Portfolio-ready)**: Mọi bước triển khai và kiểm thử đều phải có bằng chứng xác thực (screenshots, logs, config) và vượt qua cổng kiểm soát chất lượng (`COMPLETED → VERIFIED → PUBLISHED`).

---

## 3. Phân định vai trò trong dự án
Dự án mô phỏng sự phối hợp giữa các vai trò chuyên môn trong một đội ngũ SOC thực tế:
- **Security Architect / Infrastructure Engineer**: Thiết kế phân vùng mạng ảo hóa (VMnet1 cô lập, VMnet8 NAT), phân bổ tài nguyên phần cứng hợp lý trên giới hạn 16 GB RAM vật lý.
- **SIEM Engineer**: Triển khai, mở rộng LVM, cấu hình Wazuh Server/Indexer/Dashboard/Filebeat, quản lý chứng chỉ và xoay vòng mật khẩu hệ thống.
- **Detection Engineer**: Phân tích log telemetry thô, xây dựng decoders/rules phát hiện chính xác, giảm thiểu False Positives.
- **SOC Analyst / Incident Responder**: Theo dõi cảnh báo trên Dashboard, phân loại mức độ nghiêm trọng dựa trên ngữ cảnh (không chỉ dựa vào Severity), truy vết nguồn gốc và đề xuất xử lý.

---

## 4. Lộ trình 8 Giai đoạn (8-Phase Roadmap)
| Phase | Giai đoạn | Trạng thái |
|---|---|---|
| **01** | Infrastructure Setup | **COMPLETED & PUBLISHED** |
| **02** | SIEM Deployment (Wazuh All-in-One) | **COMPLETED & VERIFIED** |
| **03** | Endpoint Integration (Wazuh Agent) | Planned |
| **04** | Security Monitoring Use Cases | Planned |
| **05** | Threat Detection Engineering | Planned |
| **06** | Incident Investigation & Reporting | Planned |
| **07** | SOC Automation & Active Response | Planned |
| **08** | Final Assessment & Portfolio | Planned |
