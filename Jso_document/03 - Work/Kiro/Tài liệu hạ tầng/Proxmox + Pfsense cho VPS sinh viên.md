# Tài liệu hạ tầng: Proxmox + pfSense cho VPS sinh viên

Phiên bản 4.0 · 17/12/2026 · Theo phần cứng hiện có (Dell R630, pfSense i3-3320, 2 switch TP-Link 5 cổng) và ngân sách sinh viên. Chưa đối chiếu với cấu hình đang chạy.

## 1. Kết luận

**Không cần thay server.** Dell R630 có CPU thừa sức cho 50 VPS. Thứ thiếu là **RAM** (16 GB) và **SSD cho VM** (chỉ có 1 ổ boot 240 GB). Mua đúng hai thứ này theo từng giai đoạn là đủ, vốn bỏ ra thấp nhất.

|Hạng mục|Hiện trạng|Đánh giá|Hành động|
|---|---|---|---|
|Dell R630 (Kiro)|2× E5-2680 v4, 16 GB RAM, 1 SSD 240 GB|CPU rất dư; RAM và đĩa thiếu|Nâng RAM và thêm 2 SSD|
|pfSense|i3-3320, 8 GB, HDD 75 GB, NIC 2 cổng|Đủ định tuyến 1 Gbps và HAProxy cho 50 VPS|Thay HDD bằng SSD nhỏ cũ; backup config|
|2 switch TP-Link 5 cổng|Không VLAN|Đủ cho mạng nội bộ|Giữ; Kiro nối thẳng pfSense|
|Dell C2100 (nội bộ)|Dual X5500, 76 GB|Cũ, hao điện|Giữ; lên kế hoạch thay dần|
|TrueNAS (ThinkStation S30)|Lưu dữ liệu|Không liên quan VPS|Giữ nguyên, Kiro không được chạm|

**Rủi ro cần xử lý trước khi thu tiền:** một ổ SSD duy nhất không dự phòng, chưa có backup, chưa có UPS, và chưa đo điện năng.

**Giả định:** router Viettel 192.168.1.1, pfSense WAN 192.168.1.99, Public IPv4; mạng nội bộ 10.0.1.0/24 và storage 10.10.10.0/24 giữ nguyên; pfSense còn một cổng onboard trống.

## 2. Đánh giá Dell R630

|Thành phần|Đánh giá|
|---|---|
|CPU|28 core / 56 luồng, có AVX2, nên chọn CPU type `x86-64-v3` cho VM. Dư sức cho 50 VPS nhỏ|
|RAM|24 khe DDR4 ECC, hiện chỉ dùng 16 GB. Đây là điểm nghẽn chính|
|Đĩa|Chỉ 1 SSD boot; cần SSD riêng cho VM|
|Mạng|Thường có 4 cổng 1 GbE hoặc 2×10 GbE + 2×1 GbE tùy cấu hình; chỉ dùng 1 cổng|
|Quản trị|iDRAC8, phải cách ly, không public|
|Nguồn|Hai PSU, nên cắm qua UPS|

**Kiểm tra trên máy thật:**

- `dmidecode -t memory`: số thanh, dung lượng, loại (RDIMM hay LRDIMM), tốc độ.
- Loại khay đĩa: 8 hay 10 khay 2,5 inch, hay bản 4 khay 3,5 inch.
- Controller là PERC H330, H730 hay HBA330. Dòng H330 và H730 có chế độ HBA, phù hợp ZFS.
- Tên các cổng mạng (`ip -br link`) và loại card.

### 2.1. RAM: bước nâng cấp rẻ nhất, hiệu quả nhất

Giả định 1,3 triệu là giá một thanh 16 GB, và 16 GB hiện có là **một thanh duy nhất** (đã xác nhận, loại RDIMM DDR4 ECC). Khi đó **CPU thứ hai không có RAM riêng**, làm máy chậm hơn mức cần có. Nên cắm đều cả hai CPU: tối thiểu 4 thanh, lý tưởng 8 thanh để dùng đủ các kênh bộ nhớ.

Mua cùng loại với thanh đang có (RDIMM DDR4 ECC, cùng tốc độ), không trộn RDIMM với LRDIMM. Không dùng UDIMM không ECC.

|Mức|Số thanh 16 GB|Tổng RAM|Chi thêm|Sức chứa tham khảo|Doanh thu tối đa/tháng (giá niêm yết)|
|---|---|---|---|---|---|
|Hiện tại|1|16 GB|0|Chỉ thử nghiệm 4–6 VPS nhỏ|Chưa thu tiền|
|Giai đoạn 1|4|64 GB|3 thanh, 3,9 triệu|~21 người thuê (8 Mầm, 8 Cơ bản, 3 Nâng cao, 2 Cụm Lab)|2,37 triệu|
|Giai đoạn 2|8|128 GB|thêm 4 thanh, 5,2 triệu|~47 người thuê (18 Mầm, 18 Cơ bản, 6 Nâng cao, 5 Cụm Lab)|5,32 triệu|

Cách tính: 10 GB cho host và cache ZFS, 4–6 GB cho VM Kiro, phần còn lại chia cho VPS, không bán vượt RAM. Doanh thu tính khi kín chỗ; thực tế thường 50–70%.

Sau khi lắp RAM mới, chạy chẩn đoán bộ nhớ (Dell F10 hoặc MemTest86) một lượt đầy đủ trước khi cho VPS chạy.

## 3. Lưu trữ tiết kiệm

|Vai trò|Ổ|Ghi chú|
|---|---|---|
|Boot Proxmox, ISO, template container|SSD 240 GB hiện có|Chấp nhận 1 ổ khi đang bắt đầu; sao lưu `/etc/pve` mỗi tuần|
|Đĩa VM của người thuê và database Kiro|2 SSD cùng loại, ZFS mirror|Mua mới, hoặc enterprise cũ còn bảo hành|
|Mở rộng giai đoạn 2|Thêm 2 SSD thành mirror thứ hai|ZFS cộng dung lượng, không cần dựng lại|

### 3.1. Chọn dung lượng

- **2× 1,92 TB (dùng được ~1,9 TB):** đủ giai đoạn 1 (~21 người thuê cần khoảng 0,9 TB) và còn dư. Khuyến nghị.
- **2× 960 GB:** rẻ hơn, chỉ nên nếu bán dưới 15 VPS. Giữ pool dưới 80% đầy, nên dễ hết chỗ.
- Giai đoạn 2 cần khoảng 2,4 TB dùng được, tức thêm một mirror nữa.

### 3.2. Chọn loại ổ

- Ổ enterprise có tụ chống mất điện (PLP): Samsung PM883/PM893, Micron 5300/5400, Intel/Solidigm D3-S4510/S4520, Kingston DC600M.
- Không dùng SSD tiêu dùng QLC cho đĩa VM: độ trễ tăng vọt khi đầy và mòn nhanh.
- **Ổ cũ** là cách tiết kiệm nhất vì giá SSD mới đang biến động mạnh. Trước khi mua, yêu cầu ảnh chụp SMART: Percentage Used, Power-On Hours, Reallocated Sectors. Chọn nơi bán có bảo hành và cho đổi trả.
- Không dùng HDD cho đĩa người thuê: vài trăm IOPS không đủ cho nhiều VM chạy cùng lúc.

### 3.3. RAID và hệ thống file

- **Khuyến nghị:** PERC ở chế độ HBA, ZFS mirror (`ashift=12`, nén `lz4`, tắt atime, bật autotrim). Giới hạn ARC khoảng 8 GB khi có 64 GB RAM.
- **Nếu card không có chế độ HBA:** RAID1 phần cứng của PERC và LVM-thin. Mất kiểm tra checksum nhưng tiết kiệm vài GB RAM cho ARC.
- Không dùng RAID5/RAIDZ cho đĩa VM.

## 4. Mạng

### 4.1. Kiến trúc

```
Internet -- Router Viettel -- [WAN] pfSense [LAN] -- Switch TP-Link #1 -- C2100, TrueNAS, máy quản trị
                                    |                    10.0.1.0/24
                              [OPT1: trunk]
                                    |
                            Dell R630 cổng 1
                              |-- VLAN 20  Student  10.0.20.0/24
                              |-- VLAN 21  MGMT     10.0.21.0/24
                              +-- VLAN 30  DMZ      10.0.30.0/24  (VM Kiro)

C2100 -- 10.10.10.0/24 cáp trực tiếp -- TrueNAS (giữ nguyên)
Mạng riêng từng người thuê: VNet t001..t050, chỉ nằm trong Proxmox
```

|Vùng|Subnet|Gateway|Thành phần|
|---|---|---|---|
|Nội bộ|10.0.1.0/24|10.0.1.1|Giữ nguyên|
|Student|10.0.20.0/24|10.0.20.1|VPS .11–.200|
|MGMT|10.0.21.0/24|10.0.21.1|Proxmox 10.0.21.10|
|DMZ|10.0.30.0/24|10.0.30.1|VM Kiro 10.0.30.10|
|OOB (khi có switch VLAN)|10.0.99.0/24|10.0.99.1|iDRAC|

Không cắm cổng nào của R630 vào switch nội bộ. Switch TP-Link thứ hai dùng làm switch phụ cho mạng nội bộ, không dùng cho Kiro.

### 4.2. Khoản mua nhỏ nên làm: switch có VLAN

Chưa có switch VLAN thì **bỏ trống cổng mạng iDRAC** và dùng màn hình rời khi cần can thiệp. Khi có ngân sách, mua một switch 8 cổng hỗ trợ 802.1Q (ví dụ dòng TP-Link Easy Smart TL-SG108E; kiểm tra hỗ trợ VLAN trước khi mua) và chèn vào giữa pfSense và R630: cổng nối pfSense và cổng nối R630 là trunk, iDRAC là access VLAN 99. Cấu hình pfSense và Proxmox không đổi.

### 4.3. pfSense

Tạo VLAN 20, 21, 30 (và 99 về sau) trên cổng onboard còn trống. Kiểm tra cổng này không phải chip Realtek kém ổn định với VLAN; nếu có, dùng một cổng trên card dual port. Không tạo route tới 10.10.10.0/24.

Alias `RFC1918_NETS` = 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16. Rule xử lý từ trên xuống.

|Interface|Thứ tự rule|
|---|---|
|STUDENT|Pass DNS, NTP, ping gateway → Block This Firewall → Block RFC1918_NETS → Block TCP 25 → Pass Internet|
|DMZ|Pass DNS, NTP → Pass 10.0.30.10 tới 10.0.21.10:8006 → Block This Firewall → Block RFC1918_NETS → Pass TCP 80, 443, 587|
|MGMT|Pass DNS, NTP → Block This Firewall → Block RFC1918_NETS → Pass TCP 80, 443|
|OOB|Chỉ máy quản trị tới iDRAC cổng 443 và 5900; chặn mọi thứ ra ngoài|
|LAN|Giữ nguyên; sau khi ổn định, chỉ cho máy quản trị tới các mạng mới|

### 4.4. Truy cập từ Internet

|Nhu cầu|Cách làm|
|---|---|
|Web Kiro|WAN 443 → HAProxy trên pfSense → 10.0.30.10; chứng chỉ qua gói ACME|
|SSH vào VPS|Tạo sẵn NAT WAN 22011–22060 → 10.0.20.11–.60, cổng 22|
|Cụm nhiều VM|Một VM đầu cụm nhận SSH, các VM khác đi qua mạng riêng|
|Quản trị|WireGuard|

Chuyển pfSense Web UI sang cổng khác trước khi bật HAProxy trên 443. Router Viettel đặt DMZ Host là 192.168.1.99. Không NAT cổng 8006 hay iDRAC.

## 5. Proxmox trên R630

### 5.1. Mạng

`/etc/network/interfaces` (thay `eno1` bằng tên thật):

```
auto lo
iface lo inet loopback

iface eno1 inet manual

auto vmbr0
iface vmbr0 inet manual
    bridge-ports eno1
    bridge-stp off
    bridge-fd 0
    bridge-vlan-aware yes
    bridge-vids 20 21 30

auto vmbr0.21
iface vmbr0.21 inet static
    address 10.0.21.10/24
    gateway 10.0.21.1

source /etc/network/interfaces.d/*
```

### 5.2. SDN cho người thuê

|Mạng|Cấu hình|Card trên VM|
|---|---|---|
|`stud20`|Zone VLAN trên vmbr0, tag 20, bật Isolate Ports|net0: ra Internet, VPS không thấy nhau|
|`t001`–`t050`|Zone Simple, không subnet, không SNAT, tạo sẵn|net1: mạng nội bộ của một người thuê|

VM Kiro dùng vmbr0 với VLAN tag 30. Không người thuê nào được gắn card vào vmbr0.

### 5.3. Firewall của VPS

Bật firewall ở Datacenter, VM và card net0. Trước khi bật, cho phép máy quản trị vào 8006 và 22. Tắt firewall trên net1 vì mạng đó chỉ thuộc một người thuê.

```
[OPTIONS]
enable: 1
macfilter: 1
ipfilter: 1
policy_in: DROP
policy_out: ACCEPT

[IPSET ipfilter-net0]
10.0.20.11

[RULES]
IN ACCEPT -i net0 -p tcp -dport 22
IN ACCEPT -i net0 -p tcp -dport 80
IN ACCEPT -i net0 -p tcp -dport 443
IN ACCEPT -i net0 -p icmp
```

Giới hạn đĩa và băng thông từng VM bằng `mbps_rd`, `mbps_wr`, `iops_rd`, `iops_wr` và `rate` trên card mạng, để một người không làm chậm cả hệ thống.

## 6. Ứng dụng Kiro

Web public là bề mặt tấn công lớn nhất, nên **không cài trực tiếp lên Proxmox host**. VM đề xuất: 2 vCPU, 4 GB RAM ở giai đoạn 1 (lên 4 vCPU, 6 GB ở giai đoạn 2), database chỉ nghe nội bộ.

**Kết nối Proxmox:** user riêng, API token bật privilege separation, không dùng `root@pam`. Quyền chỉ cấp trên pool sinh viên, template, storage và các VNet cần dùng:

- `VM.Allocate`, `VM.Clone`, `VM.Audit`, `VM.PowerMgmt`, `VM.Console`
- `VM.Config.CPU`, `VM.Config.Memory`, `VM.Config.Disk`, `VM.Config.Network`, `VM.Config.Cloudinit`, `VM.Config.Options`
- `Datastore.AllocateSpace`, `SDN.Use`

**Ứng dụng phải tự ép ở phía server:**

- VMID, IP, bridge, VNet do hệ thống cấp, không nhận từ người dùng.
- Mọi thao tác kiểm tra VM thuộc đúng tài khoản.
- Quota CPU, RAM, đĩa, băng thông và ngày hết hạn.
- Firewall và IP filter được tạo trước khi VM khởi động.
- MFA cho admin, giới hạn số lần đăng nhập, ghi audit log.
- Console đi qua web Kiro; sinh viên không truy cập 8006.

## 7. Chi phí vận hành và giá trên hiệu năng

- **Điện:** mỗi 100 W chạy liên tục tốn khoảng 72 kWh mỗi tháng. Dùng ổ cắm đo điện để đo công suất thật của pfSense, C2100, R630 và TrueNAS, rồi nhân với đơn giá trên hóa đơn của bạn. Con số này thường là khoản chi lớn nhất sau khi đã mua phần cứng.
- **Hoàn vốn RAM giai đoạn 1:** nếu kín khoảng một nửa chỗ (~1,2 triệu mỗi tháng theo giá niêm yết), 3,9 triệu hoàn lại sau khoảng 3–4 tháng, chưa tính SSD và điện.
- **Không bán vượt RAM.** Hết chỗ thì mở danh sách chờ thay vì nhận thêm.
- **Thu trước theo quý** để có tiền mua phần cứng giai đoạn sau.
- **Phí khác:** tên miền, backup ngoài máy, cổng thanh toán, thuế. Xem thêm phần pháp lý trong tài liệu bảng gói.

## 8. Khi nào nên thay hoặc thêm thiết bị

R630 không cần thay. Chỉ cân nhắc các thiết bị sau khi doanh thu cho phép:

|Nhu cầu|Gợi ý|Lý do|
|---|---|---|
|Hết RAM của R630|Thêm thanh RAM (còn tới 24 khe)|Rẻ nhất, không đổi gì khác|
|Cần node thứ hai hoặc dự phòng|Một Dell R630 hoặc R640 cũ|Cùng nền tảng DDR4, dễ quản lý|
|Thay Dell C2100 để giảm điện|Mini PC doanh nghiệp cũ (Dell OptiPlex Micro, HP EliteDesk 800, Lenovo ThinkCentre Tiny), RAM 32–64 GB|Điện năng thấp hơn rất nhiều, chạy được dịch vụ nội bộ|
|pfSense dự phòng hoặc thay i3-3320|Mini PC firewall 4 cổng Intel i226 (loại dùng chip N100)|Điện thấp, nhiều cổng, dựng được CARP|
|Backup|Máy cũ cùng 2 HDD chạy Proxmox Backup Server|Rẻ, tách khỏi máy Kiro|
|Quản lý iDRAC và VLAN|Switch 8 cổng hỗ trợ 802.1Q|Mục 4.2|

## 9. Lộ trình theo vốn

|Giai đoạn|Việc làm|Chi phí|Mở bán|
|---|---|---|---|
|0|Backup config; kiểm tra phần cứng mục 2; dựng VLAN, SDN, firewall, VM Kiro; thử với người dùng bạn bè|0 đồng|Tối đa 5 người dùng thử, chưa thu tiền|
|1|RAM lên 64 GB; thêm 2 SSD (mirror); thay HDD của pfSense bằng SSD nhỏ; UPS|3,9 triệu RAM, SSD, UPS|Tối đa ~20 người thuê|
|2|RAM lên 128 GB; thêm mirror SSD thứ hai; backup ngoài máy|5,2 triệu RAM, SSD|Tối đa ~50 người thuê|
|3|Switch VLAN cho iDRAC, Proxmox Backup Server, thay C2100, pfSense dự phòng|Tùy tình hình|Hạ tầng bền hơn|

Chuyển giai đoạn khi kín trên 60% chỗ hoặc có danh sách chờ.

**Mỗi lần thay đổi mạng:** backup config pfSense, cấu hình khi chưa cắm cáp, đổi mạng R630 từ console. **Khôi phục:** nạp lại config pfSense, khôi phục `/etc/network/interfaces`, cắm lại cáp cũ.

## 10. Kiểm thử nghiệm thu

|Kiểm thử|Kỳ vọng|Đạt|
|---|---|---|
|VPS ra Internet, phân giải DNS|Được|☐|
|VPS tới 10.0.1.x, 10.0.21.x, 10.0.30.x, 192.168.1.x|Chặn|☐|
|VPS tới 10.10.10.x|Chặn|☐|
|VPS A tới VPS B của người khác, cả hai card|Chặn|☐|
|Hai VM cùng cụm qua net1|Được|☐|
|VPS giả IP hoặc MAC|Chặn|☐|
|VM Kiro tới 10.0.21.10:8006|Được|☐|
|VM Kiro tới SSH host hoặc mạng nội bộ|Chặn|☐|
|Sinh viên sửa VMID trong request|Bị từ chối|☐|
|Internet tới web Kiro và port SSH được cấp|Được|☐|
|Internet tới 8006, pfSense, iDRAC|Chặn|☐|
|Rút điện R630 khi UPS đang chạy|Tắt máy an toàn|☐|
|Dịch vụ công ty|Hoạt động bình thường|☐|

## 11. Vận hành

- **Giám sát:** RAM, IOPS, độ trễ đĩa, SMART và độ mòn SSD, băng thông từng VPS, log đăng nhập. Dùng công cụ miễn phí như Uptime Kuma hoặc Grafana.
- **Lạm dụng:** quy định cấm scan, spam, đào coin; khóa VPS nhanh.
- **Cập nhật:** Proxmox, pfSense, firmware iDRAC, web Kiro và thư viện của nó.
- **Backup:** sao lưu `/etc/pve`, config pfSense và database Kiro hằng ngày ra ngoài máy; thử restore định kỳ.

## 12. Cần xác nhận

- [ ] Kết quả `dmidecode -t memory`: tốc độ và part number của thanh RDIMM hiện có (đã biết: 1 thanh 16 GB, RDIMM DDR4 ECC)
- [ ] Loại khay đĩa và controller của R630 (có chế độ HBA không)
- [ ] Các cổng mạng của R630 và cổng onboard còn trống của pfSense (chip gì)
- [ ] Switch TP-Link thứ hai đang dùng vào việc gì
- [ ] Công suất thực của từng máy và đơn giá điện
- [ ] Upload của gói Viettel và điều khoản cho thuê VPS
- [ ] Web Kiro hiện cài thẳng trên host hay trong VM