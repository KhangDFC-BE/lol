# ĐỀ ÔN TẬP TRẮC NGHIỆM NÂNG CAO — CHƯƠNG 4: NETWORK LAYER — DATA PLANE

**Môn học:** Mạng Máy Tính (Computer Networking)
**Tài liệu:** Kurose & Ross, *Computer Networking: A Top-Down Approach*, 8th Ed — Chapter 4
**Mục tiêu:** Kiểm tra năng lực phân tích, tính toán và phân biệt các khái niệm then chốt — mặt phẳng dữ liệu.

---

## PHẦN A — TÓM TẮT KIẾN THỨC CỐT LÕI VÀ SƠ ĐỒ TƯ DUY

### A.1. Tóm tắt kiến thức

#### 1. Tổng quan tầng mạng
- **Forwarding (chuyển tiếp):** cục bộ tại mỗi router, cổng vào → cổng ra. **Data plane**, phần cứng, nanosecond.
- **Routing (định tuyến):** toàn cục, xác định đường đi end-to-end. **Control plane**, phần mềm, millisecond.
- **Data plane:** xử lý cục bộ. **Control plane:** logic toàn mạng (truyền thống hoặc SDN).
- **Best-effort:** không đảm bảo băng thông, thứ tự, thời gian, hay giao hàng thành công.

#### 2. Kiến trúc Router
- Input ports → Switching fabric → Output ports → Routing processor.
- **Input port:** LPM via TCAM (1 clock cycle). **HOL blocking:** datagram đầu bị chặn → tất cả phía sau bị chặn.
- **Switching:** Memory (2 bus crossings) / Bus (1 bus, bandwidth-limited) / Crossbar-Clos (song song, NR).
- **Output port:** Buffer B = RTT×C hoặc RTT×C/√N. Tail drop, ECN, RED.
- **Scheduling:** FIFO, Priority, Round Robin, WFQ (share_i = wi/Σwj × R).

#### 3. Giao thức IP
- **IPv4 header:** 20+ byte. TTL, Protocol, Checksum, Src/Dst IP 32-bit. Overhead: 20B IP + 20B TCP = 40B.
- **Fragmentation:** MTU → split tại router, reassemble tại đích. offset = byte_offset/8, fragflag.
  - VD: 4000B, MTU=1500 → F1(1500,0,1) F2(1500,185,1) F3(1040,370,0).
- **IP Addressing:** 32-bit, CIDR a.b.c.d/x, hosts = 2^(32-x) - 2, LPM.
- **DHCP:** Discover→Offer→Request→ACK (broadcast, UDP 67/68). Cung cấp: IP, mask, gateway, DNS.
- **NAT:** (privIP:port) ↔ (pubIP:newPort). Private: 10/8, 172.16/12, 192.168/16.
- **IPv6:** 128-bit, 40B fixed, no checksum/frag/options, tunneling (IPv6 in IPv4).

#### 4. SDN & Generalized Forwarding
- Match+Action, Flow table (match+action+priority+counters), OpenFlow 12 fields.
- Unifies: Router, Switch, Firewall, NAT.

#### 5. Middleboxes & Network Neutrality
- RFC 3234: NAT, firewall, IDS, load balancer → NFV.
- FCC 2015: No blocking, no throttling, no paid prioritization.

### A.2. Sơ đồ tư duy

```
Chương 4: Network Layer — Data Plane
├── 1. TỔNG QUAN: Forwarding(data plane) vs Routing(control plane), Best-effort
├── 2. ROUTER: Input(LPM,TCAM,HOL) / Switching(Mem,Bus,Crossbar) / Output(Buffer,Sched)
├── 3. IP: IPv4(header,frag,CIDR,DHCP,NAT) / IPv6(128-bit,tunnel)
├── 4. SDN: Match+Action, OpenFlow, Flow table
├── 5. MIDDLEBOXES: NAT,FW,IDS,LB → NFV
└── 6. NET NEUTRALITY: No block/throttle/paid priority
```

---

## PHẦN B — BẢNG CÔNG THỨC

| Dạng bài | Công thức | Bẫy thường gặp |
|-----------|-----------|-----------------|
| Subnetting | Hosts = 2^(32-x) - 2; Network = IP AND mask | Quên trừ 2 |
| LPM | Chọn prefix dài nhất khớp | Không so hết entry |
| Fragmentation | data=MTU-20; offset=cum_data/8; flag=0 cuối | Quên chia 8; quên +20 |
| DHCP | Discover→Offer→Request→ACK; UDP 67/68 | Nhầm port |
| NAT | Out: (srcIP:port)→(NATIP:newPort) | Nhầm chiều |
| WFQ | share_i = wi/Σwj × R | Quên chia tổng |
| Buffer | B=RTT×C hoặc RTT×C/√N | Nhầm đơn vị |
| IPv6 vs IPv4 | No checksum, no frag, 40B fixed | Nghĩ có checksum |
---

## PHẦN C — CÂU HỎI TRẮC NGHIỆM (70 CÂU)

### MỤC 1: TỔNG QUAN TẦNG MẠNG

**Câu 1.** Phát biểu nào phân biệt chính xác forwarding và routing?

A. Forwarding xác định đường đi; routing chuyển gói qua cổng.
B. Forwarding là hành động cục bộ tại mỗi router (cổng vào→cổng ra); routing là tính toán đường đi end-to-end.
C. Cả hai thuộc control plane, forwarding nhanh hơn.
D. Routing ở data plane (ns); forwarding ở control plane (ms).

**Câu 2.** Best-effort nghĩa là:

A. Đảm bảo giao hàng nhưng không thứ tự.
B. Đảm bảo băng thông tối thiểu.
C. Không đảm bảo giao hàng, thời gian, thứ tự hay băng thông.
D. Đảm bảo giao hàng với trễ < 40ms.

**Câu 3.** Trong SDN, forwarding table được:

A. Tính cục bộ tại mỗi router.
B. Tính và cài đặt bởi remote controller.
C. Cố định, không thay đổi.
D. Tính bởi host nguồn.

**Câu 4.** Data plane hoạt động ở:

A. Millisecond, phần mềm.
B. Nanosecond, phần cứng.
C. Microsecond, firmware.
D. Second, routing processor.

### MỤC 2: KIẾN TRÚC ROUTER

**Câu 5.** HOL blocking xảy ra tại:

A. Output port.
B. Input port — datagram đầu hàng đợi bị chặn, ngăn các datagram sau tiến lên.
C. Switching fabric.
D. Routing processor.

**Câu 6.** Router 4 cổng vào, R=10 Gbps. Tốc độ switching lý tưởng:

A. 10 Gbps — B. 20 Gbps — C. 40 Gbps — D. 80 Gbps

**Câu 7.** Ưu điểm crossbar so với bus:

A. Đơn giản, rẻ hơn.
B. Nhiều gói song song, không bị giới hạn băng thông bus đơn.
C. Không cần buffer output.
D. Bị giới hạn bởi bộ nhớ.

**Câu 8.** RFC 3439: buffer size nếu RTT=250ms, C=10Gbps:

A. 250 Mbit — B. 2.5 Gbit — C. 25 Gbit — D. 2500 byte

**Câu 9.** Buffer cập nhật: N=10000, C=10Gbps, RTT=250ms:

A. 2.5 Gbit — B. 250 Mbit — C. 25 Mbit — D. 2.5 Mbit

**Câu 10.** WFQ: w1=4, w2=2, w3=2, R=16Mbps. Băng thông lớp 1:

A. 4 Mbps — B. 6 Mbps — C. 8 Mbps — D. 16 Mbps

**Câu 11.** Cùng WFQ Câu 10, lớp 3 rỗng. Lớp 1 nhận:

A. 8 Mbps — B. ~10.67 Mbps — C. 12 Mbps — D. 16 Mbps

**Câu 12.** TCAM dùng để:

A. Lưu buffer.
B. LPM trong 1 clock cycle, bất kể kích thước bảng.
C. Mã hóa gói.
D. Tính checksum.

**Câu 13.** Switching nào gói qua bus hai lần?

A. Bus — B. Interconnection — C. Memory — D. Crossbar

**Câu 14.** ECN và RED thuộc:

A. Drop policy — B. Marking policy (báo hiệu tắc nghẽn) — C. Scheduling — D. Fragmentation

### MỤC 3: LONGEST PREFIX MATCH

**Câu 15.** Bảng: 11001000 00010111 00010***/****→0, ...00011000/****→1, ...00011***/****→2, otherwise→3. Đích ...00011000 10101010 → ?

A. 0 — B. 1 — C. 2 — D. 3

**Câu 16.** Cùng bảng, đích ...00010110 10100001 → ?

A. 0 — B. 1 — C. 2 — D. 3

**Câu 17.** Bảng CIDR: 192.168.0.0/22→A, 192.168.1.0/24→B, 192.168.0.0/16→C, 0.0.0.0/0→D. Đích 192.168.1.130 → ?

A. A — B. B — C. C — D. D

**Câu 18.** Cùng bảng, đích 192.168.5.10 → ?

A. A — B. B — C. C — D. D

**Câu 19.** Bảng: 10.0.0.0/8→0, 10.1.0.0/16→1, 10.1.1.0/24→2, 10.1.1.128/25→3. Đích 10.1.1.200 → ?

A. 0 — B. 1 — C. 2 — D. 3
### MỤC 4: SUBNETTING

**Câu 20.** 172.16.35.0/26 — số host? A.30 B.62 C.64 D.126

**Câu 21.** 192.168.10.75/28 — network address? A..0 B..64 C..72 D..80

**Câu 22.** 192.168.10.75/28 — broadcast? A..79 B..80 C..95 D..255

**Câu 23.** 192.168.10.64/28 — dải host? A..64→.79 B..65→.78 C..65→.79 D..64→.78

**Câu 24.** Cần >=500 host. Prefix đủ: A./22 B./23 C./24 D./25

**Câu 25.** 200.23.16.0/20 chia 8 khối. Prefix: A./21 B./22 C./23 D./24

**Câu 26.** Khối /23 thứ 3 (Org 2): A.200.23.18.0 B.200.23.20.0 C.200.23.22.0 D.200.23.24.0

**Câu 27.** 10.0.1.0/24 và 10.0.2.0/24 aggregate? A.10.0.0.0/22 B.10.0.1.0/23 C.Không (không liền kề) D.10.0.0.0/23

### MỤC 5: FRAGMENTATION

**Câu 28.** Datagram 4000B (20B header), MTU=1500. Số fragment? A.2 B.3 C.4 D.5

**Câu 29.** Fragment 2 (length,offset,flag)? A.(1500,185,1) B.(1500,1480,1) C.(1480,185,1) D.(1500,185,0)

**Câu 30.** Fragment cuối? A.(1040,370,0) B.(1040,2960,0) C.(1020,370,0) D.(1040,370,1)

**Câu 31.** Datagram 3000B, MTU=1000. Số fragment, offset F2? A.3,980 B.3,122 C.4,122 D.3,123

**Câu 32.** Phân mảnh/ghép ở đâu? A.Router→router B.Nguồn→đích C.Bất kỳ router→chỉ đích D.Cả hai tại nguồn

**Câu 33.** Fragment offset tính bằng: A.Byte trực tiếp B.Byte offset chia 8 C.Số thứ tự D.Data size chia 8

**Câu 34.** 5000B, MTU=1500. Offset fragment 3? A.185 B.370 C.555 D.2960

**Câu 35.** Cùng datagram, length fragment cuối? A.1040 B.1060 C.560 D.1500

### MỤC 6: DHCP

**Câu 36.** DHCP Discover: A.Src=IP cũ,TCP B.Src=0.0.0.0,port 68→67,UDP C.port 67→68,UDP D.Src=255.255.255.255

**Câu 37.** Offer gửi dạng: A.Unicast IP B.Broadcast 255.255.255.255 C.Multicast D.Unicast MAC

**Câu 38.** DHCP cung cấp ngoài IP: A.Chỉ IP B.Gateway,DNS,mask C.Tất cả router D.Bảng định tuyến

**Câu 39.** Bỏ qua nếu nhớ IP (RFC 2131): A.Request,ACK B.Discover,Offer C.Offer,ACK D.Discover,Request

**Câu 40.** Encapsulation: A.DHCP→TCP→IP→Eth B.DHCP→UDP→IP→Eth C.DHCP→IP→UDP→Eth D.DHCP→Eth→IP→UDP

### MỤC 7: NAT

**Câu 41.** 10.0.0.1:3345→128.119.40.186:80. NAT 138.76.29.7:5001. Gói ra Internet:

A. Src=10.0.0.1:3345
B. Src=138.76.29.7:5001, Dest=128.119.40.186:80
C. Src=138.76.29.7:3345
D. Src=128.119.40.186:80

**Câu 42.** Server reply dest=138.76.29.7:5001. NAT: A.Trực tiếp B.Thay dest→10.0.0.1:3345 C.Drop D.Thay src

**Câu 43.** KHÔNG phải ưu điểm NAT? A.Tiết kiệm IPv4 B.Bảo mật C.Tuân thủ end-to-end D.Đổi ISP dễ

**Câu 44.** IP nào KHÔNG private? A.10.0.0.0/8 B.172.16.0.0/12 C.192.168.0.0/16 D.172.32.0.0/12

**Câu 45.** NAT: 5001→10.0.0.1:3345, 5002→10.0.0.2:4500, 5003→10.0.0.1:8080. Dest=5003→?

A.10.0.0.1:3345 B.10.0.0.2:4500 C.10.0.0.1:8080 D.Drop

### MỤC 8: IPv6

**Câu 46.** KHÔNG có IPv6 mà CÓ IPv4? A.Src addr B.Header checksum C.Hop limit D.Next header

**Câu 47.** IPv6 header size: A.20B B.32B C.40B D.60B

**Câu 48.** Tunneling: A.Nâng cấp FW B.IPv6 trong IPv4 C.Đổi header mỗi router D.Flag day

**Câu 49.** Tunnel B→E, IPv4 bao ngoài: A.Host nguồn/đích B.Router B/E (IPv4) C.Router A/F D.0.0.0.0/broadcast

**Câu 50.** IPv6 bỏ checksum: A.Link layer đủ B.Tăng tốc router (IPv4 tính lại mỗi hop) C.Quá lớn D.App checksum

### MỤC 9: SDN

**Câu 51.** KHÔNG mô phỏng bằng match+action? A.Router B.Switch L2 C.Firewall D.Hub

**Câu 52.** OpenFlow entry: A.Chỉ match+action B.Match,action,priority,counters C.+TTL D.+routing algo

**Câu 53.** [TCP Dst=22]→drop: A.Router SSH B.NAT SSH C.Firewall chặn SSH D.LB SSH

**Câu 54.** Nhiều entry khớp: A.FIFO B.Priority cao nhất C.Ít wildcard D.LIFO

### MỤC 10: MIDDLEBOXES

**Câu 55.** RFC 3234: A.Tầng vật lý B.Ngoài chức năng chuẩn IP router C.Chỉ FW D.Chỉ NAT router

**Câu 56.** IP hourglass: A.IP=thin waist=duy nhất tầng mạng B.Phức tạp nhất C.Nhiều giao thức nhất D.Sắp bị thay

**Câu 57.** FCC 2015: A.No cache/route/fwd B.No block/throttle/paid priority C.No encrypt/auth D.No multi/broad/anycast
### MỤC 11: TỔNG HỢP NÂNG CAO

**Câu 58.** Datagram 2400B (20B header), MTU=800. Số fragment, offset cuối, size cuối:

A. 3; offset=195; size=840B
B. 4; offset=292; size=820B
C. 3; offset=195; size=860B
D. 4; offset=292; size=440B

**Câu 59.** FW table: 0/0→R1, 128/1→R2, 192/4→R3, 192.168/16→R4, 192.168.1/24→R5. Đích 192.168.1.55→?

A.R1 B.R3 C.R4 D.R5

**Câu 60.** /27 chia 4 subnet. Host/subnet? A.2 B.6 C.8 D.14

**Câu 61.** Host A(10.0.0.5:1234) và C(10.0.0.8:1234) cùng gửi qua NAT. Vì sao OK?

A. Cùng port → cùng entry.
B. NAT gán port khác vì phân biệt IP+port.
C. Không cho phép.
D. Thay dest port.

**Câu 62.** WFQ: w1=1,w2=2,w3=3,w4=4, R=100Mbps. Chỉ lớp 2,4. Lớp 2 nhận:

A.20 B.33.33 C.40 D.50 Mbps

**Câu 63.** Priority Scheduling — SAI? A.Lớp cao trước B.FCFS cùng lớp C.Công bằng tuyệt đối D.Header phân loại

**Câu 64.** 10.10.128.0/17 — KHÔNG thuộc? A..128.1 B..200.50 C..255.254 D..127.255

**Câu 65.** TTL: A.Thời gian(s) B.Hop counter, giảm 1/router, =0→drop C.Thời gian queue D.Retransmit timer

**Câu 66.** 6000B(20B hdr), MTU=1500. Header overhead thêm: A.40B B.60B C.80B D.100B

**Câu 67.** Đích 172.16.57.14. Bảng: /12→eth0, /20→eth1, /21→eth2, /24→eth3. → ?

A.eth0 B.eth1 C.eth2 D.eth3

**Câu 68.** SDN table-miss: A.Drop B.Gửi controller C.Flood D.Gửi lại nguồn

**Câu 69.** Dest-based vs generalized: A.Dest-based match nhiều hơn B.Generalized chỉ dest IP C.Generalized match L2+L3+L4, nhiều action D.Giống nhau

**Câu 70.** 3500B(20B hdr), MTU=1200. Length fragment 1? A.1200 B.1196 C.1180 D.1500

---

## PHẦN D — ĐÁP ÁN VÀ GIẢI THÍCH

### Câu 1 — **B**
Forwarding = cục bộ, data plane, hardware, ns. Routing = toàn cục, control plane, software, ms. **Bẫy:** Nhầm forwarding↔routing.

### Câu 2 — **C**
Best-effort: không đảm bảo bất kỳ QoS nào.

### Câu 3 — **B**
SDN: remote controller tính và cài forwarding table.

### Câu 4 — **B**
Data plane: nanosecond, phần cứng (TCAM, ASIC).

### Câu 5 — **B**
HOL blocking tại **input port**: datagram đầu bị chặn → tất cả sau bị chặn.

### Câu 6 — **C**
N×R = 4×10 = **40 Gbps**.

### Câu 7 — **B**
Crossbar: nhiều gói song song. Bus: 1 gói/thời điểm.

### Câu 8 — **B**
B = RTT×C = 0.25×10G = **2.5 Gbit**.

### Câu 9 — **C**
B = RTT×C/√N = 2.5G/100 = **25 Mbit**.

### Câu 10 — **C**
4/(4+2+2)×16 = **8 Mbps**.

### Câu 11 — **B**
Lớp 3 rỗng → tổng=6. 4/6×16 ≈ **10.67 Mbps**.

### Câu 12 — **B**
TCAM: LPM 1 clock cycle, bất kể kích thước bảng.

### Câu 13 — **C**
Memory: input→bus→memory (1) → memory→bus→output (2).

### Câu 14 — **B**
ECN/RED = marking — báo hiệu tắc nghẽn.

### Câu 15 — **B**
Entry 1(/24) và 2(/21) khớp. Longest=/24 → **If 1**.

### Câu 16 — **A**
Chỉ Entry 0(/21) khớp. Entry 1,2 yêu cầu bit 21='1' nhưng đích='0'.

### Câu 17 — **B**
Khớp /22,/24,/16,/0. Longest=/24 → **B**.

### Câu 18 — **C**
192.168.5.10: /22 chỉ cover .0–.3. /16 khớp → **C**.

### Câu 19 — **D**
10.1.1.200 khớp /8,/16,/24,/25(128–255). Longest=/25 → **If 3**.

### Câu 20 — **B**
/26 → 6 host bits → 2^6-2 = **62**. **Bẫy:** 64 (quên trừ 2).

### Câu 21 — **B**
/28 mask=240. 75 AND 240 = 64 → **192.168.10.64**.

### Câu 22 — **A**
Block=16. Broadcast = 64+15 = **79**.

### Câu 23 — **B**
Host: **.65→.78** (14 host). Network=.64, Broadcast=.79.

### Câu 24 — **B**
/23: 2^9-2 = 510 ≥ 500. /24: 254 < 500.

### Câu 25 — **C**
/20 chia 8=2^3 → prefix = 20+3 = **/23**.

### Câu 26 — **B**
Org0:.16, Org1:.18, Org2:**200.23.20.0/23**.

### Câu 27 — **C**
10.0.1 và 10.0.2: bit 23 khác → không cùng /23.

### Câu 28 — **B**
Data=3980, max/frag=1480. ceil(3980/1480)=**3**.

### Câu 29 — **A**
F2: offset=1480/8=**185**, len=1500, flag=1. **Bẫy:** B (quên chia 8).

### Câu 30 — **A**
F3: data=1020, len=1040, offset=2960/8=**370**, flag=0.

### Câu 31 — **C**
Max data=980→976(bội 8). 2980/976→**4 frag**. Offset F2=976/8=**122**.

### Câu 32 — **C**
Phân mảnh: bất kỳ router. Ghép: **chỉ host đích**.

### Câu 33 — **B**
Offset = byte position / **8**.

### Câu 34 — **B**
Data=4980. F3: 2960/8=**370**.

### Câu 35 — **C**
4 frag. F4: 4980-4440=540 data. Len=540+20=**560**.

### Câu 36 — **B**
Src=0.0.0.0, Dest=broadcast, UDP, client=**68**, server=**67**.

### Câu 37 — **B**
Cả 4 bước DHCP đều **broadcast**.

### Câu 38 — **B**
DHCP: IP + mask + gateway + DNS.

### Câu 39 — **B**
RFC 2131: **Discover và Offer** bỏ qua nếu nhớ IP cũ.

### Câu 40 — **B**
DHCP→UDP→IP→Ethernet.

### Câu 41 — **B**
NAT thay src: 10.0.0.1:3345 → **138.76.29.7:5001**.

### Câu 42 — **B**
NAT tra bảng: dest 5001 → **10.0.0.1:3345**.

### Câu 43 — **C**
NAT **vi phạm** end-to-end. Đây là nhược điểm.

### Câu 44 — **D**
172.16/12 = 172.16–172.31. **172.32 ngoài** → không private.

### Câu 45 — **C**
5003 → **10.0.0.1:8080**. Cùng host, port khác → entry khác.

### Câu 46 — **B**
IPv6 bỏ **header checksum**. Vẫn có src addr, hop limit, next header.

### Câu 47 — **C**
IPv6 header cố định **40 byte**.

### Câu 48 — **B**
Tunneling: IPv6 **đóng gói trong** IPv4.

### Câu 49 — **B**
IPv4 bao ngoài: src=**router B(IPv4)**, dest=**router E(IPv4)**.

### Câu 50 — **B**
IPv4 tính lại checksum mỗi hop (TTL thay đổi). IPv6 bỏ → **tăng tốc**.

### Câu 51 — **D**
Hub = tầng vật lý, chỉ lặp tín hiệu — không match/action.

### Câu 52 — **B**
Entry: match + action + priority + counters.

### Câu 53 — **C**
TCP port 22 → drop = **firewall chặn SSH**.

### Câu 54 — **B**
OpenFlow: **priority** cao nhất thắng.

### Câu 55 — **B**
RFC 3234: middlebox = ngoài chức năng chuẩn IP router.

### Câu 56 — **A**
IP = thin waist = duy nhất tầng mạng.

### Câu 57 — **B**
FCC 2015: No blocking, No throttling, No paid prioritization.

### Câu 58 — **A** (lưu ý)
Đơn giản: max data=780/frag → 3 frag. Offset cuối=1560/8=195. Size cuối=(2380-1560)+20=840.
**Lưu ý:** Chính xác (bội 8→776) → 4 frag. Thi dùng cách đơn giản nếu đề không nhắc bội 8.

### Câu 59 — **D**
192.168.1.55 khớp tất cả. Longest=/24 → **R5**.

### Câu 60 — **B**
/27 chia 4 → +2bit → /29 → 2^3-2=**6**.

### Câu 61 — **B**
NAT phân biệt (IP,port). IP khác → entry khác, port công khai khác.

### Câu 62 — **B**
Lớp 2(w=2)+4(w=4)=6. 2/6×100=**33.33 Mbps**.

### Câu 63 — **C**
Priority **KHÔNG** công bằng — starve lớp thấp.

### Câu 64 — **D**
10.10.128.0/17 = .128–.255. 10.10.**127**.255 < 128 → **không thuộc**.

### Câu 65 — **B**
TTL = hop counter. Giảm 1/router. =0 → drop + ICMP.

### Câu 66 — **C**
Data=5980, 5 frag. Overhead thêm: (5-1)×20=**80B**.

### Câu 67 — **D**
Tất cả khớp. Longest=/24 → **eth3**.

### Câu 68 — **B**
Table-miss → **gửi controller**.

### Câu 69 — **C**
Generalized: L2+L3+L4, nhiều action. Dest-based: chỉ dest IP+forward.

### Câu 70 — **B**
Max data=1180→1176(bội 8). Len=1176+20=**1196**. **Bẫy:** 1200(=MTU).

---

## BẢNG ĐÁP ÁN NHANH

| # | Đ | # | Đ | # | Đ | # | Đ | # | Đ |
|---|---|---|---|---|---|---|---|---|---|
| 1|B|15|B|29|A|43|C|57|B|
| 2|C|16|A|30|A|44|D|58|A|
| 3|B|17|B|31|C|45|C|59|D|
| 4|B|18|C|32|C|46|B|60|B|
| 5|B|19|D|33|B|47|C|61|B|
| 6|C|20|B|34|B|48|B|62|B|
| 7|B|21|B|35|C|49|B|63|C|
| 8|B|22|A|36|B|50|B|64|D|
| 9|C|23|B|37|B|51|D|65|B|
|10|C|24|B|38|B|52|B|66|C|
|11|B|25|C|39|B|53|C|67|D|
|12|B|26|B|40|B|54|B|68|B|
|13|C|27|C|41|B|55|B|69|C|
|14|B|28|B|42|B|56|A|70|B|

---

## 5 ĐIỀU NHỚ KHI THI

1. **Fragmentation:** offset chia 8; data (trừ cuối) bội 8; total length = data + 20.
2. **Subnetting:** trừ 2 (network + broadcast); AND mask để kiểm tra.
3. **LPM:** so TẤT CẢ entry, chọn prefix DÀI NHẤT.
4. **WFQ:** chia theo lớp ĐANG HOẠT ĐỘNG, không phải tất cả.
5. **Forwarding vs Routing:** Forwarding = data plane = local; Routing = control plane = global.