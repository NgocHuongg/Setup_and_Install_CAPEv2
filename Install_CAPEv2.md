# HƯỚNG DẪN CÀI ĐẶT & TRIỂN KHAI CAPEv2 SANDBOX

---

## MỤC LỤC

1. [Tổng quan kiến trúc](#1-tổng-quan-kiến-trúc)
2. [Môi trường & yêu cầu](#2-môi-trường--yêu-cầu)
3. [Chuẩn bị host](#3-chuẩn-bị-host)
4. [Build QEMU/KVM/libvirt/SeaBIOS từ source](#4-build-qemukvmlibvirtseabios-từ-source-kvm-qemush)
5. [Cài CAPEv2](#5-cài-capev2-cape2sh)
6. [Cài MongoDB thủ công](#6-cài-mongodb-thủ-công)
7. [Cấu hình CAPEv2 (full option)](#7-cấu-hình-capev2-full-option)
8. [Tạo máy ảo Windows 10 phân tích](#8-tạo-máy-ảo-windows-10-phân-tích)
9. [Mạng libvirt cho guest](#9-mạng-libvirt-cho-guest)
10. [Snapshot máy phân tích](#10-snapshot-máy-phân-tích)
11. [Chạy phân tích mẫu đầu tiên](#11-chạy-phân-tích-mẫu-đầu-tiên)
12. [BẢNG LỖI & CÁCH KHẮC PHỤC](#12-bảng-lỗi--cách-khắc-phục)
13. [Ghi chú vận hành](#13-ghi-chú-vận-hành)

---

## 1. Tổng quan kiến trúc

CAPEv2 (Config And Payload Extraction) là sandbox phân tích malware tự động, kế thừa Cuckoo. Mô hình triển khai:

```
┌────────────────────────────────────────────────────────────┐
│  MÁY THẬT (VMware Workstation)                             │
│                                                            │
│   ┌──────────────────────────────────────────────────────┐ │
│   │  HOST CAPEv2 — Ubuntu 24.04 (VM, nested virt bật)    │ │
│   │                                                      │ │
│   │   ens33   192.168.210.128/24  ← VMware NAT (web UI,  │ │
│   │                                internet, VirusTotal) │ │
│   │   virbr0  192.168.122.1/24    ← libvirt              │ │
│   │                                                      │ │
│   │   Services: cape, cape-processor, cape-web,...       │ │
│   │            PostgreSQL, MongoDB, Suricata, tcpdump    │ │
│   │                                                      │ │
│   │     ┌────────────────────────────────────────────┐   │ │
│   │     │  GUEST cape1 — Windows 10 x64 (KVM/QEMU)   │   │ │
│   │     │  IP tĩnh 192.168.122.105                   │   │ │
│   │     │  Agent 0.21 (port 8000) + Defender TẮT     │   │ │
│   │     │  Snapshot: "done"                          │   │ │
│   │     └────────────────────────────────────────────┘   │ │
│   └──────────────────────────────────────────────────────┘ │
└────────────────────────────────────────────────────────────┘
```

**4 thành phần BẮT BUỘC cùng dải `192.168.122.x`:**
1. `resultserver ip` trong `cuckoo.conf`
2. Mạng libvirt của guest (virbr0)
3. IP tĩnh trong guest Windows
4. `ip` trong `kvm.conf`

---

## 2. Môi trường & yêu cầu

| Thành phần | Giá trị thực tế |
|---|---|
| OS host | Ubuntu 24.04 LTS Desktop (chạy quyền root) |
| Ảo hóa | VMware Workstation, **bật nested virtualization** (VT-x/AMD-V), 16 vCPU |
| RAM/CPU khuyến nghị | ≥ 16GB RAM, ≥ 8 vCPU (guest cấp 4GB/2vCPU) |
| QEMU | 9.2.2 (build từ source) |
| libvirt | 11.1.0 (build từ source) |
| SeaBIOS | 1.16.3 (đã **vá anti-VM**, `bios.bin` 256KB) |
| PostgreSQL | DB `cape`, owner `cape` |
| MongoDB | 8.0.26 |
| Python (host) | 3.12 (poetry venv `capev2-...-py3.12`) |
| Thư mục cài | `/opt/CAPEv2` |
| poetry | `/etc/poetry/bin/poetry` (KHÔNG có trong PATH) |


Kiểm tra nested virt trước khi bắt đầu:
```bash
egrep -c '(vmx|svm)' /proc/cpuinfo     # phải > 0
kvm-ok                                  # "KVM acceleration can be used"
```

---

## 3. Chuẩn bị host

```bash
# Cập nhật hệ thống
apt update && apt upgrade -y

# Công cụ cơ bản + open-vm-tools (vì host nằm trong VMware)
apt install -y open-vm-tools-desktop micro git tmux acpica-tools cpu-checker

# Lấy mã nguồn CAPEv2
cd /opt
git clone https://github.com/kevoreilly/CAPEv2.git
cd CAPEv2
```

> **tmux là bắt buộc** cho các bước build lâu (kvm-qemu.sh, cape2.sh). 

---

## 4. Build QEMU/KVM/libvirt/SeaBIOS từ source (`kvm-qemu.sh`)

Script này build QEMU + libvirt + SeaBIOS đã được **vá chống phát hiện máy ảo** (ẩn dấu vết hypervisor để malware không sử dụng techniques anti-sanbox

### 4.1. Thay placeholder `<WOOT>`

Script chứa 9 chỗ `<WOOT>` (chuỗi nhận diện vendor/BIOS giả). Thay toàn bộ bằng một chuỗi tùy ý (ví dụ `BXPC`):

```bash
cd /opt/CAPEv2/installer
grep -c '<WOOT>' kvm-qemu.sh       
sed -i 's/<WOOT>/BXPC/g' kvm-qemu.sh
grep -c '<WOOT>' kvm-qemu.sh
```

### 4.2. Build trong tmux

```bash
tmux new -s build
cd /opt/CAPEv2/installer
./kvm-qemu.sh all 2>&1 | tee /tmp/kvm-qemu.log
reboot
```

Sau reboot, kiểm tra:
```bash
qemu-system-x86_64 --version
libvirtd --version
ls -la /usr/local/bin/virt-manager
ls -la $(dpkg -L seabios 2>/dev/null | grep bios.bin) 2>/dev/null || find / -name bios.bin 2>/dev/null
```

---

## 5. Cài CAPEv2 (`cape2.sh`)

```bash
cd /opt/CAPEv2/installer
tmux new -s cape2
./cape2.sh all cape 2>&1 | tee /tmp/cape2.log
```

Script tạo:
- **User hệ thống `cape`** (thuộc nhóm `kvm`, `libvirt`, `suricata`)
- 4 service: `cape`, `cape-processor`, `cape-web`, `cape-rooter`
- poetry venv riêng cho user `cape`
- Web UI (Cuckoo 2.5)

Kiểm tra service:
```bash
systemctl status cape cape-processor cape-web cape-rooter --no-pager
```

Truy cập web UI: `http://192.168.210.128:8000` (phải trả HTTP 200).

> **Quy ước quan trọng:** mọi thao tác cấu hình/chạy CAPE thực hiện dưới user `cape` qua poetry full path:
> ```bash
> sudo -u cape /etc/poetry/bin/poetry run python3 <script>
> ```
> Chỉ `cape-rooter` và các bước cài hệ thống chạy bằng `root`.

---

## 6. Cài MongoDB thủ công

Trên Ubuntu 24.04, `cape2.sh` **không hoàn tất** phần MongoDB thì phải thực hiện cài tay với các bước như sau:

```bash
# 1. Thêm GPG key
curl -fsSL https://www.mongodb.org/static/pgp/server-8.0.asc | \
  gpg --dearmor -o /usr/share/keyrings/mongodb-server-8.0.gpg

# 2. Thêm repo cho Ubuntu 24.04 (noble)
echo "deb [ signed-by=/usr/share/keyrings/mongodb-server-8.0.gpg ] https://repo.mongodb.org/apt/ubuntu noble/mongodb-org/8.0 multiverse" \
  | tee /etc/apt/sources.list.d/mongodb-org-8.0.list

# 3. Gỡ file repo cũ do cape2.sh để lại gây lỗi "Conflicting Signed-By"
rm -f /etc/apt/sources.list.d/mongodb.list

apt update
apt install -y mongodb-org
```

**Lỗi thường gặp:** package cài xong nhưng `mongod.service` không tồn tại (unit bị xóa). Khắc phục:
```bash
apt-get install --reinstall mongodb-org-server
systemctl enable --now mongod
systemctl status mongod --no-pager
```

---

## 7. Cấu hình CAPEv2

```bash
sed -i '/^\[suricata\]/,/^\[/ s/^enabled = no/enabled = yes/' conf/processing.conf
```

### 7.1. `cuckoo.conf`
```ini
[cuckoo]
machinery = kvm
memory_dump = on

[resultserver]
ip = 192.168.122.1          ; Sửa từ mặc định 192.168.1.1 sang dải IP của virbr0
port = 2042
```

### 7.2. `kvm.conf`
```ini
[kvm]
machines = cape1
interface = virbr0
dsn = qemu:///system

[cape1]
label = cape1
platform = windows
ip = 192.168.122.105
arch = x64
tags = win10                 ; Máy Windows phải có OS tag
snapshot = done              ; Snapshot trong KVM với tên phải giống với file kvm.conf
```

### 7.3. `processing.conf`
Bật các module phân tích:
```ini
[CAPE]            enabled = yes
[behavior]        enabled = yes
[network]         enabled = yes
[strings]         enabled = yes
[memory]          enabled = yes

[suricata]
enabled = yes
runmode = cli
bin = /usr/bin/suricata
conf = /etc/suricata/suricata.yaml

[curtain]         enabled = yes        ; deobfuscate PowerShell
[die]             enabled = yes
                  ; binary = /usr/bin/diec  (Detect It Easy)
[trid]            enabled = yes

[virustotal]
enabled = yes
key = <VT_API_KEY>           ; Lên virustotal sau đó đăng nhập rồi lấy API key của bạn để paste vào 
```
Module nặng (bật on_demand để đỡ tốn tài nguyên): `flare_capa`, `floss`.

### 7.4. `reporting.conf`
```ini
[mongodb]
enabled = yes
host = 127.0.0.1
port = 27017
db = cuckoo

[mitre]           enabled = yes        ; ánh xạ MITRE ATT&CK (cần pyattck)
[compression]     enabled = yes
[bingraph]        enabled = yes
[jsondump]        enabled = yes
```

### 7.5. `routing.conf` — **AN TOÀN**
```ini
[routing]
route = none                 ; mặc định: guest KHÔNG ra internet → malware bị cách ly
```
> Tùy chọn nâng cao: `route = inetsim` (giả lập internet/DNS/HTTP để quan sát hành vi C2 mà không thoát ra mạng thật).

### 7.6. Cập nhật rule Suricata & signature CAPE
```bash
suricata-update
cd /opt/CAPEv2
sudo -u cape /etc/poetry/bin/poetry run python3 utils/community.py -cr
```

Sau khi chỉnh config:
```bash
systemctl restart cape cape-processor cape-web cape-rooter
```

---

## 8. Tạo máy ảo Windows 10 phân tích

Tạo VM bằng **virt-manager** (`/usr/local/bin/virt-manager`).

### 8.1. Cấu hình phần cứng VM
| Mục | Giá trị |
|---|---|
| OS | Windows 10 22H2 **x64** |
| Firmware | **BIOS** (không UEFI) + chipset **i440FX** → để dùng SeaBIOS đã vá |
| Disk | **SATA** (không VirtIO, tránh phải cài driver) |
| RAM / CPU | 4096 MB / 2 vCPU |
| Tên VM | `cape1` |

> Cấu hình trên chỉ là TỐI THIỂU, khuyến khích guest windows 10gb ram và 6vCPU

### 8.2. Mạng tĩnh trong guest
Trong Windows, đặt IP tĩnh:
```
IP      : 192.168.122.105
Netmask : 255.255.255.0
Gateway : 192.168.122.1
DNS     : 192.168.122.1
```

### 8.3. Cài đặt thủ công BÊN TRONG guest

User Windows trong guest = **`CAPEv2`**. Lần lượt cài:

**a) .NET Framework 4.7** — nhiều malware/loader yêu cầu .NET runtime để chạy.

**b) 7-Zip** — giải nén mẫu, hỗ trợ analyzer.

**c) Python x86 3.10.6 (32-bit)** — CAPE analyzer dùng **Python 32-bit** trong guest để inject/hook được cả tiến trình 32 và 64-bit. Cài kèm "Add to PATH".

**d) Lấy `agent.py` từ host qua HTTP server**

Trên **host Ubuntu**, mở HTTP server tại thư mục chứa agent:
```bash
cd /opt/CAPEv2/agent
python3 -m http.server 8080
```
Trong **guest Windows**, mở trình duyệt tới `http://192.168.122.1:8080/agent.py` → lưu vào:
```
C:\Users\CAPEv2\Documents\agent.py
```
**e) Cài Pillow 9.5.0** *(cho chức năng chụp màn hình của analyzer)*
```cmd
python -m pip install Pillow==9.5.0
```

**f) TẮT Windows Defender vĩnh viễn (Win10 Pro) bằng GPO**

Thứ tự BẮT BUỘC:
1. **Settings → Windows Security → Virus & threat protection → Manage settings → Tamper Protection = OFF**
2. `gpedit.msc` → *Computer Configuration → Administrative Templates → Windows Components → Microsoft Defender Antivirus* → **"Turn off Microsoft Defender Antivirus" = Enabled**
3. Tìm servives và chọn tắt windows update, sau đó tìm kiếm windows firewall và thực hiện đổi từ on sang off ở các config inbound và outbound
4. **Reboot** guest.

**g) Chạy agent & kiểm tra**

Agent chạy nền bằng `pythonw` (ẩn cửa sổ), đặt tự khởi động lúc đăng nhập. Kiểm tra:
```cmd
:: trong guest
curl http://127.0.0.1:8000
```
hoặc từ **host**:
```bash
curl http://192.168.122.105:8000
```
Output sau khi chạy command phải có dạng JSON kiểu `{"version": "0.21", ..., "is_user_admin": true}`.

---

## 9. Mạng libvirt cho guest

```bash
virsh net-list --all
virsh net-start default
virsh net-autostart default
```

Khi VM khởi động, card tap của nó tự gắn vào virbr0. Kiểm tra:

```bash
brctl show virbr0
```

---

## 10. Snapshot máy phân tích

CAPE **tự revert** VM về snapshot trước MỖI lần phân tích → môi trường luôn sạch.

### 10.1. Tạo snapshot `done`
VM phải đang **chạy** (agent sống, Defender đã tắt) khi chụp snapshot dạng "running":
```bash
virsh snapshot-create-as --domain cape1 --name done
```

### 10.2. Các lỗi snapshot cần tránh
- **Khoảng trắng đầu tên:** có space đầu → CAPE báo "snapshot not found". Kiểm tra bằng:
  ```bash
  virsh snapshot-list cape1 --name | cat -A 
  ```
- **`kvm.conf` phải trùng tuyệt đối** tên snapshot (`snapshot = done`).
- **Xóa snapshot cũ** cần cờ `--metadata` (block-commit dễ lỗi quyền trên file disk root:libvirt mode 600):
  ```bash
  virsh snapshot-delete cape1 --snapshotname <old_snapshot_name> --metadata
  ```
- **VM phải ở trạng thái SHUT OFF** để CAPE quản lý. Nếu để VM đang chạy → lỗi *"Trying to start a virtual machine that has not been turned off"* → CAPE đánh dấu *CuckooDeadMachine*.

### 10.3. Đưa VM về trạng thái CAPE quản
```bash
virsh destroy cape1                 # tắt VM
virsh list --all                    # cape1 = "shut off"
systemctl restart cape cape-processor cape-rooter
```

---

## 11. Chạy phân tích mẫu đầu tiên

### 11.1. Giải nén mẫu MalwareBazaar
ZIP của MalwareBazaar **mã hóa AES** (mật khẩu `infected`) — `unzip` thường **không mở được** ("need PK compat v5.1"). Dùng 7z bundled của CAPE:
```bash
mkdir -p /tmp/sample
/opt/CAPEv2/data/7zz x -pinfected /home/capev2/Downloads/<hash>.zip -o/tmp/sample/
chmod 644 /tmp/sample/*
ls -la /tmp/sample/
```

### 11.2. Submit file PE (KHÔNG submit file .zip)
```bash
cd /opt/CAPEv2
sudo -u cape /etc/poetry/bin/poetry run python3 utils/submit.py /tmp/sample/<hash>.exe
journalctl -u cape -f
```

Luồng đúng trong log:
```
Task #N: found useable machine cape1
Task #N: Enabled route 'none'.
Task #N: Guest is running CAPE Agent 0.21
... /store OK ...
Task #N: analysis completed successfully
```
Xem report tại web UI `http://192.168.210.128:8000`.

---

## 12. BẢNG LỖI & CÁCH KHẮC PHỤC

### 12.1. Bảng tổng hợp

| # | Lỗi / Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|---|
| 1 | Chọn nền tảng OS | `kvm-qemu.sh`/`cape2.sh` nhắm 24.04; 22.04 cần vá HWE-kernel, dễ lệch Python | Dùng **Ubuntu 24.04**; 24.04 không cần vá HWE-kernel |
| 2 | Build dừng giữa chừng khi mất SSH | Chạy build trực tiếp trên shell | Luôn build trong **tmux**; không exit/Ctrl+D trong tmux |
| 3 | `kvm-qemu.sh` còn `<WOOT>` | Chưa thay placeholder | `sed -i 's/<WOOT>/BXPC/g' kvm-qemu.sh` (9 chỗ → 0) |
| 4 | `apt`: *Conflicting values set for Signed-By* (MongoDB) | cape2.sh để lại `mongodb.list` cũ | `rm -f /etc/apt/sources.list.d/mongodb.list` rồi `apt update` |
| 5 | `mongod.service` không tồn tại sau khi cài | Unit file bị xóa, package "đã cài" | `apt-get install --reinstall mongodb-org-server` |
| 6 | Phân tích không kết nối được result server | `resultserver ip` mặc định `192.168.1.1` | Sửa thành `192.168.122.1` (dải virbr0) |
| 7 | `sudo: poetry: command not found` | poetry không trong PATH của user cape | Dùng full path `/etc/poetry/bin/poetry run ...` |
| 8 | `unzip`: *need PK compat. v5.1* | ZIP MalwareBazaar mã hóa AES | Dùng `/opt/CAPEv2/data/7zz x -pinfected ...` |
| 9 | Defender tự bật lại sau reboot | Tamper Protection còn bật | Tắt **Tamper Protection trước**, rồi GPO + registry, rồi reboot |
| 10 | Snapshot *"not found"* | Tên snapshot có **space đầu** / lệch `kvm.conf` | `snapshot-list --name \| cat -A`; sửa cho khớp tuyệt đối |
| 11 | *"Trying to start a VM that has not been turned off"* → **CuckooDeadMachine** | VM đang chạy khi CAPE muốn quản | `virsh destroy cape1` (tắt) → `systemctl restart cape ...` |
| 12 | Host mất internet, `ping` *Destination Host Unreachable* | VMware NAT (vmnet8) gián đoạn (đổi WiFi) | Sửa trên **máy thật**: ngắt/nối lại Network Adapter của VM hoặc restart vmnet8; KHÔNG sửa được trong VM |
| 13 | **`/store` → 500 Internal Server Error** | Agent `do_store` không tự tạo thư mục cha tạm | **Fix host-side: gọi `/mkdir` trước `/store`** (mục 12.2) |
| 14 | *Missed dependency: pyattck* | Thiếu lib cho module `[mitre]` | `sudo -u cape /etc/poetry/bin/poetry run pip install pyattck==7.1.2` |

**Cách fix lỗi guest không có folder temp:**
Tận dụng endpoint `/mkdir` có sẵn của agent — bảo CAPE **tạo thư mục cha trước khi `/store`**. Vá trong `guest.py` của host (`chr(92)` = ký tự `\` để né escape):
```bash
cp /opt/CAPEv2/lib/cuckoo/core/guest.py /opt/CAPEv2/lib/cuckoo/core/guest.py.bak2
sed -i 's|\(^[[:space:]]*\)self\.post("/store", files=files, data=data)|\1self.post("/mkdir", data={"dirpath": data["filepath"].rsplit(chr(92),1)[0]})\n\1self.post("/store", files=files, data=data)|' \
  /opt/CAPEv2/lib/cuckoo/core/guest.py
grep -n '/mkdir\|self.post("/store"' /opt/CAPEv2/lib/cuckoo/core/guest.py
systemctl restart cape cape-processor cape-rooter
```

**Dọn dẹp sau khi xác nhận chạy được**:
```bash
sed -i '/agent_err.txt/d' /opt/CAPEv2/lib/cuckoo/core/guest.py
systemctl restart cape cape-processor
```
---

## 13. Ghi chú vận hành

- **An toàn mạng:** `route = none` cách ly hoàn toàn guest khỏi internet → chạy malware thật an toàn. Muốn quan sát C2/DNS mà không thoát ra ngoài → `route = inetsim`.
- **Mỗi lần phân tích:** đảm bảo VM `cape1` ở trạng thái **shut off** trước; CAPE tự revert về snapshot `done` và khởi động. KHÔNG tự `virsh start`/revert thủ công rồi để VM chạy.
- **Revert snapshot dạng external** chậm nhưng ổn định.
- **Cập nhật snapshot:** nếu cần thay đổi trong guest (cài thêm tool, sửa agent...), phải khởi động VM, thực hiện thay đổi, **chụp lại** `done`, rồi `virsh destroy` để CAPE quản tiếp.
- **VirusTotal & cài gói** cần internet host → khôi phục VMware NAT trên máy thật khi cần.
- **Chu kỳ chạy chuẩn:**
  ```bash
  virsh destroy cape1
  systemctl restart cape cape-processor cape-rooter
  /opt/CAPEv2/data/7zz x -pinfected <mau>.zip -o/tmp/sample/ && chmod 644 /tmp/sample/*
  cd /opt/CAPEv2 && sudo -u cape /etc/poetry/bin/poetry run python3 utils/submit.py /tmp/sample/<mau>.exe
  journalctl -u cape -f
  ```

---
