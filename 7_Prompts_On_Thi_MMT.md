# 7 PROMPTS ÔN THI CUỐI KỲ — MẠNG MÁY TÍNH (CO3093)

> **Hướng dẫn sử dụng:** Copy từng prompt bên dưới vào một cuộc hội thoại mới với AI để tạo đề ôn cho từng chương.

---

## PROMPT 1: Chương 1 — Computer Networks and the Internet

```
Tôi là sinh viên năm thứ hai ngành Khoa học Máy tính, đang ôn thi cuối kỳ môn Mạng máy tính.

Tài liệu tham chiếu:
- Slides: C:\Bach_Khoa\Nam_Bar_2025_2026\MMT\ôn CK\Slides\Chapter_1_v8.0.pdf
- Đề thi cũ: C:\Bach_Khoa\Nam_Bar_2025_2026\MMT\ôn CK\Exam (thư mục No Key, With Keys, Test For Revision)
- Tài liệu bổ trợ: C:\Bach_Khoa\Nam_Bar_2025_2026\MMT\ôn CK\VT

Vai trò của bạn là giáo sư đại học nghiêm túc, thiết kế đề ôn trắc nghiệm nâng cao bằng tiếng Việt học thuật cho **Chương 1: Computer Networks and the Internet**.

---

### PHẦN A — TÓM TẮT KIẾN THỨC VÀ SƠ ĐỒ TƯ DUY (BẮT BUỘC TRƯỚC KHI RA CÂU HỎI)

Trước khi đưa ra bất kỳ câu hỏi nào, bạn **BẮT BUỘC** phải thực hiện:

1. **Tóm tắt kiến thức cốt lõi** của Chương 1 theo từng mục lớn, trình bày ngắn gọn nhưng đầy đủ các khái niệm, công thức, và mối quan hệ quan trọng.

2. **Vẽ sơ đồ tư duy (mind map)** dạng text/markdown cho toàn bộ Chương 1, thể hiện cấu trúc phân cấp các chủ đề và mối liên hệ giữa chúng. Ví dụ format:

Chương 1: Introduction
├── 1. Internet là gì?
│   ├── Nuts and bolts view (hosts, links, routers, ISPs)
│   ├── Service view (infrastructure, programming interface)
│   └── Protocol (format, order, actions)
├── 2. Network Edge
│   ├── Access networks (DSL, Cable/HFC, FTTH, Ethernet, WiFi)
│   └── Physical media (guided vs unguided)
├── 3. Network Core
│   ├── Packet switching (store-and-forward, queueing)
│   ├── Circuit switching (FDM, TDM)
│   └── Packet vs Circuit comparison
├── 4. Internet Structure (ISP hierarchy, IXP, peering, content provider networks)
├── 5. Performance
│   ├── 4 loại delay: d_proc, d_queue, d_trans=L/R, d_prop=d/s
│   ├── Traffic intensity La/R
│   └── Throughput: min(Rs, Rc, R/N) — bottleneck link
├── 6. Security (malware, DoS, sniffing, spoofing)
├── 7. Protocol layers (TCP/IP 5 tầng vs OSI 7 tầng, encapsulation)
└── 8. Lịch sử Internet

---

### PHẦN B — PHẠM VI KIẾN THỨC CHI TIẾT

- Internet là gì? Giao thức (protocol) là gì? (format, order of messages, actions)
- Network edge: hosts, access networks (DSL, cable/HFC, FTTH, Ethernet, WiFi, cellular), physical media (guided: twisted pair, coax, fiber vs unguided: radio)
- Network core: packet switching (store-and-forward, queueing delay and loss) vs circuit switching (FDM/TDM), so sánh packet vs circuit switching (ví dụ 1Gbps link, 10 users)
- Internet structure: ISP hierarchy (access ISP → regional → Tier-1), IXP, peering, content provider networks
- Performance:
  + 4 loại delay: d_proc, d_queue, d_trans = L/R, d_prop = d/s
  + d_nodal = d_proc + d_queue + d_trans + d_prop
  + Traffic intensity La/R (gần 0: nhỏ, gần 1: lớn, lớn hơn 1: vô hạn)
  + Throughput: min(Rs, Rc, R/N) — bottleneck link
  + Traceroute
- Tổng quan bảo mật: malware (virus vs worm), DoS/DDoS, packet sniffing, IP spoofing
- Protocol layers và service models:
  + TCP/IP 5 tầng: Application → Transport → Network → Link → Physical
  + OSI 7 tầng: thêm Presentation, Session
  + Encapsulation: message → segment → datagram → frame
- Lịch sử Internet (ARPAnet → TCP/IP → WWW)

---

### PHẦN C — YÊU CẦU CÂU HỎI

- Không giới hạn số câu hỏi, miễn sao phủ đủ kiến thức toàn chương.
- Mỗi câu hỏi có đúng 4 lựa chọn A–D, tất cả đều phải hợp lý và có tính cạnh tranh trí tuệ.
- Mức độ khó cao, phù hợp chương trình đại học nâng cao.
- Tập trung vào lập luận, diễn giải, tổng hợp nhiều khái niệm — không hỏi ghi nhớ máy móc.
- Tích hợp bẫy khái niệm tinh vi khi thích hợp, tránh phương án nhiễu sai lộ liễu.
- Bao gồm cả câu hỏi tính toán (delay, throughput, traffic intensity, packet vs circuit switching) và câu hỏi lý thuyết sâu.

---

### PHẦN D — SAU KHI TRÌNH BÀY CÂU HỎI

Cung cấp phần riêng biệt:
- Đáp án đúng cho từng câu.
- Giải thích ngắn gọn nhưng chặt chẽ: tại sao đáp án đúng, tại sao các lựa chọn khác sai.
- Xác định quan niệm sai lầm phổ biến, lỗi lập luận điển hình, cạm bẫy khái niệm.

Viết mọi thứ bằng tiếng Việt học thuật rõ ràng, chính xác và trang trọng.
```

---

## PROMPT 2: Chương 2 — Application Layer

```
Tôi là sinh viên năm thứ hai ngành Khoa học Máy tính, đang ôn thi cuối kỳ môn Mạng máy tính.

Tài liệu tham chiếu:
- Slides: C:\Bach_Khoa\Nam_Bar_2025_2026\MMT\ôn CK\Slides\Chapter_2_v8.0.pdf
- Đề thi cũ: C:\Bach_Khoa\Nam_Bar_2025_2026\MMT\ôn CK\Exam
- Tài liệu bổ trợ: C:\Bach_Khoa\Nam_Bar_2025_2026\MMT\ôn CK\VT\Application Layer.pdf
- Tài liệu bổ trợ: C:\Bach_Khoa\Nam_Bar_2025_2026\MMT\ôn CK\VT\TT_APPLICATION_TRANSPORT_LAYER.pdf

Vai trò: giáo sư đại học nghiêm túc. Thiết kế đề ôn trắc nghiệm nâng cao bằng tiếng Việt học thuật cho **Chương 2: Application Layer**.

---

### PHẦN A — TÓM TẮT KIẾN THỨC VÀ SƠ ĐỒ TƯ DUY (BẮT BUỘC)

Trước khi đưa ra câu hỏi, bạn **BẮT BUỘC** phải:
1. **Tóm tắt kiến thức cốt lõi** của Chương 2 theo từng mục.
2. **Vẽ sơ đồ tư duy (mind map)** dạng text:

Chương 2: Application Layer
├── 1. Nguyên lý ứng dụng mạng
│   ├── Client-Server vs P2P
│   ├── Processes, Sockets, Addressing (IP + Port)
│   └── Transport service requirements (reliability, throughput, timing, security)
├── 2. Web và HTTP
│   ├── Non-persistent vs Persistent (response time = 2RTT + file trans.)
│   ├── HTTP request/response format, methods, status codes
│   ├── Cookies, Web cache, Conditional GET
│   └── HTTP/2 (HOL blocking, framing) → HTTP/3 (QUIC)
├── 3. E-mail
│   ├── SMTP (push, port 25, 7-bit ASCII, persistent)
│   ├── IMAP (pull, retrieval)
│   └── SMTP vs HTTP comparison
├── 4. DNS
│   ├── Distributed hierarchical database (Root → TLD → Authoritative)
│   ├── Local DNS server (proxy)
│   ├── Iterated vs Recursive query
│   ├── DNS caching và TTL
│   ├── Resource Records: A, NS, CNAME, MX
│   └── DNS security (DDoS, poisoning)
├── 5. P2P và BitTorrent
│   ├── Distribution time: D_cs vs D_p2p
│   └── BitTorrent: rarest first, tit-for-tat, optimistic unchoke
├── 6. Video Streaming và CDN
│   ├── DASH (manifest file, adaptive bitrate)
│   └── CDN: enter deep vs bring home
└── 7. Socket Programming (UDP vs TCP)

---

### PHẦN B — PHẠM VI KIẾN THỨC CHI TIẾT

- Kiến trúc ứng dụng: Client-Server vs P2P, process communication, sockets, addressing
- Transport services: TCP (reliable, flow/congestion control) vs UDP; TLS
- Web và HTTP:
  + Non-persistent: response time = 2RTT + file transmission time (per object)
  + Persistent (HTTP 1.1): as little as 1 RTT for all referenced objects
  + HTTP request: GET/POST/HEAD/PUT, header fields
  + HTTP response: status codes (200, 301, 400, 404, 505)
  + Cookies (4 components), Web cache (tính toán: cache hit rate, access link utilization, avg delay)
  + Conditional GET: If-modified-since → 304 Not Modified
  + HTTP/2: frame interleaving giải quyết HOL blocking; HTTP/3: QUIC over UDP
- E-mail: SMTP (port 25, push, 7-bit ASCII, CRLF.CRLF, persistent), IMAP (pull)
  + So sánh SMTP vs HTTP: push vs pull, ASCII, multipart vs separate
- DNS:
  + Root → TLD → Authoritative; Local DNS server (proxy)
  + Iterated vs Recursive query
  + DNS caching và TTL
  + RR: A (name→IP), NS (domain→auth DNS), CNAME (alias→canonical), MX (domain→mail server)
  + DNS security: DDoS, DNS poisoning, amplification
- P2P: D_cs = max{NF/us, F/dmin} vs D_p2p = max{F/us, F/dmin, NF/(us + Σui)}
  + BitTorrent: tracker, torrent, chunks (256Kb), rarest first, tit-for-tat, optimistic unchoke
- Video/CDN: DASH, CDN enter deep (Akamai) vs bring home (Limelight)
- Socket programming: UDP (SOCK_DGRAM) vs TCP (SOCK_STREAM)

---

### PHẦN C — YÊU CẦU CÂU HỎI

- Không giới hạn số câu, phủ đủ kiến thức toàn chương.
- 4 lựa chọn A–D, cạnh tranh trí tuệ. Mức độ khó cao.
- Bao gồm tính toán (HTTP response time, P2P distribution time, cache performance) và lý thuyết sâu.
- Bẫy: nhầm SMTP push vs HTTP pull, nhầm CNAME vs MX vs NS, nhầm persistent vs non-persistent timing, nhầm iterated vs recursive DNS.

---

### PHẦN D — ĐÁP ÁN VÀ GIẢI THÍCH

Đáp án + giải thích chi tiết + quan niệm sai lầm phổ biến. Viết bằng tiếng Việt học thuật.
```

---

## PROMPT 3: Chương 3 — Transport Layer (CHƯƠNG TRỌNG TÂM)

```
Tôi là sinh viên năm thứ hai ngành Khoa học Máy tính, đang ôn thi cuối kỳ môn Mạng máy tính.

Tài liệu tham chiếu:
- Slides: C:\Bach_Khoa\Nam_Bar_2025_2026\MMT\ôn CK\Slides\Chapter_3_v8.0.pdf
- Đề thi cũ: C:\Bach_Khoa\Nam_Bar_2025_2026\MMT\ôn CK\Exam
- Tài liệu bổ trợ: C:\Bach_Khoa\Nam_Bar_2025_2026\MMT\ôn CK\VT\Transport Layer.pdf
- Tài liệu bổ trợ: C:\Bach_Khoa\Nam_Bar_2025_2026\MMT\ôn CK\VT\TT_APPLICATION_TRANSPORT_LAYER.pdf

Vai trò: giáo sư đại học nghiêm túc. Thiết kế đề ôn trắc nghiệm nâng cao bằng tiếng Việt học thuật cho **Chương 3: Transport Layer**.

**ĐÂY LÀ CHƯƠNG QUAN TRỌNG NHẤT VÀ KHÓ NHẤT. Hãy tạo NHIỀU CÂU HỎI hơn các chương khác.**

---

### PHẦN A — TÓM TẮT KIẾN THỨC VÀ SƠ ĐỒ TƯ DUY (BẮT BUỘC)

1. **Tóm tắt kiến thức cốt lõi** chi tiết, đặc biệt các công thức, FSM, và cơ chế hoạt động.
2. **Vẽ sơ đồ tư duy (mind map)** dạng text:

Chương 3: Transport Layer
├── 1. Transport vs Network Layer
├── 2. Multiplexing / Demultiplexing
│   ├── Connectionless (UDP): dest port only
│   └── Connection-oriented (TCP): 4-tuple (src IP, src port, dst IP, dst port)
├── 3. UDP
│   ├── Segment format (src port, dst port, length, checksum)
│   ├── Internet checksum (ones complement)
│   └── Ưu điểm: no setup, no state, small header, no congestion control
├── 4. Reliable Data Transfer (rdt)
│   ├── rdt1.0: reliable channel
│   ├── rdt2.0: bit errors → ACK/NAK → fatal flaw (corrupted ACK/NAK)
│   ├── rdt2.1: seq num (0,1) handles duplicates
│   ├── rdt2.2: NAK-free (duplicate ACK = NAK)
│   ├── rdt3.0: errors + loss → timer/timeout
│   ├── Stop-and-wait: U_sender = (L/R) / (RTT + L/R)
│   └── Pipelining
│       ├── Go-Back-N: cumulative ACK, retransmit all from lost, receiver discards out-of-order
│       └── Selective Repeat: individual ACK, buffer out-of-order, SR dilemma (window ≤ seq_space/2)
├── 5. TCP
│   ├── Segment structure (seq num, ACK num, rwnd, flags)
│   ├── Seq num = byte-stream number of first byte
│   ├── Cumulative ACKs
│   ├── RTT estimation
│   │   ├── EstimatedRTT = (1-α)·Est + α·Sample (α=0.125)
│   │   ├── DevRTT = (1-β)·Dev + β·|Sample - Est| (β=0.25)
│   │   └── Timeout = EstimatedRTT + 4·DevRTT
│   ├── Fast retransmit: 3 duplicate ACKs → retransmit immediately
│   ├── Flow control: rwnd, LastByteSent - LastByteAcked ≤ rwnd
│   └── Connection management
│       ├── 3-way handshake: SYN → SYNACK → ACK
│       ├── Closing: FIN → ACK → FIN → ACK (TIMED_WAIT = 2·MSL)
│       └── 2-way handshake problems
├── 6. Congestion Control
│   ├── TCP AIMD: additive increase (+1 MSS/RTT), multiplicative decrease (÷2)
│   ├── Slow start: cwnd starts at 1 MSS, doubles every RTT
│   ├── ssthresh: transition point
│   ├── Loss events:
│   │   ├── Timeout → cwnd=1, ssthresh=cwnd/2 (Tahoe và Reno)
│   │   └── 3 dup ACKs → cwnd=cwnd/2 (Reno: fast recovery) vs cwnd=1 (Tahoe)
│   ├── TCP CUBIC, Delay-based (BBR), ECN
│   └── Fairness: AIMD converges to equal share
└── 7. QUIC (HTTP/3): Over UDP, 1 RTT setup, per-stream error control

---

### PHẦN B — PHẠM VI CHI TIẾT

- rdt protocols: FSM chi tiết, kịch bản (no error, packet loss, ACK loss, premature timeout)
- GBN vs SR: buffer/discard, cumulative vs individual ACK, SR dilemma (window ≤ seq_space/2)
- TCP tính toán: seq num/ACK num trong kịch bản cụ thể, RTT estimation step-by-step, utilization
- Congestion control: cwnd evolution qua nhiều RTT, phân biệt Tahoe vs Reno
- Flow control vs Congestion control: Flow = receiver (rwnd), Congestion = network (cwnd); actual = min(cwnd, rwnd)

---

### PHẦN C — YÊU CẦU CÂU HỎI

- NHIỀU CÂU HƠN các chương khác. 4 lựa chọn A–D, cạnh tranh trí tuệ.
- Đặc biệt: FSM/rdt, GBN vs SR, TCP seq/ACK num, cwnd evolution, flow vs congestion control.
- Bẫy: nhầm Tahoe vs Reno (sau 3 dup ACKs), nhầm ssthresh timing, nhầm rdt2.1 vs rdt2.2.

---

### PHẦN D — ĐÁP ÁN VÀ GIẢI THÍCH

Đáp án + giải thích chi tiết + quan niệm sai lầm + cạm bẫy. Viết bằng tiếng Việt học thuật.
```

---

## PROMPT 4: Chương 4 — Network Layer: Data Plane

```
Tôi là sinh viên năm thứ hai ngành Khoa học Máy tính, đang ôn thi cuối kỳ môn Mạng máy tính.

Tài liệu tham chiếu:
- Slides: C:\Bach_Khoa\Nam_Bar_2025_2026\MMT\ôn CK\Slides\Chapter_4_v8.0.pdf
- Đề thi cũ: C:\Bach_Khoa\Nam_Bar_2025_2026\MMT\ôn CK\Exam
- Tài liệu bổ trợ: C:\Bach_Khoa\Nam_Bar_2025_2026\MMT\ôn CK\VT\Network Layer.pdf

Vai trò: giáo sư đại học nghiêm túc. Thiết kế đề ôn trắc nghiệm nâng cao bằng tiếng Việt học thuật cho **Chương 4: Network Layer — Data Plane**.

---

### PHẦN A — TÓM TẮT KIẾN THỨC VÀ SƠ ĐỒ TƯ DUY (BẮT BUỘC)

1. **Tóm tắt kiến thức cốt lõi** theo từng mục.
2. **Vẽ sơ đồ tư duy (mind map)** dạng text:

Chương 4: Network Layer — Data Plane
├── 1. Overview
│   ├── Forwarding (local, per-router) vs Routing (global, path selection)
│   ├── Data plane vs Control plane
│   └── Service models: best-effort (Internet)
├── 2. Router Architecture
│   ├── Input ports → Switching fabric → Output ports
│   ├── Longest prefix match (TCAM), HOL blocking
│   ├── Switching: memory / bus / interconnection network (crossbar, Clos)
│   ├── Output: buffering (RTT·C or RTT·C/√N), scheduling (FIFO, Priority, RR, WFQ)
│   └── Buffer management: tail drop, ECN/RED
├── 3. IP Protocol
│   ├── Datagram format (20+ fields)
│   ├── Fragmentation: MTU, offset = byte_offset/8, fragflag
│   ├── IP addressing: 32-bit, subnets, CIDR (a.b.c.d/x), longest prefix matching
│   ├── DHCP: Discover → Offer → Request → ACK (broadcast, UDP 67/68)
│   ├── NAT: private IPs, translation table (IP+port)
│   └── IPv6: 128-bit, no checksum, no fragmentation, tunneling
├── 4. Generalized Forwarding (SDN)
│   ├── Match+action, Flow table, OpenFlow
│   └── Unifies: router, switch, firewall, NAT
├── 5. Middleboxes (NAT, firewalls, IDS, load balancers, NFV)
└── 6. Network Neutrality

---

### PHẦN B — PHẠM VI CHI TIẾT

- Subnetting/CIDR: IP + prefix → network address, broadcast, host range, số hosts
- Longest prefix matching: forwarding table + IP → output interface
- IP fragmentation: datagram size + MTU → fragments, offset, flags
- DHCP: 4 bước, encapsulation, broadcast addresses
- NAT table: mapping (private IP:port ↔ public IP:port)
- WFQ: bandwidth share = wi/(Σwj) × R
- IPv6 vs IPv4 differences

---

### PHẦN C — YÊU CẦU CÂU HỎI

- Không giới hạn số câu. 4 lựa chọn A–D, cạnh tranh trí tuệ.
- Nhiều tính toán: subnetting, prefix matching, fragmentation, NAT, WFQ.
- Bẫy: nhầm forwarding vs routing, nhầm data plane vs control plane, nhầm prefix length, nhầm fragment offset (bytes÷8).

---

### PHẦN D — ĐÁP ÁN VÀ GIẢI THÍCH

Đáp án + giải thích + quan niệm sai lầm. Viết bằng tiếng Việt học thuật.
```

---

## PROMPT 5: Chương 5 — Network Layer: Control Plane

```
Tôi là sinh viên năm thứ hai ngành Khoa học Máy tính, đang ôn thi cuối kỳ môn Mạng máy tính.

Tài liệu tham chiếu:
- Slides: C:\Bach_Khoa\Nam_Bar_2025_2026\MMT\ôn CK\Slides\Chapter_5_v8.0.pdf
- Đề thi cũ: C:\Bach_Khoa\Nam_Bar_2025_2026\MMT\ôn CK\Exam
- Tài liệu bổ trợ: C:\Bach_Khoa\Nam_Bar_2025_2026\MMT\ôn CK\VT\Network Layer.pdf

Vai trò: giáo sư đại học nghiêm túc. Thiết kế đề ôn trắc nghiệm nâng cao bằng tiếng Việt học thuật cho **Chương 5: Network Layer — Control Plane**.

---

### PHẦN A — TÓM TẮT KIẾN THỨC VÀ SƠ ĐỒ TƯ DUY (BẮT BUỘC)

1. **Tóm tắt kiến thức cốt lõi** theo từng mục.
2. **Vẽ sơ đồ tư duy (mind map)** dạng text:

Chương 5: Network Layer — Control Plane
├── 1. Routing Algorithms
│   ├── Link-State (LS) — Dijkstra
│   │   ├── Global info, O(n²) or O(n·log n)
│   │   ├── Step-by-step: N', D(v), p(v) table
│   │   └── Oscillation problem
│   └── Distance-Vector (DV) — Bellman-Ford
│       ├── Distributed, iterative, asynchronous
│       ├── dx(y) = min_v {c(x,v) + dv(y)}
│       ├── Count-to-infinity problem
│       └── Poisoned reverse (partial fix)
├── 2. LS vs DV Comparison
│   ├── Message complexity: LS = O(n·E), DV = neighbors only
│   ├── Convergence: LS = O(n²), DV = varies
│   └── Robustness: LS = local compute, DV = error propagates
├── 3. Intra-AS: OSPF
│   ├── Link-state, Dijkstra
│   ├── Hierarchical: backbone (area 0) + local areas
│   └── Authentication, multicast, equal-cost multipath
├── 4. Inter-AS: BGP
│   ├── eBGP (between ASes) vs iBGP (within AS)
│   ├── Path attributes: AS-PATH, NEXT-HOP
│   ├── Route selection: local pref → shortest AS-PATH → hot-potato → BGP ID
│   └── Policy-based routing
├── 5. SDN Control Plane
│   ├── Architecture: switches ↔ controller ↔ apps
│   └── OpenFlow, OpenDaylight, ONOS
├── 6. ICMP (ping, traceroute)
└── 7. Network Management (SNMP, NETCONF/YANG)

---

### PHẦN B — PHẠM VI CHI TIẾT

- Dijkstra step-by-step: đồ thị → bảng N', D(v), p(v) → shortest path tree
- Bellman-Ford iteration: DV → tính mới → converge?
- Count-to-infinity: kịch bản, poisoned reverse chỉ partial fix
- BGP route selection: nhiều routes + attributes → chọn theo thứ tự
- eBGP vs iBGP behavior
- ICMP + Traceroute: TTL mechanism

---

### PHẦN C — YÊU CẦU CÂU HỎI

- Không giới hạn số câu. 4 lựa chọn A–D, cạnh tranh trí tuệ.
- Tính toán: Dijkstra, Bellman-Ford, BGP route selection.
- Bẫy: nhầm LS vs DV, nhầm eBGP vs iBGP, nhầm AS-PATH vs NEXT-HOP, nhầm count-to-infinity vs oscillation.

---

### PHẦN D — ĐÁP ÁN VÀ GIẢI THÍCH

Đáp án + giải thích + quan niệm sai lầm. Viết bằng tiếng Việt học thuật.
```

---

## PROMPT 6: Chương 6 — The Link Layer and LANs

```
Tôi là sinh viên năm thứ hai ngành Khoa học Máy tính, đang ôn thi cuối kỳ môn Mạng máy tính.

Tài liệu tham chiếu:
- Slides: C:\Bach_Khoa\Nam_Bar_2025_2026\MMT\ôn CK\Slides\Chapter_6_v8.0.pdf
- Đề thi cũ: C:\Bach_Khoa\Nam_Bar_2025_2026\MMT\ôn CK\Exam
- Tài liệu bổ trợ: C:\Bach_Khoa\Nam_Bar_2025_2026\MMT\ôn CK\VT\Link Layer and Wireless.pdf

Vai trò: giáo sư đại học nghiêm túc. Thiết kế đề ôn trắc nghiệm nâng cao bằng tiếng Việt học thuật cho **Chương 6: The Link Layer and LANs**.

---

### PHẦN A — TÓM TẮT KIẾN THỨC VÀ SƠ ĐỒ TƯ DUY (BẮT BUỘC)

1. **Tóm tắt kiến thức cốt lõi** theo từng mục.
2. **Vẽ sơ đồ tư duy (mind map)** dạng text:

Chương 6: Link Layer and LANs
├── 1. Link Layer Services (framing, link access, reliable delivery, error detection)
├── 2. Error Detection và Correction
│   ├── Parity (single-bit, 2D parity → detect and correct 1 bit)
│   ├── Internet checksum
│   └── CRC
│       ├── Generator G(x), degree r
│       ├── Sender: append r zeros, XOR divide, get remainder R
│       ├── Transmit: D·2^r XOR R
│       └── Detect all burst errors ≤ r bits
├── 3. Multiple Access Protocols
│   ├── Channel partitioning: TDMA, FDMA
│   ├── Random access
│   │   ├── Slotted ALOHA: efficiency 1/e ≈ 37%
│   │   ├── Pure ALOHA: 1/(2e) ≈ 18%
│   │   ├── CSMA: listen before transmit
│   │   └── CSMA/CD: detect collision, binary exponential backoff, min frame = 2·d_prop·R
│   └── Taking turns: polling, token passing
├── 4. LANs
│   ├── MAC addresses: 48-bit flat vs IP 32-bit hierarchical
│   └── ARP: request=broadcast, reply=unicast; cross-subnet via router
├── 5. Ethernet
│   ├── Frame: preamble(7B)+SFD(1B)+dst+src+type+payload(46-1500B)+CRC
│   ├── Connectionless, unreliable, CSMA/CD
│   └── Standards: 10/100/1000/10G BASE-T
├── 6. Switches
│   ├── Self-learning, forwarding/filtering
│   ├── Switches vs Routers (L2 vs L3)
│   └── Spanning tree (loop prevention)
├── 7. VLANs
│   ├── Port-based, trunk ports, 802.1Q tagging (4B)
│   └── Inter-VLAN routing
└── 8. Data Center Networking

---

### PHẦN B — PHẠM VI CHI TIẾT

- CRC tính toán: D + G → XOR division → remainder R → transmitted bits
- ALOHA efficiency: Slotted Np(1-p)^(N-1), max 1/e; Pure: half
- CSMA/CD: min frame = 2·d_prop·R; binary exponential backoff
- ARP qua router: A→router MAC→router→B MAC→B
- Switch table: self-learning, forwarding decisions
- 802.1Q VLAN tagging

---

### PHẦN C — YÊU CẦU CÂU HỎI

- Không giới hạn số câu. 4 lựa chọn A–D, cạnh tranh trí tuệ.
- Tính toán: CRC, ALOHA efficiency, CSMA/CD min frame, ARP/MAC table.
- Bẫy: nhầm MAC vs IP scope, nhầm ARP broadcast vs unicast, nhầm switch vs router, nhầm CRC degree r vs remainder, nhầm preamble(7B) vs SFD(1B).

---

### PHẦN D — ĐÁP ÁN VÀ GIẢI THÍCH

Đáp án + giải thích + quan niệm sai lầm. Viết bằng tiếng Việt học thuật.
```

---

## PROMPT 7: Chương 7 + 8 — Wireless/Mobile và Security (Gộp, ít trọng tâm)

```
Tôi là sinh viên năm thứ hai ngành Khoa học Máy tính, đang ôn thi cuối kỳ môn Mạng máy tính.

Tài liệu tham chiếu:
- Slides: C:\Bach_Khoa\Nam_Bar_2025_2026\MMT\ôn CK\Slides\Chapter_7_v8.0.pdf
- Slides: C:\Bach_Khoa\Nam_Bar_2025_2026\MMT\ôn CK\Slides\Chapter_8_v8.0.pdf
- Đề thi cũ: C:\Bach_Khoa\Nam_Bar_2025_2026\MMT\ôn CK\Exam
- Tài liệu bổ trợ: C:\Bach_Khoa\Nam_Bar_2025_2026\MMT\ôn CK\VT\Link Layer and Wireless.pdf

Vai trò: giáo sư đại học nghiêm túc. Thiết kế đề ôn trắc nghiệm bằng tiếng Việt học thuật cho **Chương 7 (Wireless and Mobile Networks)** và **Chương 8 (Security)**, GỘP CHUNG.

**LƯU Ý:** Hai chương này KHÔNG phải trọng tâm. Tạo khoảng 15–20 câu tổng cộng, tập trung khái niệm cốt lõi.

---

### PHẦN A — TÓM TẮT KIẾN THỨC VÀ SƠ ĐỒ TƯ DUY (BẮT BUỘC)

1. **Tóm tắt kiến thức cốt lõi** cho cả hai chương.
2. **Vẽ sơ đồ tư duy (mind map)** dạng text:

Chương 7 + 8: Wireless và Security
│
├── CHƯƠNG 7: Wireless and Mobile Networks
│   ├── 1. Wireless Link Characteristics
│   │   ├── Path loss, multipath propagation, interference
│   │   ├── SNR vs BER tradeoff
│   │   └── Hidden terminal, exposed terminal
│   ├── 2. IEEE 802.11 (WiFi)
│   │   ├── Architecture: BSS, AP, ad-hoc
│   │   ├── 802.11 frame: 4 address fields
│   │   ├── CSMA/CA (not CD — signal attenuation too high to detect collision)
│   │   │   ├── DIFS → send → wait ACK
│   │   │   └── RTS/CTS (reserve channel, solve hidden terminal)
│   │   └── Association: passive/active scanning
│   ├── 3. Mobility
│   │   ├── Handoff (same subnet vs different subnet)
│   │   ├── Mobile IP: home agent, foreign agent, care-of-address
│   │   └── Indirect vs direct routing (triangle routing problem)
│   └── 4. Cellular Networks (4G/5G overview)
│
└── CHƯƠNG 8: Security in Computer Networks
    ├── 1. Principles: Confidentiality, Authentication, Integrity, Access/Availability
    ├── 2. Cryptography
    │   ├── Symmetric: DES (56-bit), AES (128/192/256), CBC mode
    │   └── Public key: RSA, K-(K+(m)) = m = K+(K-(m))
    ├── 3. Message Integrity
    │   ├── Hash: H(m) — MD5, SHA
    │   ├── MAC: H(m + s) with shared secret
    │   └── Digital signature: K-(H(m)), verified with K+
    │       └── CA: binds public key to entity
    ├── 4. Authentication: nonce (prevent replay), public key auth
    ├── 5. SSL/TLS: handshake, key derivation, sits between app and TCP
    ├── 6. IPsec: transport vs tunnel mode, AH vs ESP, VPN
    └── 7. Firewalls: stateless vs stateful, application gateway, IDS

---

### PHẦN B — PHẠM VI CHI TIẾT

Chương 7 (khoảng 7-10 câu):
- CSMA/CA vs CSMA/CD: tại sao WiFi dùng CA? (signal attenuation)
- RTS/CTS: giải quyết hidden terminal
- 802.11 frame 4 addresses
- Hidden vs exposed terminal
- Mobile IP: home/foreign agent, indirect vs direct routing

Chương 8 (khoảng 8-10 câu):
- Symmetric vs Public key: khi nào dùng gì
- Digital signature ≠ MAC: non-repudiation vs shared secret
- Hash vs MAC vs Digital signature: properties
- Nonce: prevent replay attack
- SSL/TLS handshake overview
- Firewall: stateless vs stateful
- IPsec: transport vs tunnel mode

---

### PHẦN C — YÊU CẦU CÂU HỎI

- Khoảng 15-20 câu tổng cộng. 4 lựa chọn A–D, cạnh tranh trí tuệ.
- Tập trung hiểu khái niệm, mức khó vừa đến cao.
- Bẫy: nhầm symmetric vs asymmetric usage, nhầm CSMA/CA vs CSMA/CD lý do, nhầm hidden vs exposed, nhầm hash vs MAC vs signature, nhầm stateless vs stateful firewall.

---

### PHẦN D — ĐÁP ÁN VÀ GIẢI THÍCH

Đáp án + giải thích + quan niệm sai lầm. Viết bằng tiếng Việt học thuật.
```

---

> **Ghi chú cuối:** Mỗi prompt đều yêu cầu AI thực hiện theo thứ tự:
> **Phần A** (Tóm tắt + Sơ đồ tư duy) → **Phần B** (Chi tiết kiến thức) → **Phần C** (Câu hỏi trắc nghiệm) → **Phần D** (Đáp án + Giải thích)
