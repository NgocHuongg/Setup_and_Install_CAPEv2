# Triển Khai Hệ Thống Phân Tích Malware Tự Động Sử Dụng CAPEv2 Sandbox

---

## Tóm Tắt

Tài liệu này trình bày quy trình đầy đủ để thiết lập một hệ thống phân tích malware động (dynamic malware analysis) sử dụng **CAPEv2** (Config And Payload Extraction v2) — nền tảng sandbox mã nguồn mở kế thừa từ Cuckoo Sandbox. Môi trường được xây dựng trên cơ sở hạ tầng ảo hóa lồng nhau, với host Ubuntu 24.04 LTS chạy trong VMware Workstation và guest phân tích là Windows 10 x64 vận hành qua KVM/QEMU.

Các nội dung được đề cập bao gồm: build QEMU/libvirt/SeaBIOS từ mã nguồn với bản vá chống phát hiện máy ảo, cấu hình pipeline phân tích đầy đủ (hành vi, mạng, bộ nhớ, MITRE ATT&CK), và xử lý các bugs kỹ thuật phổ biến trong quá trình triển khai thực tế.

---

## Mục Lục

1. [Tổng Quan Kiến Trúc](#tổng-quan-kiến-trúc)
2. [Yêu Cầu Hệ Thống](#yêu-cầu-hệ-thống)
3. [Cấu Trúc Tài Liệu](#cấu-trúc-tài-liệu)
4. [Hướng Dẫn Sử Dụng Nhanh](#hướng-dẫn-sử-dụng-nhanh)
5. [Kết Quả Kiểm Chứng](#kết-quả-kiểm-chứng)
6. [Giải Quyết Sự Cố](#giải-quyết-sự-cố)
7. [Tham Khảo](#tham-khảo)

---

## Tổng Quan Kiến Trúc

```
┌─────────────────────────────────────────────────────────────┐
│  MÁY THẬT — Windows (VMware Workstation)                    │
│                                                             │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  HOST CAPEv2 — Ubuntu 24.04 LTS (Nested VM)           │  │
│  │                                                       │  │
│  │  ens33   192.168.210.128/24  ← VMware NAT             │  │
│  │  virbr0  192.168.122.1/24   ← libvirt bridge          │  │
│  │                                                       │  │
│  │  Dịch vụ: cape · cape-processor · cape-web            │  │
│  │           cape-rooter · PostgreSQL · MongoDB          │  │
│  │           Suricata · tcpdump                          │  │
│  │                                                       │  │
│  │  ┌─────────────────────────────────────────────────┐  │  │
│  │  │  GUEST cape1 — Windows 10 x64 (KVM/QEMU)        │  │  │
│  │  │  IP tĩnh: 192.168.122.105                       │  │  │
│  │  │  CAPE Agent 0.21 (port 8000)                    │  │  │
│  │  │  Snapshot: "done" — môi trường sạch             │  │  │
│  │  └─────────────────────────────────────────────────┘  │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

**Luồng phân tích mỗi mẫu:**

```
Submit mẫu → CAPE revert VM về snapshot "done" → Khởi động guest
→ Inject CAPE Agent → Thực thi mẫu → Thu thập hành vi/mạng/bộ nhớ
→ Xử lý (Suricata, MITRE ATT&CK, CAPE signatures) → Báo cáo Web UI
```

---

## Yêu Cầu Hệ Thống

| Thành phần | Cấu hình tối thiểu | Cấu hình thực tế |
|---|---|---|
| Hệ điều hành host | Ubuntu 24.04 LTS | Ubuntu 24.04 LTS Desktop |
| Ảo hóa | Nested virtualization (VT-x/AMD-V) | VMware Workstation |
| CPU | 4 vCPU | 16 vCPU |
| RAM | 8 GB | 16 GB (guest được cấp 4 GB) |
| QEMU | 9.x (build từ source) | 9.2.2 |
| libvirt | 11.x (build từ source) | 11.1.0 |
| SeaBIOS | 1.16.x (bản vá anti-VM) | 1.16.3 |
| Python | 3.12 (poetry venv) | 3.12.x |
| MongoDB | 8.0.x | 8.0.26 |
| Guest OS | Windows 10 x64 | Windows 10 22H2 x64 |

> **Lưu ý quan trọng:** Nested virtualization phải được bật trên VMware Workstation trước khi cài đặt. Kiểm tra bằng lệnh `egrep -c '(vmx|svm)' /proc/cpuinfo` — kết quả phải lớn hơn 0.

---

## Cấu Trúc Tài Liệu

```
Setup_and_Install_CAPEv2/
├── README.md                    # Tài liệu tổng quan
├── Install_CAPEv2.md            # Hướng dẫn cài đặt chi tiết
└── Screenshot/                  # Ảnh minh hoạ và kết quả phân tích
    ├── Overview.png             # Giao diện web UI CAPEv2
    ├── CAPEv2_submit_log.png    # Log submit mẫu thành công
    ├── config_boost_iso.png     # Cấu hình ISO cài Windows
    ├── config_host_win10.png    # Cấu hình host Windows guest
    ├── config_init_ubuntu.png   # Khởi tạo Ubuntu host
    ├── WannaCry_Overview.png    # Phân tích WannaCry — tổng quan
    ├── WannaCry_Detect_Behavior_1.png  # WannaCry — hành vi (1)
    ├── WannaCry_Detect_Behavior_2.png  # WannaCry — hành vi (2)
    ├── WannaCry_ProcessTree.png        # WannaCry — cây tiến trình
    ├── WannaCry_Screenshot.png         # WannaCry — chụp màn hình guest
    ├── Redline_Overview_Detect.png     # Phân tích Redline Stealer
    └── Lumma_Overview_Detect.png       # Phân tích Lumma Stealer
```

---

## Hướng Dẫn Sử Dụng Nhanh

Tài liệu cài đặt đầy đủ được trình bày trong **[Install_CAPEv2.md](./Install_CAPEv2.md)**, bao gồm 13 phần theo trình tự triển khai:

| Phần | Nội dung |
|---|---|
| §1 | Tổng quan kiến trúc và mô hình mạng |
| §2 | Môi trường và yêu cầu phần cứng/phần mềm |
| §3 | Chuẩn bị hệ thống host Ubuntu |
| §4 | Build QEMU / KVM / libvirt / SeaBIOS từ source |
| §5 | Cài đặt CAPEv2 qua `cape2.sh` |
| §6 | Cài đặt thủ công MongoDB 8.0 trên Ubuntu 24.04 |
| §7 | Cấu hình CAPEv2 (cuckoo.conf, kvm.conf, processing.conf, reporting.conf, routing.conf) |
| §8 | Tạo và cấu hình máy ảo Windows 10 phân tích |
| §9 | Thiết lập mạng libvirt cho guest |
| §10 | Tạo và quản lý snapshot phân tích |
| §11 | Submit và phân tích mẫu malware đầu tiên |
| §12 | Bảng tổng hợp lỗi và cách khắc phục (14 lỗi thường gặp) |
| §13 | Ghi chú vận hành và quy trình chuẩn |

---

## Kết Quả Kiểm Chứng

Hệ thống đã được kiểm chứng với các mẫu malware thực tế từ [MalwareBazaar](https://bazaar.abuse.ch/):

---

## Giải Quyết Sự Cố

Phần [§12 — Bảng Lỗi & Cách Khắc Phục](./Install_CAPEv2.md#12-bảng-lỗi--cách-khắc-phục) tổng hợp **14 sự cố** phổ biến được ghi nhận trong quá trình triển khai thực tế, bao gồm:

- Xung đột repository MongoDB trên Ubuntu 24.04
- Lỗi `resultserver` do cấu hình sai dải IP
- Snapshot không nhận diện được do ký tự trắng trong tên
- Lỗi `/store 500` do agent không tạo được thư mục tạm trong guest
- VMware NAT mất kết nối khi đổi mạng vật lý
- Module MITRE ATT&CK thiếu dependency `pyattck`

---

## Tham Khảo

- **CAPEv2 GitHub Repository:** [github.com/kevoreilly/CAPEv2](https://github.com/kevoreilly/CAPEv2)
- **Cuckoo Sandbox Documentation:** [cuckoo.sh/docs](https://cuckoo.sh/docs/)
- **MITRE ATT&CK Framework:** [attack.mitre.org](https://attack.mitre.org/)
- **MalwareBazaar (mẫu kiểm thử):** [bazaar.abuse.ch](https://bazaar.abuse.ch/)
- **Suricata IDS:** [suricata.io](https://suricata.io/)
- **VirusTotal API:** [virustotal.com](https://www.virustotal.com/)
- **libvirt Documentation:** [libvirt.org/docs.html](https://libvirt.org/docs.html)

---
