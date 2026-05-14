# ĐỀ ÔN TẬP NÂNG CAO — CHƯƠNG 6: THE LINK LAYER AND LANs

**Môn:** Mạng Máy Tính | **Tài liệu:** Kurose & Ross, Computer Networking: A Top-Down Approach, 8th Ed.
**Đối tượng:** Sinh viên năm 2, Khoa học Máy tính
**Mức độ:** Nâng cao — cạnh tranh trí tuệ, yêu cầu hiểu sâu và tính toán

---

## PHẦN A — TÓM TẮT KIẾN THỨC CỐT LÕI VÀ SƠ ĐỒ TƯ DUY

### A.1 Tóm tắt kiến thức theo từng chủ đề

#### 1. Tổng quan Link Layer

- **Node (nút):** host và router. **Link:** kênh truyền thông nối các nút liền kề (wired, wireless, LAN).
- **Frame:** đơn vị dữ liệu tầng 2 (link layer), đóng gói datagram từ tầng mạng.
- **Dịch vụ chính:** framing, link access, reliable delivery, error detection/correction, flow control, half-duplex/full-duplex.
- **Triển khai:** trong Network Interface Card (NIC) — phần cứng + firmware + phần mềm.

#### 2. Error Detection & Correction

| Phương pháp | Nguyên lý | Khả năng |
|---|---|---|
| **Single-bit Parity** | Thêm 1 bit parity (even/odd) | Phát hiện lỗi 1 bit; không sửa được |
| **2D Parity** | Parity theo hàng + cột | Phát hiện VÀ sửa được lỗi 1 bit |
| **Internet Checksum** | Tổng bù 1 các từ 16-bit | Phát hiện lỗi, tầng transport; yếu hơn CRC |
| **CRC** | Chia XOR đa thức nhị phân | Phát hiện tất cả burst error ≤ r bit |

**CRC — Quy trình:** D (d bit) + G (r+1 bit) → D·2^r → chia XOR cho G → dư R (r bit) → Truyền D·2^r XOR R → Nhận: chia cho G, dư ≠ 0 = lỗi.

#### 3. Multiple Access Protocols

| Họ | Giao thức | Đặc điểm |
|---|---|---|
| **Channel Partitioning** | TDMA, FDMA | Chia cố định; lãng phí khi tải thấp |
| **Random Access** | Slotted ALOHA, Pure ALOHA, CSMA, CSMA/CD | Cho phép xung đột, có phục hồi |
| **Taking Turns** | Polling, Token Passing | Single point of failure |

- **Slotted ALOHA:** max = 1/e ≈ 37%. **Pure ALOHA:** max = 1/(2e) ≈ 18%.
- **CSMA/CD:** Binary Backoff K ∈ {0,...,2^m-1}, đợi K×512 bit-time. Min frame = 2×d_prop×R.
- **Efficiency CSMA/CD:** 1/(1+5·t_prop/t_trans).

#### 4. LANs — Addressing & ARP

| | MAC | IP |
|---|---|---|
| Bit | 48 | 32 |
| Cấu trúc | Flat | Hierarchical |
| Phạm vi | Local (subnet) | Global |

- **ARP:** Request=broadcast, Reply=unicast. Table {IP,MAC,TTL≈20min}.
- **Cross-subnet:** IP giữ nguyên end-to-end; MAC thay đổi mỗi hop.

#### 5. Ethernet Frame

Preamble(7B) + SFD(1B) + Dst(6B) + Src(6B) + Type(2B) + Payload(46-1500B) + CRC(4B). Connectionless, Unreliable, CSMA/CD.

#### 6. Switch

Layer-2, transparent, self-learning. Forward/filter/flood. Phân tách collision domain, KHÔNG broadcast domain.

#### 7. VLANs

Port-based, trunk port, 802.1Q (4B tag, 12-bit VLAN ID = 4096). Inter-VLAN routing qua router.

#### 8. Data Center

TOR → Tier-2 → Tier-1 → Border. Multipath, load balancer (app-layer routing).


### A.2 Sơ đồ tư duy (Mind Map)

```
Chương 6: The Link Layer and LANs
│
├── 1. GIỚI THIỆU: node, link, frame, NIC
├── 2. ERROR DETECTION
│   ├── Single-bit parity → phát hiện 1 bit
│   ├── 2D parity → phát hiện VÀ sửa 1 bit
│   ├── Internet Checksum (transport layer)
│   └── CRC: D·2^r mod G = R, burst error ≤ r
├── 3. MULTIPLE ACCESS
│   ├── TDMA, FDMA (channel partitioning)
│   ├── Slotted ALOHA (37%), Pure ALOHA (18%)
│   ├── CSMA/CD: collision detect + backoff + min frame
│   └── Polling, Token passing
├── 4. LANs & ARP
│   ├── MAC: 48-bit flat | IP: 32-bit hierarchical
│   └── ARP: request=broadcast, reply=unicast
├── 5. ETHERNET: Preamble(7)+SFD(1)+Dst+Src+Type+Payload(46-1500)+CRC
├── 6. SWITCHES: L2, self-learning, forward/filter/flood
├── 7. VLANs: 802.1Q (4B, 12-bit ID), trunk, inter-VLAN routing
├── 8. MPLS: label-based forwarding, fast reroute
└── 9. DATA CENTER: TOR→Tier2→Tier1→Border, multipath
```

---

## PHẦN B — PHẠM VI CHI TIẾT

| Chủ đề | Dạng | Mức |
|---|---|---|
| CRC | Tính R, chuỗi truyền | Tính toán |
| ALOHA | P(success), efficiency | Tính toán + LT |
| CSMA/CD | Min frame, backoff | Tính toán |
| ARP | Cross-subnet addressing | Tình huống |
| Switch | Self-learning, forwarding | Tình huống |
| Ethernet Frame | Cấu trúc, kích thước | LT + bẫy |
| VLAN | Trunk, 802.1Q | Lý thuyết |
| Switch vs Router | L2 vs L3 | So sánh |

---

## PHẦN C — CÂU HỎI TRẮC NGHIỆM (75 câu)

### MỤC I — ERROR DETECTION (Câu 1-10)

**Câu 1.** D = 101110, G = 1011 (r=3). Remainder R:
A. 100 | B. 011 | C. 110 | D. 101

**Câu 2.** CRC với G bậc r. Đúng:
A. Phát hiện burst = r+1 | B. Phát hiện burst ≤ r | C. Phát hiện burst ≤ r+1 | D. Phát hiện burst < r

**Câu 3.** D = 1001, G = 1101 (r=3). Transmitted bits:
A. 1001110 | B. 1001011 | C. 1001101 | D. 1001001

**Câu 4.** 2D parity:
A. Chỉ phát hiện 1 bit | B. Sửa 2 bit | C. Phát hiện VÀ sửa 1 bit | D. Phát hiện burst bất kỳ

**Câu 5.** Even parity cho 1011001. Parity bit:
A. 0 | B. 1 | C. Không xác định | D. Phụ thuộc giao thức

**Câu 6.** Internet checksum dùng ở tầng:
A. Link | B. Transport | C. Network | D. Application

**Câu 7.** CRC ưu tiên ở link layer vì:
A. Tính nhanh hơn | B. Phát hiện burst error mạnh hơn | C. Không cần hardware | D. Checksum chỉ IPv6

**Câu 8.** G = 10011 (r=4). R có bao nhiêu bit:
A. 3 | B. 4 | C. 5 | D. 8

**Câu 9.** Receiver kiểm tra CRC:
A. Tính lại CRC so sánh | B. Chia T cho G; dư=0 OK | C. Cộng bytes | D. So bản sao

**Câu 10.** Phát biểu SAI:
A. Error detection < 100% | B. EDC lớn hơn → tốt hơn | C. 2D parity sửa 1 bit | D. Single-bit parity sửa 1 bit


### MỤC II — MULTIPLE ACCESS (Câu 11-25)

**Câu 11.** Slotted ALOHA, N nút, prob p. P(1 nút cho trước thành công):
A. p(1-p)^N | B. p(1-p)^(N-1) | C. Np(1-p)^(N-1) | D. p^N

**Câu 12.** Max efficiency Slotted ALOHA (N→∞):
A. 1/(2e)≈18% | B. 1/e≈37% | C. 50% | D. 2/e≈74%

**Câu 13.** Pure ALOHA kém hơn vì:
A. Cần đồng bộ | B. Vulnerable period gấp đôi | C. Không retransmit | D. Chia slot

**Câu 14.** Slotted ALOHA 5 nút, p=1/5. P(ít nhất 1 thành công):
A. 5×(1/5)×(4/5)^4 | B. 1-(4/5)^5 | C. (1/5)^5 | D. 5×(1/5)

**Câu 15.** CSMA cải thiện bằng:
A. Chia slot | B. Carrier sensing | C. Loại bỏ xung đột | D. Token

**Câu 16.** CSMA vẫn xung đột vì:
A. Không nghe được | B. Propagation delay | C. Không detect | D. Frame khác size

**Câu 17.** CSMA/CD sau m=3, K từ:
A. {0,1} | B. {0,...,3} | C. {0,...,7} | D. {0,...,15}

**Câu 18.** Backoff unit 10BASE-T:
A. 512 bit-time | B. 1 ms | C. Max frame time | D. RTT

**Câu 19.** R=10Mbps, d_prop=25.6μs. Min frame:
A. 256 bit | B. 512 bit | C. 1024 bit | D. 64 bit

**Câu 20.** Lý do min frame:
A. Payload đủ | B. Phát hiện xung đột trước khi hết frame | C. Giảm overhead | D. Switch đọc header

**Câu 21.** 1/(1+5t_prop/t_trans) → 1 khi:
A. t_prop lớn, t_trans nhỏ | B. t_prop nhỏ, t_trans lớn | C. Cả hai lớn | D. Cả hai nhỏ

**Câu 22.** Polling:
A. Không single point of failure | B. Master mời nút | C. Nút tự quyết | D. Hơn random access mọi tải

**Câu 23.** TDMA ít nút:
A. Slot idle lãng phí | B. Xung đột | C. Backoff | D. Không full-duplex

**Câu 24.** CSMA/CD vs CSMA/CA:
A. CD wireless, CA wired | B. CD wired detect; CA wireless avoid | C. Cả hai jam | D. CA hiệu suất hơn Ethernet

**Câu 25.** Slotted ALOHA N=10, p*=0.1. P(bất kỳ thành công):
A. 10×0.1×0.9^9≈0.387 | B. 0.1×0.9^9 | C. 10×0.1^10 | D. 1-0.9^10

### MỤC III — MAC & ARP (Câu 26-35)

**Câu 26.** MAC address:
A. 32bit hierarchical | B. 48bit flat NIC | C. 48bit hierarchical DHCP | D. 32bit flat ROM

**Câu 27.** ARP request MAC dst:
A. Host đích | B. Router | C. FF-FF-FF-FF-FF-FF | D. 00-00-00-00-00-00

**Câu 28.** ARP reply:
A. Broadcast | B. Unicast | C. Multicast | D. Anycast

**Câu 29.** A→B qua R. Frame A→R:
A. MAC dst=B | B. MAC dst=R(subnet A) | C. MAC src=R | D. MAC dst=broadcast

**Câu 30.** Frame R→B:
A. IP src=R | B. MAC src=R(subnet B), IP src=A | C. MAC src=R(subnet A) | D. MAC src=A, dst=B

**Câu 31.** SAI về MAC vs IP:
A. MAC local, IP global | B. MAC flat portable | C. MAC thay đổi mỗi hop | D. MAC=IEEE, IP=ICANN

**Câu 32.** TTL trong ARP table:
A. IP datagram lifetime | B. Xóa entry ≈20min | C. Hop count | D. Resend wait

**Câu 33.** A,B cùng subnet, A chưa biết MAC B:
A. Request broadcast→Reply broadcast | B. Request broadcast→Reply unicast | C. Request unicast | D. DNS

**Câu 34.** Cross-subnet, A cần MAC:
A. Host B | B. Default gateway | C. DNS server | D. Không cần

**Câu 35.** ARP đúng:
A. Xuyên subnet | B. Chỉ 1 subnet | C. Cả hai broadcast | D. Vĩnh viễn


### MỤC IV — ETHERNET (Câu 36-42)

**Câu 36.** Preamble+SFD tổng:
A. 7B | B. 8B | C. 4B | D. 6B

**Câu 37.** SFD value:
A. 10101010 | B. 10101011 | C. 11111111 | D. 10110101

**Câu 38.** Payload min:
A. 0B | B. 46B | C. 64B | D. 1500B

**Câu 39.** NIC nhận frame dst không khớp, không broadcast:
A. Lên tầng mạng | B. Discard | C. Gửi lại sender | D. Chuyển switch

**Câu 40.** Connectionless unreliable:
A. Bắt tay, không ACK | B. Không bắt tay, không ACK | C. Có ARQ | D. Unreliable chỉ wireless

**Câu 41.** Type field:
A. VLAN ID | B. Demux tầng trên | C. Payload size | D. Checksum

**Câu 42.** Bus Ethernet:
A. Collision domain riêng | B. Cùng collision domain | C. Full-duplex | D. Không CSMA/CD

### MỤC V — SWITCHES (Câu 43-52)

**Câu 43.** Switch tầng:
A. 1 | B. 2 | C. 3 | D. 4

**Câu 44.** src=AA if1, dst=BB unknown:
A. Drop | B. Ra if1 | C. Flood trừ if1 | D. ARP

**Câu 45.** Sau câu 44 thêm:
A. {BB,if1} | B. {AA,if1} | C. {AA,unknown} | D. Không

**Câu 46.** dst=CC từ if3, CC ở if3:
A. Forward if3 | B. Drop | C. Flood | D. ICMP

**Câu 47.** A[1]Switch[2]B,[3]C,[4]D. Trống. A→C rồi C→A:
A. Flood 2,3,4; Forward 1 | B. Forward 3; Forward 1 | C. Cả hai flood | D. Flood; Flood trừ 3

**Câu 48.** SAI Switch vs Router:
A. Router routing algo | B. Switch self-learn | C. Switch tách broadcast | D. Router tách broadcast

**Câu 49.** Switch transparent:
A. Thấy traffic | B. Host không biết | C. Không MAC | D. Không lưu frame

**Câu 50.** Hai switch, self-learning:
A. Không hoạt động | B. Bình thường | C. Cấu hình thủ công | D. Cần spanning tree

**Câu 51.** Link host-switch:
A. Chia sẻ collision | B. Collision domain riêng | C. Half-duplex | D. Không Ethernet

**Câu 52.** A→A' và B→B' OK, nhưng:
A. C→A' cũng OK | B. C→A' KHÔNG đồng thời | C. Tất cả OK | D. Chỉ 1 cặp

### MỤC VI — VLANs (Câu 53-60)

**Câu 53.** Động lực VLAN:
A. Tăng tốc | B. Thu hẹp broadcast domain | C. Thay router | D. Bỏ switch

**Câu 54.** Port-based VLAN:
A. Phải cùng switch | B. Broadcast domain riêng | C. Không cần router | D. Không đổi

**Câu 55.** Trunk port:
A. Host-switch | B. Nhiều VLAN giữa switch | C. Switch-Internet | D. Chia port

**Câu 56.** 802.1Q tag:
A. 2B | B. 4B (TPID 2B + TCI 2B) | C. 8B | D. 6B

**Câu 57.** TPID:
A. 0x0800 | B. 0x0806 | C. 0x8100 | D. 0x86DD

**Câu 58.** 12-bit VLAN ID max:
A. 256 | B. 1024 | C. 4096 | D. 65536

**Câu 59.** 802.1Q trunk→access:
A. Giữ tag | B. Gỡ tag | C. Drop | D. Encapsulate thêm

**Câu 60.** VLAN khác nhau giao tiếp:
A. Trunk đủ | B. Router/L3 switch | C. Thêm tag | D. Crossover


### MỤC VII — TỔNG HỢP (Câu 61-75)

**Câu 61.** Thứ tự web request:
A. DHCP→DNS→ARP→TCP→HTTP | B. DHCP→ARP→DNS→TCP→HTTP | C. ARP→DHCP→DNS→HTTP→TCP | D. DNS→DHCP→ARP→TCP→HTTP

**Câu 62.** DHCP request:
A. Unicast | B. Broadcast | C. Multicast | D. Anycast

**Câu 63.** R=100Mbps, 500m, v=2×10^8 m/s. Min frame:
A. 250 bit | B. 500 bit | C. 1000 bit | D. 5000 bit

**Câu 64.** Pure ALOHA vulnerable period:
A. T | B. 2T | C. T/2 | D. 3T

**Câu 65.** ARP cho IP không tồn tại:
A. Switch trả lời | B. Router trả lời | C. Timeout | D. Chuyển ra subnet

**Câu 66.** CRC dư ≠ 0:
A. Không lỗi | B. Có lỗi | C. Lỗi không phát hiện | D. Truyền lại

**Câu 67.** Backoff sau 10 xung đột:
A. {0,...,1023} | B. {0,...,511} | C. {0,...,2047} | D. {0,...,255}

**Câu 68.** SAI về MPLS:
A. Label nhanh | B. Route src+dst | C. Thay thế IP | D. Fast reroute

**Câu 69.** Load balancer:
A. Network routing | B. App-layer routing | C. Link switching | D. CRC check

**Câu 70.** A-S1-S2-B, S2 có C. Table trống. A→B tại S1:
A. Học {A,port1}; flood | B. Forward port2 | C. Drop | D. ARP

**Câu 71.** Payload 30B:
A. Drop | B. Padding 16B | C. Gửi thường | D. Fragment

**Câu 72.** Spanning tree:
A. Tốc độ | B. Ngăn loop | C. Thay self-learn | D. Chỉ VLAN

**Câu 73.** A(10.0.1.5/24, gw 10.0.1.1) → B(10.0.2.8):
A. ARP 10.0.2.8 | B. ARP 10.0.1.1 | C. Trực tiếp | D. DNS MAC

**Câu 74.** 24 port: 1-8=VLAN10, 9-16=VLAN20. Port 3 broadcast nhận ở:
A. 24 port | B. 1-8 | C. 1-8 trừ 3 | D. 1-24 trừ 3

**Câu 75.** D=10110, G=1001 (r=3). R và truyền:
A. 100, 10110100 | B. 011, 10110011 | C. 110, 10110110 | D. 101, 10110101

---

## PHẦN D — ĐÁP ÁN

| Câu | Đáp án | | Câu | Đáp án | | Câu | Đáp án |
|-----|--------|---|-----|--------|---|-----|--------|
| 1 | A | | 26 | B | | 51 | B |
| 2 | B | | 27 | C | | 52 | B |
| 3 | D | | 28 | B | | 53 | B |
| 4 | C | | 29 | B | | 54 | B |
| 5 | A | | 30 | B | | 55 | B |
| 6 | B | | 31 | C | | 56 | B |
| 7 | B | | 32 | B | | 57 | C |
| 8 | B | | 33 | B | | 58 | C |
| 9 | B | | 34 | B | | 59 | B |
| 10 | D | | 35 | B | | 60 | B |
| 11 | B | | 36 | B | | 61 | B |
| 12 | B | | 37 | B | | 62 | B |
| 13 | B | | 38 | B | | 63 | B |
| 14 | A | | 39 | B | | 64 | B |
| 15 | B | | 40 | B | | 65 | C |
| 16 | B | | 41 | B | | 66 | B |
| 17 | C | | 42 | B | | 67 | A |
| 18 | A | | 43 | B | | 68 | C |
| 19 | B | | 44 | C | | 69 | B |
| 20 | B | | 45 | B | | 70 | A |
| 21 | B | | 46 | B | | 71 | B |
| 22 | B | | 47 | A | | 72 | B |
| 23 | A | | 48 | C | | 73 | B |
| 24 | B | | 49 | B | | 74 | C |
| 25 | A | | 50 | B | | 75 | C |


## GIẢI THÍCH CHI TIẾT

### Mục I — Error Detection

**Câu 1 (A).** D·2^3 = 101110000. Chia XOR cho 1011 → R = 100. Truyền: 101110100.
**Câu 2 (B).** "All burst errors less than r+1 bits" = ≤ r bit.
**Câu 3 (D).** D·2^3 = 1001000. Chia 1101 → R = 001. Truyền: 1001001.
**Câu 4 (C).** 2D parity: 1 hàng + 1 cột lỗi → xác định vị trí → sửa 1 bit. Single-bit chỉ phát hiện.
**Câu 5 (A).** 1011001 có 4 bit 1 (chẵn). Even parity → bit = 0.
**Câu 6 (B).** Internet checksum = UDP/TCP (transport). Link layer dùng CRC.
**Câu 7 (B).** CRC phát hiện tất cả burst ≤ r bit. Checksum yếu hơn nhiều.
**Câu 8 (B).** G 5 bit → bậc r = 4 → R có 4 bit. *Bẫy:* r ≠ số bit G.
**Câu 9 (B).** Chia toàn bộ T cho G. Dư = 0 → OK.
**Câu 10 (D).** Single-bit parity KHÔNG sửa được — chỉ phát hiện.

### Mục II — Multiple Access

**Câu 11 (B).** 1 nút truyền (p) × (N-1) nút im (1-p)^(N-1). C = bất kỳ nút.
**Câu 12 (B).** 1/e ≈ 37%. A = Pure ALOHA.
**Câu 13 (B).** Vulnerable period: Pure = 2T (gấp đôi Slotted = T).
**Câu 14 (A).** Np(1-p)^(N-1). B chưa loại trừ xung đột.
**Câu 15 (B).** CSMA = Carrier Sense.
**Câu 16 (B).** Propagation delay → không biết kênh bận.
**Câu 17 (C).** m=3: {0,...,2^3-1} = {0,...,7}.
**Câu 18 (A).** Slot time = 512 bit-time.
**Câu 19 (B).** 2 × 25.6μs × 10Mbps = 512 bit = 64 byte.
**Câu 20 (B).** Frame đủ dài để sender phát hiện xung đột trước khi hết frame.
**Câu 21 (B).** t_prop/t_trans → 0 khi t_prop nhỏ VÀ t_trans lớn.
**Câu 22 (B).** Master mời nút. Nhược: single point of failure.
**Câu 23 (A).** TDMA slot cố định → idle slot lãng phí.
**Câu 24 (B).** CD = wired (detect); CA = wireless (avoid).
**Câu 25 (A).** 10×0.1×0.9^9 ≈ 0.387.

### Mục III — MAC & ARP

**Câu 26 (B).** MAC = 48 bit, flat, burned NIC.
**Câu 27 (C).** ARP request = broadcast FF-FF-FF-FF-FF-FF.
**Câu 28 (B).** ARP reply = unicast. *Bẫy:* nhầm cả hai broadcast.
**Câu 29 (B).** Cross-subnet → MAC dst = router interface (subnet A).
**Câu 30 (B).** R tạo frame mới: MAC src = R(subnet B), MAC dst = B. **IP giữ nguyên** (src=A, dst=B).
**Câu 31 (C).** SAI. MAC của thiết bị KHÔNG đổi. Thay đổi là src/dst MAC TRONG FRAME mỗi hop.
**Câu 32 (B).** TTL ARP = thời gian xóa entry (≈20 min). Không phải TTL IP.
**Câu 33 (B).** Request broadcast → Reply unicast.
**Câu 34 (B).** Cross-subnet → MAC default gateway. ARP cho B (subnet khác) sẽ fail.
**Câu 35 (B).** ARP chỉ trong 1 broadcast domain.

### Mục IV — Ethernet

**Câu 36 (B).** 7B preamble + 1B SFD = 8B. *Bẫy:* nhầm preamble = 8B.
**Câu 37 (B).** SFD = 10101011. Preamble = 10101010.
**Câu 38 (B).** Min frame 64B - 14B header - 4B CRC = 46B payload.
**Câu 39 (B).** NIC discard frame không thuộc về mình.
**Câu 40 (B).** Không handshake, không ACK. TCP phục hồi.
**Câu 41 (B).** Type = demux (0x0800=IPv4, 0x0806=ARP).
**Câu 42 (B).** Bus = cùng collision domain.

### Mục V — Switches

**Câu 43 (B).** Layer 2.
**Câu 44 (C).** Unknown dst → flood trừ incoming port.
**Câu 45 (B).** Switch học SOURCE: {AA, if1}. Không học destination.
**Câu 46 (B).** Dst ở cùng port → drop (cùng segment).
**Câu 47 (A).** A→C: học {A,1}, C unknown → flood 2,3,4. C→A: học {C,3}, A ở 1 → forward 1.
**Câu 48 (C).** SAI. Switch KHÔNG tách broadcast domain. Router mới tách.
**Câu 49 (B).** Host không biết switch tồn tại.
**Câu 50 (B).** Self-learning hoạt động xuyên multi-switch.
**Câu 51 (B).** Mỗi link = collision domain riêng.
**Câu 52 (B).** Cùng output port (A') → buffer, không đồng thời.

### Mục VI — VLANs

**Câu 53 (B).** Thu hẹp broadcast domain.
**Câu 54 (B).** Cùng VLAN = broadcast domain riêng (có thể khác switch).
**Câu 55 (B).** Trunk mang nhiều VLAN.
**Câu 56 (B).** 4B: TPID(2B) + TCI(2B: 12-bit VLAN ID + 3-bit pri).
**Câu 57 (C).** TPID = 0x8100.
**Câu 58 (C).** 2^12 = 4096.
**Câu 59 (B).** Tag gỡ khi ra access port.
**Câu 60 (B).** Inter-VLAN → router/L3 switch.

### Mục VII — Tổng hợp

**Câu 61 (B).** DHCP→ARP→DNS→TCP→HTTP. ARP trước DNS vì DNS qua router cần MAC router.
**Câu 62 (B).** DHCP broadcast (client chưa có IP).
**Câu 63 (B).** d_prop = 500/(2×10^8) = 2.5μs. Min = 2×2.5μs×100Mbps = 500 bit.
**Câu 64 (B).** Pure ALOHA: [t₀-T, t₀+T] = 2T.
**Câu 65 (C).** Không host có IP đó → timeout.
**Câu 66 (B).** Dư ≠ 0 → lỗi phát hiện.
**Câu 67 (A).** m=10: {0,...,2^10-1} = {0,...,1023}. Ethernet giới hạn m max = 10.
**Câu 68 (C).** SAI. MPLS thêm label, IP header VẪN GIỮ.
**Câu 69 (B).** Load balancer = app-layer routing.
**Câu 70 (A).** S1 học {A,port1}, B unknown → flood.
**Câu 71 (B).** 46B min - 30B data = 16B padding.
**Câu 72 (B).** STP ngăn loop (broadcast storm).
**Câu 73 (B).** 10.0.2.8 khác subnet → ARP cho gateway 10.0.1.1.
**Câu 74 (C).** Broadcast trong VLAN 10 (port 1-8), trừ port gửi (3).
**Câu 75 (C).** D·2^3 = 10110000. Chia 1001 → R = 110. Truyền: 10110110.

---

## CÔNG THỨC NHANH

| Công thức | Ý nghĩa |
|---|---|
| CRC: D·2^r mod G = R | r = bậc G |
| Slotted ALOHA max: 1/e ≈ 0.37 | Np(1-p)^(N-1) |
| Pure ALOHA max: 1/(2e) ≈ 0.18 | Vulnerable = 2T |
| Min frame = 2·d_prop·R | Phát hiện xung đột |
| Efficiency = 1/(1+5t_prop/t_trans) | CSMA/CD |
| Backoff: K ∈ {0,...,2^m-1} | K×512 bit-time |
| 802.1Q: 4B, 12-bit VLAN ID | 4096 VLAN |

## BẪY THƯỜNG GẶP

| Bẫy | Sai | Đúng |
|---|---|---|
| ARP | Cả hai broadcast | Request=broadcast, Reply=unicast |
| MAC scope | MAC toàn cục | MAC local, IP global |
| Switch | Tách broadcast domain | Tách collision domain only |
| CRC degree | r = số bit G | r = |G| - 1 |
| Preamble | 8 bytes | 7B preamble + 1B SFD |
| Cross-subnet | MAC dst = B | MAC dst = Router |
| IP hop | IP thay đổi | IP giữ nguyên end-to-end |
| Min frame | Payload đủ lớn | Detect collision trước khi hết frame |

---
*Tham chiếu: Kurose & Ross, 8th Ed., Chapter 6*
