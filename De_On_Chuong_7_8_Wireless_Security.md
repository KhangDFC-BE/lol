# ĐỀ ÔN TẬP TRẮC NGHIỆM — CHƯƠNG 7 & 8
## Mạng Máy Tính (Computer Networking: A Top-Down Approach, 8th Edition)
### Chương 7: Wireless and Mobile Networks | Chương 8: Security in Computer Networks

> **Lưu ý:** Hai chương này KHÔNG phải trọng tâm thi. Đề gồm 18 câu, tập trung khái niệm cốt lõi.

---

# PHẦN A — TÓM TẮT KIẾN THỨC CỐT LÕI VÀ SƠ ĐỒ TƯ DUY

---

## I. TÓM TẮT KIẾN THỨC CHƯƠNG 7: WIRELESS AND MOBILE NETWORKS

### 1. Đặc điểm liên kết không dây (Wireless Link Characteristics)

Liên kết không dây có 3 vấn đề chính mà mạng có dây không gặp:

| Vấn đề | Mô tả |
|---------|-------|
| **Path loss** (suy hao đường truyền) | Tín hiệu suy giảm khi truyền qua vật chất và khoảng cách |
| **Multipath propagation** | Tín hiệu phản xạ từ vật thể, đến đích ở các thời điểm khác nhau |
| **Interference** | Nhiễu từ các thiết bị khác cùng dải tần (2.4 GHz: WiFi, Bluetooth, lò vi sóng...) |

**SNR vs BER tradeoff:**
- SNR (Signal-to-Noise Ratio) càng cao → BER (Bit Error Rate) càng thấp → chất lượng tốt hơn
- Tăng công suất → tăng SNR → giảm BER
- Khi SNR thay đổi (do di chuyển), hệ thống tự động điều chỉnh kỹ thuật điều chế (rate adaptation): QAM256 → QAM16 → BPSK

**Hidden terminal vs Exposed terminal:**
- **Hidden terminal:** A và C đều muốn gửi tới B, nhưng A không nghe được C (và ngược lại) → gây xung đột tại B mà cả A và C đều không biết
- Giải pháp: RTS/CTS

### 2. IEEE 802.11 (WiFi)

**Kiến trúc:**
- **BSS (Basic Service Set):** Đơn vị cơ bản, gồm các wireless hosts + 1 Access Point (AP)
- **Infrastructure mode:** Host kết nối qua AP → mạng có dây
- **Ad-hoc mode:** Các host giao tiếp trực tiếp, không qua AP

**CSMA/CA — Tại sao WiFi dùng CA thay vì CD?**
- Trong Ethernet (CSMA/CD): trạm vừa gửi vừa nghe để phát hiện xung đột
- Trong WiFi: **KHÔNG THỂ phát hiện xung đột** vì:
  - Tín hiệu phát quá mạnh so với tín hiệu nhận (do suy hao — signal attenuation)
  - Hidden terminal: không nghe được tất cả các trạm
- → WiFi dùng **Collision Avoidance**: tránh xung đột thay vì phát hiện xung đột

**Quy trình CSMA/CA:**
1. Nếu kênh rảnh trong DIFS → gửi toàn bộ frame (không CD)
2. Nếu kênh bận → random backoff, đếm ngược khi kênh rảnh, gửi khi hết timer
3. Nếu không nhận ACK → tăng backoff, thử lại
4. Receiver: nhận OK → gửi ACK sau SIFS

**RTS/CTS (Request-to-Send / Clear-to-Send):**
- Mục đích: đặt chỗ kênh truyền, giải quyết **hidden terminal**
- Sender gửi RTS → AP broadcast CTS → tất cả node nghe CTS → defer (nhường kênh)
- RTS ngắn nên xung đột RTS ít tốn kém

**802.11 Frame — 4 trường địa chỉ:**

| Address | Ý nghĩa |
|---------|---------|
| Address 1 | MAC đích (host/AP nhận frame) |
| Address 2 | MAC nguồn (host/AP gửi frame) |
| Address 3 | MAC của router interface mà AP kết nối tới |
| Address 4 | Chỉ dùng trong ad-hoc mode |

**Association (kết nối với AP):**
- **Passive scanning:** AP broadcast beacon → host chọn AP → gửi Association Request → nhận Response
- **Active scanning:** Host broadcast Probe Request → các AP trả lời Probe Response → host chọn → Association

### 3. Mobility (Di động)

**Hai cách tiếp cận:**
- **Indirect routing:** Correspondent gửi tới home network → home gateway chuyển tiếp (tunnel) tới visited network → tới mobile
  - Ưu: transparent với correspondent (không cần biết mobile ở đâu)
  - Nhược: **Triangle routing** — kém hiệu quả khi correspondent và mobile cùng mạng
- **Direct routing:** Correspondent hỏi home HSS → lấy địa chỉ visited network → gửi trực tiếp
  - Ưu: hiệu quả hơn, không triangle routing
  - Nhược: không transparent, correspondent phải biết care-of-address

**Mobile IP (RFC 5944):**
- Home agent = vai trò HSS + home P-GW trong 4G
- Foreign agent = vai trò MME + S-GW trong 4G
- Sử dụng indirect routing qua tunnel

### 4. Mạng di động 4G/5G (Tổng quan)

- Kiến trúc 4G LTE: UE → eNode-B → S-GW → P-GW → Internet
- Thành phần chính: MME (mobility management), HSS (subscriber info), S-GW, P-GW
- Tunneling: GTP protocol, đóng gói trong UDP
- Handover: source BS → target BS, cập nhật tunnel endpoint tại S-GW

---

## II. TÓM TẮT KIẾN THỨC CHƯƠNG 8: SECURITY

### 1. Bốn nguyên tắc an ninh mạng

| Nguyên tắc | Ý nghĩa |
|-------------|---------|
| **Confidentiality** | Chỉ sender và receiver hiểu nội dung |
| **Authentication** | Xác thực danh tính các bên |
| **Message Integrity** | Tin nhắn không bị thay đổi trên đường truyền |
| **Access & Availability** | Dịch vụ luôn sẵn sàng cho người dùng hợp lệ |

### 2. Mật mã học (Cryptography)

**Symmetric Key (Khóa đối xứng):**
- Cùng một khóa K_S cho mã hóa và giải mã
- DES: 56-bit key, 64-bit block → đã yếu (brute force < 1 ngày)
- 3DES: mã hóa 3 lần với 3 khóa khác nhau
- **AES:** Thay thế DES, 128/192/256-bit key, cực kỳ an toàn
- Ưu: **nhanh** (100x nhanh hơn RSA)
- Nhược: Hai bên phải thỏa thuận khóa trước

**Public Key (Khóa công khai):**
- Hai khóa: K+ (public, ai cũng biết) và K- (private, chỉ chủ sở hữu biết)
- Tính chất quan trọng: **K-(K+(m)) = m = K+(K-(m))**
- RSA: Dựa trên độ khó phân tích thừa số nguyên tố lớn
- Nhược: **chậm** → thực tế dùng public key để trao đổi session key, rồi dùng symmetric key cho dữ liệu

### 3. Message Integrity (Tính toàn vẹn)

**Ba cơ chế — PHÂN BIỆT RÕ RÀNG:**

| | Hash H(m) | MAC H(m+s) | Digital Signature K-(H(m)) |
|---|-----------|-------------|---------------------------|
| **Cơ chế** | Hàm băm một chiều | Hash + shared secret | Hash + private key |
| **Integrity** | Co | Co | Co |
| **Authentication** | Khong | Co (biết shared secret) | Co (chỉ chủ private key ký được) |
| **Non-repudiation** | Khong | **Khong** (cả hai đều biết secret) | **Co** (chỉ có 1 người giữ private key) |
| **Thuật toán** | MD5 (128-bit), SHA-1 (160-bit) | HMAC | RSA + Hash |

> **Bẫy phổ biến:** MAC KHÔNG có non-repudiation vì cả hai bên đều biết shared secret → ai cũng có thể tạo MAC → không chứng minh được ai gửi trước tòa.

### 4. Authentication (Xác thực)

- **Nonce:** Số chỉ dùng một lần, chống **replay attack**
- Quy trình: Bob gửi nonce R → Alice encrypt R bằng shared key hoặc private key → Bob verify
- **Man-in-the-middle attack (ap5.0):** Trudy đứng giữa, gửi public key giả → giải pháp: **Certification Authority (CA)**

**CA (Certificate Authority):**
- Ràng buộc (bind) public key với thực thể cụ thể
- Certificate = {identity, K+} ký bởi CA dùng K-_CA
- Khi cần K+ của Bob → lấy certificate → dùng K+_CA giải mã → lấy K+_Bob

### 5. TLS (Transport Layer Security)

- Nằm giữa Application layer và TCP
- Cung cấp: confidentiality (symmetric encryption) + integrity (hashing) + authentication (public key)
- **TLS 1.3 Handshake (1 RTT):**
  1. Client gửi: cipher suites hỗ trợ, DH parameters
  2. Server trả lời: cipher suite chọn, DH parameters, signed certificate
  3. Client kiểm tra certificate, tạo key, gửi application request
- Key derivation: từ master secret → 4 keys: Kc, Mc (client→server), Ks, Ms (server→client)
- TLS 1.3: chỉ 5 cipher suites, bắt buộc Diffie-Hellman, AES-based

### 6. IPsec

**Hai chế độ:**

| | Transport Mode | Tunnel Mode |
|---|---------------|-------------|
| **Mã hóa** | Chỉ payload | Toàn bộ datagram gốc |
| **IP header gốc** | Giữ nguyên | Bị mã hóa, thêm IP header mới |
| **Ứng dụng** | End-to-end | **VPN** (gateway-to-gateway) |

**Hai giao thức:**

| | AH (Authentication Header) | ESP (Encapsulation Security Protocol) |
|---|---------------------------|--------------------------------------|
| **Authentication + Integrity** | Co | Co |
| **Confidentiality (encryption)** | **Khong** | **Co** |
| **Sử dụng** | Ít phổ biến | Phổ biến hơn |

- SA (Security Association): trạng thái kết nối một chiều, chứa SPI, encryption key, auth key...
- IPsec dùng sequence number chống replay attack

### 7. Firewalls

**Ba loại:**

| Loại | Cơ chế | Đặc điểm |
|------|--------|----------|
| **Stateless packet filter** | Lọc từng gói dựa trên IP, port, protocol, TCP flags | Không nhớ trạng thái |
| **Stateful packet filter** | Theo dõi trạng thái kết nối TCP (SYN, FIN) | Thông minh hơn: chỉ cho ACK nếu có SYN trước đó |
| **Application gateway** | Lọc ở tầng ứng dụng | Kiểm tra nội dung, cho phép user cụ thể |

**IDS (Intrusion Detection System):**
- Deep packet inspection: kiểm tra nội dung gói tin
- Phát hiện: port scanning, network mapping, DoS attack
- Đặt tại nhiều vị trí (DMZ, internal network)

---

## III. SƠ ĐỒ TƯ DUY (MIND MAP)

```
Chương 7 + 8: Wireless và Security
|
+-- CHƯƠNG 7: Wireless and Mobile Networks
|   |
|   +-- 1. Wireless Link Characteristics
|   |   +-- Path loss (suy hao theo khoảng cách)
|   |   +-- Multipath propagation (phản xạ đa đường)
|   |   +-- Interference (nhiễu cùng tần số)
|   |   +-- SNR tang → BER giam (chất lượng tốt hơn)
|   |   |   \-- Rate adaptation: QAM256 → QAM16 → BPSK
|   |   +-- Hidden terminal: A,C không nghe nhau → xung đột tại B
|   |   \-- Exposed terminal: B nghe A nên không dám gửi C (dù không xung đột)
|   |
|   +-- 2. IEEE 802.11 (WiFi)
|   |   +-- Architecture
|   |   |   +-- BSS = wireless hosts + AP
|   |   |   +-- Infrastructure mode (có AP)
|   |   |   \-- Ad-hoc mode (không AP)
|   |   |
|   |   +-- 802.11 Frame → 4 address fields
|   |   |   +-- Addr 1: MAC đích
|   |   |   +-- Addr 2: MAC nguồn
|   |   |   +-- Addr 3: MAC router interface
|   |   |   \-- Addr 4: chỉ dùng ad-hoc
|   |   |
|   |   +-- CSMA/CA (KHÔNG dùng CD)
|   |   |   +-- Lý do: signal attenuation → không detect được collision
|   |   |   +-- DIFS → gửi frame → chờ ACK (sau SIFS)
|   |   |   +-- Busy → random backoff → đếm ngược → gửi
|   |   |   \-- Không ACK → tăng backoff → thử lại
|   |   |
|   |   +-- RTS/CTS
|   |   |   +-- Đặt chỗ kênh truyền
|   |   |   +-- Giải quyết hidden terminal
|   |   |   \-- RTS → CTS (broadcast) → DATA → ACK
|   |   |
|   |   \-- Association
|   |       +-- Passive: beacon từ AP → host chọn
|   |       \-- Active: host broadcast probe → AP trả lời
|   |
|   +-- 3. Mobility
|   |   +-- Indirect routing
|   |   |   +-- Qua home network → tunnel → visited network
|   |   |   +-- Transparent với correspondent
|   |   |   \-- [!] Triangle routing problem
|   |   |
|   |   +-- Direct routing
|   |   |   +-- Hỏi home HSS → gửi thẳng visited network
|   |   |   +-- Hiệu quả hơn
|   |   |   \-- Không transparent (cần care-of-address)
|   |   |
|   |   \-- Mobile IP
|   |       +-- Home agent (HSS + home P-GW)
|   |       +-- Foreign agent (MME + S-GW)
|   |       \-- Indirect routing via tunnel
|   |
|   \-- 4. Cellular Networks (4G/5G)
|       +-- 4G LTE: UE → eNode-B → S-GW → P-GW → Internet
|       +-- Tunneling: GTP over UDP
|       +-- Handover: thay đổi tunnel endpoint
|       \-- 5G: millimeter wave, MIMO, pico-cells
|
\-- CHƯƠNG 8: Security in Computer Networks
    |
    +-- 1. Nguyên tắc: CIA + Availability
    |   +-- Confidentiality (bảo mật)
    |   +-- Authentication (xác thực)
    |   +-- Integrity (toàn vẹn)
    |   \-- Access & Availability (sẵn sàng)
    |
    +-- 2. Cryptography
    |   +-- Symmetric key
    |   |   +-- DES: 56-bit key → yếu (brute force < 1 ngày)
    |   |   +-- 3DES: 3 lần DES, 3 khóa
    |   |   \-- AES: 128/192/256-bit → chuẩn hiện tại
    |   |
    |   \-- Public key
    |       +-- RSA: K-(K+(m)) = m = K+(K-(m))
    |       +-- Chậm → dùng trao đổi session key
    |       \-- Bảo mật dựa trên khó phân tích thừa số
    |
    +-- 3. Message Integrity
    |   +-- Hash H(m): MD5 (128-bit), SHA-1 (160-bit)
    |   |   \-- Chỉ integrity, KHÔNG authentication
    |   |
    |   +-- MAC = H(m + shared_secret)
    |   |   +-- Integrity + Authentication
    |   |   \-- [!] KHÔNG có non-repudiation
    |   |
    |   \-- Digital Signature = K-(H(m))
    |       +-- Integrity + Authentication + Non-repudiation
    |       \-- CA: ràng buộc public key <-> entity
    |
    +-- 4. Authentication
    |   +-- Nonce: số dùng 1 lần → chống replay attack
    |   +-- Public key auth (ap5.0)
    |   \-- Man-in-the-middle → cần CA
    |
    +-- 5. TLS (Transport Layer Security)
    |   +-- Giữa Application và TCP layer
    |   +-- Handshake 1 RTT (TLS 1.3)
    |   |   +-- Client hello: cipher suites, DH params
    |   |   +-- Server hello: chọn cipher, certificate
    |   |   \-- Client verify cert → generate key
    |   +-- Key derivation: 4 keys (Kc, Mc, Ks, Ms)
    |   \-- 0-RTT: resumption → vulnerable to replay
    |
    +-- 6. IPsec
    |   +-- Transport mode: chỉ mã hóa payload
    |   +-- Tunnel mode: mã hóa toàn bộ → VPN
    |   +-- AH: auth + integrity (KHÔNG mã hóa)
    |   +-- ESP: auth + integrity + encryption
    |   +-- SA: trạng thái kết nối, SPI, keys
    |   \-- Sequence number: chống replay
    |
    \-- 7. Firewalls & IDS
        +-- Stateless: lọc từng gói, không nhớ trạng thái
        +-- Stateful: theo dõi TCP connection state
        +-- Application gateway: lọc tầng ứng dụng
        \-- IDS: deep packet inspection, phát hiện tấn công
```

---

# PHẦN B — ĐỀ TRẮC NGHIỆM (18 CÂU)

---

## CHƯƠNG 7: WIRELESS AND MOBILE NETWORKS (Câu 1–8)

---

**Câu 1.** Lý do chính khiến IEEE 802.11 sử dụng cơ chế CSMA/CA thay vì CSMA/CD như Ethernet là gì?

A. WiFi hoạt động ở tốc độ thấp hơn Ethernet nên không cần phát hiện xung đột

B. Cường độ tín hiệu phát quá lớn so với tín hiệu nhận được (do suy hao), khiến việc phát hiện xung đột trong khi truyền là không khả thi

C. Giao thức CSMA/CD đã bị IETF loại bỏ khỏi tất cả các chuẩn mạng hiện đại

D. WiFi sử dụng truyền thông song công (full-duplex) nên không xảy ra xung đột

---

**Câu 2.** Trong bối cảnh mạng không dây, vấn đề "hidden terminal" được mô tả chính xác nhất là:

A. Một trạm không thể tìm thấy Access Point do tín hiệu quá yếu

B. Hai trạm nằm ngoài vùng phủ sóng của nhau đều truyền đồng thời tới cùng một trạm đích, gây xung đột mà cả hai đều không phát hiện được

C. Một trạm bị che khuất vật lý bởi tường hoặc vật cản nên không thể kết nối mạng

D. Access Point ẩn SSID khiến các trạm không thể quét và phát hiện mạng

---

**Câu 3.** Cơ chế RTS/CTS trong 802.11 giải quyết vấn đề nào sau đây?

A. Giảm nhiễu từ các thiết bị hoạt động trên cùng dải tần 2.4 GHz

B. Cho phép trạm phát hiện xung đột trong khi đang truyền dữ liệu

C. Đặt chỗ (reserve) kênh truyền, giúp các trạm ẩn biết kênh đang bận và hoãn truyền

D. Tăng tốc độ truyền dữ liệu bằng cách loại bỏ khoảng thời gian chờ DIFS

---

**Câu 4.** Trong frame 802.11, có 4 trường địa chỉ MAC. Khi một wireless host H1 gửi frame qua AP tới router R1 trong infrastructure mode, trường Address 3 chứa thông tin gì?

A. Địa chỉ MAC của host H1

B. Địa chỉ MAC của Access Point

C. Địa chỉ MAC của router interface mà AP kết nối tới

D. Địa chỉ MAC broadcast dùng cho toàn bộ BSS

---

**Câu 5.** Trong quy trình CSMA/CA, khi một trạm cảm nhận kênh đang bận (busy), hành động tiếp theo là gì?

A. Gửi ngay lập tức và chấp nhận khả năng xung đột

B. Khởi tạo bộ đếm random backoff, đếm ngược khi kênh rảnh, và truyền khi bộ đếm về 0

C. Gửi tín hiệu jamming để thông báo xung đột cho các trạm khác

D. Chuyển sang kênh tần số khác và thử gửi lại ngay lập tức

---

**Câu 6.** Nhược điểm chính của phương pháp indirect routing trong quản lý di động là gì?

A. Correspondent phải biết chính xác vị trí hiện tại của mobile node

B. Xảy ra triangle routing: dữ liệu phải đi qua home network ngay cả khi correspondent và mobile cùng ở một mạng

C. Không hỗ trợ duy trì kết nối TCP khi mobile thay đổi visited network

D. Yêu cầu mobile node phải có hai địa chỉ IP công khai

---

**Câu 7.** Trong kiến trúc Mobile IP, "home agent" đóng vai trò tương đương với thành phần nào trong mạng 4G LTE?

A. eNode-B (Base Station)

B. S-GW (Serving Gateway) và MME (Mobility Management Entity)

C. HSS (Home Subscriber Service) và home P-GW (PDN Gateway)

D. UE (User Equipment)

---

**Câu 8.** Khi tỷ số SNR (Signal-to-Noise Ratio) giảm do mobile di chuyển xa khỏi base station, cơ chế rate adaptation hoạt động như thế nào?

A. Tăng tốc độ truyền để hoàn thành truyền dữ liệu trước khi tín hiệu mất hoàn toàn

B. Chuyển sang kỹ thuật điều chế có tốc độ thấp hơn nhưng BER thấp hơn (ví dụ: QAM256 → QAM16 → BPSK)

C. Giữ nguyên kỹ thuật điều chế và tăng công suất phát tới mức tối đa

D. Ngắt kết nối và thực hiện handover sang base station gần hơn

---

## CHƯƠNG 8: SECURITY IN COMPUTER NETWORKS (Câu 9–18)

---

**Câu 9.** Điểm khác biệt CỐT LÕI giữa mã hóa đối xứng (symmetric key) và mã hóa khóa công khai (public key) là:

A. Mã hóa đối xứng an toàn hơn mã hóa khóa công khai trong mọi trường hợp

B. Mã hóa đối xứng dùng cùng một khóa cho mã hóa và giải mã; mã hóa khóa công khai dùng cặp khóa khác nhau (public/private)

C. Mã hóa khóa công khai nhanh hơn nên được dùng để mã hóa toàn bộ dữ liệu truyền

D. Mã hóa đối xứng không yêu cầu hai bên chia sẻ bất kỳ thông tin bí mật nào trước

---

**Câu 10.** Trong thực tế, tại sao người ta thường dùng RSA (public key) để trao đổi session key, sau đó dùng AES (symmetric key) để mã hóa dữ liệu?

A. RSA chỉ có thể mã hóa các thông điệp có kích thước nhỏ hơn 128 bit

B. AES có khả năng chống brute-force kém hơn nên cần RSA bảo vệ

C. RSA rất chậm so với AES (khoảng 100 lần); dùng RSA để thiết lập khóa an toàn, sau đó dùng AES cho hiệu năng

D. AES không hỗ trợ authentication nên cần RSA bổ sung tính năng này

---

**Câu 11.** Đặc tính nào sau đây là điểm khác biệt CỐT LÕI giữa Digital Signature và MAC (Message Authentication Code)?

A. Digital Signature đảm bảo tính toàn vẹn (integrity), MAC thì không

B. MAC sử dụng hàm băm, Digital Signature thì không

C. Digital Signature cung cấp **non-repudiation** (chống chối bỏ) vì dùng private key; MAC không có vì cả hai bên đều biết shared secret

D. MAC chỉ hoạt động với symmetric key, Digital Signature chỉ hoạt động với DES

---

**Câu 12.** Nonce trong giao thức xác thực có vai trò gì?

A. Mã hóa toàn bộ nội dung thông điệp để đảm bảo bí mật

B. Là số chỉ sử dụng một lần, ngăn chặn **replay attack** — kẻ tấn công không thể phát lại thông điệp cũ vì nonce đã hết hiệu lực

C. Thay thế cho Certificate Authority trong việc xác thực public key

D. Tạo kết nối TCP an toàn giữa client và server

---

**Câu 13.** Phát biểu nào sau đây mô tả ĐÚNG về hàm băm mật mã (cryptographic hash function)?

A. Từ message digest H(m), có thể dễ dàng tìm lại thông điệp m gốc

B. Hàm băm tạo ra output có kích thước cố định, và về mặt tính toán không thể tìm được m từ H(m) cho trước

C. MD5 tạo ra message digest 256 bit, SHA-1 tạo ra 128 bit

D. Hàm băm mật mã hoạt động giống hoàn toàn Internet checksum và có mức bảo mật tương đương

---

**Câu 14.** Trong TLS 1.3 handshake, quá trình thiết lập kết nối an toàn diễn ra trong bao nhiêu RTT và sử dụng cơ chế trao đổi khóa nào?

A. 2 RTT, sử dụng RSA để trao đổi master secret

B. 1 RTT, bắt buộc sử dụng Diffie-Hellman cho trao đổi khóa

C. 0 RTT, không cần bất kỳ cơ chế trao đổi khóa nào

D. 3 RTT, sử dụng kết hợp RSA và DES

---

**Câu 15.** Sự khác biệt giữa IPsec transport mode và tunnel mode là gì?

A. Transport mode mã hóa toàn bộ IP datagram; tunnel mode chỉ mã hóa payload

B. Transport mode chỉ mã hóa payload datagram; tunnel mode mã hóa toàn bộ datagram gốc và đóng gói trong IP header mới

C. Transport mode dùng cho VPN; tunnel mode dùng cho giao tiếp end-to-end

D. Không có sự khác biệt; hai mode hoàn toàn tương đương về chức năng

---

**Câu 16.** Trong IPsec, giao thức ESP (Encapsulation Security Protocol) khác AH (Authentication Header) ở điểm nào?

A. AH cung cấp mã hóa (confidentiality) còn ESP thì không

B. ESP cung cấp authentication, integrity VÀ confidentiality; AH chỉ cung cấp authentication và integrity, KHÔNG mã hóa

C. AH phổ biến hơn ESP trong triển khai VPN thực tế

D. ESP không hỗ trợ sequence number để chống replay attack

---

**Câu 17.** Firewall loại stateful packet filter có ưu điểm gì so với stateless packet filter?

A. Stateful filter hoạt động nhanh hơn vì không cần kiểm tra header

B. Stateful filter theo dõi trạng thái kết nối TCP (SYN/FIN), chỉ cho phép gói tin thuộc kết nối hợp lệ — ví dụ: không cho ACK đi vào nếu chưa có SYN tương ứng

C. Stateful filter có thể kiểm tra nội dung tầng ứng dụng (deep packet inspection)

D. Stateful filter không cần Access Control List (ACL) để hoạt động

---

**Câu 18.** Trong mô hình bảo mật e-mail an toàn, Alice muốn gửi email đảm bảo cả confidentiality, integrity và authentication. Cô ấy cần sử dụng bao nhiêu loại khóa và là những loại nào?

A. 1 khóa: private key của Alice

B. 2 khóa: private key của Alice và public key của Bob

C. 3 khóa: private key của Alice (ký digital signature), public key của Bob (mã hóa session key), và symmetric session key mới (mã hóa dữ liệu)

D. 2 khóa: symmetric key chia sẻ trước và public key của CA

---

# PHẦN D — ĐÁP ÁN VÀ GIẢI THÍCH CHI TIẾT

---

## CHƯƠNG 7: WIRELESS AND MOBILE NETWORKS

---

### Câu 1 — Đáp án: **B**

> **B. Cường độ tín hiệu phát quá lớn so với tín hiệu nhận được (do suy hao), khiến việc phát hiện xung đột trong khi truyền là không khả thi.**

**Giải thích:** Trong Ethernet có dây, trạm phát có thể đồng thời lắng nghe kênh để phát hiện xung đột (Collision Detection). Trong môi trường không dây, tín hiệu phát cực mạnh so với tín hiệu nhận (do path loss/fading), nên trạm không thể phân biệt tín hiệu nhận với nhiễu trong khi đang phát. Thêm vào đó, hidden terminal khiến trạm không thể nghe tất cả các nguồn xung đột. Do đó, WiFi chuyển sang Collision Avoidance — tránh xung đột trước khi nó xảy ra.

**Quan niệm sai lầm:**
- A sai: tốc độ không phải lý do; nhiều chuẩn WiFi hiện đại có tốc độ vượt xa Ethernet
- D sai: WiFi sử dụng half-duplex trên cùng kênh vô tuyến

---

### Câu 2 — Đáp án: **B**

> **B. Hai trạm nằm ngoài vùng phủ sóng của nhau đều truyền đồng thời tới cùng một trạm đích, gây xung đột mà cả hai đều không phát hiện được.**

**Giải thích:** Hidden terminal xảy ra khi A và C đều muốn gửi tới B, nhưng A nằm ngoài phạm vi của C (và ngược lại). Cả A và C đều cảm nhận kênh "rảnh" (vì không nghe được nhau) → cả hai gửi → xung đột tại B. Đây là vấn đề đặc thù của mạng không dây mà CSMA đơn thuần không giải quyết được.

**Quan niệm sai lầm:**
- A, C, D đều mô tả các vấn đề khác (tín hiệu yếu, vật cản vật lý, ẩn SSID) — không liên quan đến hidden terminal

---

### Câu 3 — Đáp án: **C**

> **C. Đặt chỗ (reserve) kênh truyền, giúp các trạm ẩn biết kênh đang bận và hoãn truyền.**

**Giải thích:** RTS/CTS hoạt động: Sender gửi RTS (ngắn) → AP broadcast CTS → TẤT CẢ node trong phạm vi AP nghe được CTS → biết kênh đã được đặt chỗ → defer (hoãn truyền). Nhờ vậy, ngay cả các hidden terminal (không nghe được sender) vẫn nghe được CTS từ AP và biết phải chờ. RTS ngắn nên dù bị xung đột cũng ít tốn kém.

**Quan niệm sai lầm:**
- B sai: RTS/CTS KHÔNG phải cơ chế phát hiện xung đột mà là tránh xung đột
- D sai: RTS/CTS không loại bỏ DIFS, chúng bổ sung thêm bước trước truyền dữ liệu

---

### Câu 4 — Đáp án: **C**

> **C. Địa chỉ MAC của router interface mà AP kết nối tới.**

**Giải thích:** Trong infrastructure mode, frame 802.11 cần 3 địa chỉ: Address 1 = MAC đích (AP), Address 2 = MAC nguồn (H1), Address 3 = MAC của router interface. Lý do cần Address 3: AP hoạt động ở layer 2 (link layer), khi chuyển frame từ 802.11 sang 802.3 Ethernet, AP cần biết MAC đích thực sự (router) để đặt vào Ethernet frame. Address 4 chỉ dùng trong ad-hoc mode.

---

### Câu 5 — Đáp án: **B**

> **B. Khởi tạo bộ đếm random backoff, đếm ngược khi kênh rảnh, và truyền khi bộ đếm về 0.**

**Giải thích:** Đây là bước 2 trong quy trình CSMA/CA: khi kênh bận, trạm chọn giá trị backoff ngẫu nhiên, chỉ đếm ngược khi kênh rảnh (timer đóng băng khi kênh bận lại), và truyền khi timer về 0. Nếu không nhận ACK → tăng khoảng backoff và lặp lại.

**Quan niệm sai lầm:**
- A sai: gửi ngay khi bận là ALOHA, không phải CSMA
- C sai: jamming signal là cơ chế của CSMA/CD (Ethernet), không dùng trong WiFi

---

### Câu 6 — Đáp án: **B**

> **B. Xảy ra triangle routing: dữ liệu phải đi qua home network ngay cả khi correspondent và mobile cùng ở một mạng.**

**Giải thích:** Indirect routing: correspondent luôn gửi datagram tới home address → home network tunnel tới visited network → mobile. Khi correspondent và mobile cùng ở visited network, dữ liệu vẫn phải "vòng" qua home network → kém hiệu quả (triangle routing). Ưu điểm: transparent — correspondent không cần biết mobile ở đâu.

**Quan niệm sai lầm:**
- C sai: indirect routing HỖ TRỢ duy trì TCP connection khi mobile chuyển network (vì address không đổi)

---

### Câu 7 — Đáp án: **C**

> **C. HSS (Home Subscriber Service) và home P-GW (PDN Gateway).**

**Giải thích:** Theo slides: "mobile IP home agent: combined roles of 4G HSS and home P-GW." Home agent trong Mobile IP vừa lưu thông tin subscriber (như HSS) vừa là gateway chuyển tiếp dữ liệu (như P-GW).

**Quan niệm sai lầm:**
- B sai: S-GW và MME tương ứng với **foreign agent**, không phải home agent

---

### Câu 8 — Đáp án: **B**

> **B. Chuyển sang kỹ thuật điều chế có tốc độ thấp hơn nhưng BER thấp hơn (ví dụ: QAM256 → QAM16 → BPSK).**

**Giải thích:** Rate adaptation là cơ chế thay đổi kỹ thuật điều chế (modulation) động theo SNR. Khi SNR giảm, BER tăng → hệ thống chuyển sang modulation đơn giản hơn (ít bit/symbol hơn) để giảm BER xuống mức chấp nhận được, đánh đổi tốc độ lấy độ tin cậy.

---

## CHƯƠNG 8: SECURITY

---

### Câu 9 — Đáp án: **B**

> **B. Mã hóa đối xứng dùng cùng một khóa cho mã hóa và giải mã; mã hóa khóa công khai dùng cặp khóa khác nhau (public/private).**

**Giải thích:** Đây là định nghĩa cơ bản nhất. Symmetric: K_S mã hóa và giải mã. Public key: K+ (public) mã hóa, K- (private) giải mã, hoặc ngược lại cho digital signature.

**Quan niệm sai lầm:**
- C sai hoàn toàn: public key CHẬM HƠN, không nhanh hơn
- D sai: symmetric key YÊU CẦU chia sẻ secret key trước — đây chính là nhược điểm lớn nhất

---

### Câu 10 — Đáp án: **C**

> **C. RSA rất chậm so với AES (khoảng 100 lần); dùng RSA để thiết lập khóa an toàn, sau đó dùng AES cho hiệu năng.**

**Giải thích:** Slides ghi rõ: "DES is at least 100 times faster than RSA." Phép luỹ thừa modular trong RSA rất tốn tính toán. Do đó, thực tế dùng RSA (public key) chỉ để trao đổi session key K_S một cách an toàn (vì không cần chia sẻ secret trước), sau đó dùng symmetric key (AES) cho dữ liệu.

---

### Câu 11 — Đáp án: **C**

> **C. Digital Signature cung cấp non-repudiation (chống chối bỏ) vì dùng private key; MAC không có vì cả hai bên đều biết shared secret.**

**Giải thích:** Đây là điểm khác biệt quan trọng nhất:
- **Digital Signature:** Dùng private key (chỉ 1 người có) → chứng minh chính xác AI đã ký → có thể mang ra tòa (non-repudiation)
- **MAC:** Dùng shared secret (2 người đều biết) → cả hai đều CÓ THỂ tạo MAC → không chứng minh được ai gửi

**Quan niệm sai lầm:**
- A sai: CẢ HAI đều đảm bảo integrity
- B sai: Digital Signature thực tế cũng dùng hash → K-(H(m))

---

### Câu 12 — Đáp án: **B**

> **B. Là số chỉ sử dụng một lần, ngăn chặn replay attack — kẻ tấn công không thể phát lại thông điệp cũ vì nonce đã hết hiệu lực.**

**Giải thích:** Nonce = "number used only once." Trong protocol ap4.0: Bob gửi R (nonce) → Alice encrypt R → trả lại. Nếu Trudy ghi lại và phát lại response cũ, Bob sẽ gửi nonce MỚI khác → response cũ không khớp → replay bị chặn.

**Quan niệm sai lầm:**
- A sai: nonce KHÔNG mã hóa nội dung, chỉ là thách thức (challenge) để chứng minh "live"
- C sai: nonce hoàn toàn khác vai trò của CA

---

### Câu 13 — Đáp án: **B**

> **B. Hàm băm tạo ra output có kích thước cố định, và về mặt tính toán không thể tìm được m từ H(m) cho trước.**

**Giải thích:** Tính chất hash mật mã: (1) many-to-1, (2) fixed-size output, (3) tính một chiều — computationally infeasible to find m given H(m).

**Quan niệm sai lầm:**
- C sai ngược: MD5 = 128 bit, SHA-1 = 160 bit (không phải 256 và 128)
- D sai: Internet checksum KHÔNG an toàn — dễ dàng tìm message khác có cùng checksum (slides minh họa: IOU 100.99 và IOU 900.19 cùng checksum)

---

### Câu 14 — Đáp án: **B**

> **B. 1 RTT, bắt buộc sử dụng Diffie-Hellman cho trao đổi khóa.**

**Giải thích:** TLS 1.3 cải tiến so với phiên bản trước: handshake chỉ 1 RTT (trước đó 2 RTT). TLS 1.3 bắt buộc Diffie-Hellman (không cho RSA key exchange như TLS 1.2), chỉ 5 cipher suites, AES-based, HMAC-SHA.

**Quan niệm sai lầm:**
- A sai: TLS 1.3 KHÔNG dùng RSA cho key exchange và chỉ cần 1 RTT
- C: 0-RTT tồn tại nhưng chỉ cho resumption (kết nối lại), vulnerable to replay, không phải mặc định

---

### Câu 15 — Đáp án: **B**

> **B. Transport mode chỉ mã hóa payload datagram; tunnel mode mã hóa toàn bộ datagram gốc và đóng gói trong IP header mới.**

**Giải thích:** Transport mode: giữ IP header gốc, chỉ mã hóa/authenticate payload → dùng end-to-end. Tunnel mode: toàn bộ datagram gốc (kể cả IP header) bị mã hóa, đóng gói trong datagram mới với IP header mới → dùng cho **VPN** (gateway-to-gateway).

**Quan niệm sai lầm:**
- A sai: mô tả ngược hoàn toàn
- C sai: cũng ngược — transport dùng end-to-end, tunnel dùng cho VPN

---

### Câu 16 — Đáp án: **B**

> **B. ESP cung cấp authentication, integrity VÀ confidentiality; AH chỉ cung cấp authentication và integrity, KHÔNG mã hóa.**

**Giải thích:** Slides nêu rõ: AH [RFC 4302] provides source authentication & data integrity but NOT confidentiality. ESP [RFC 4303] provides source authentication, data integrity, AND confidentiality. ESP phổ biến hơn AH.

**Quan niệm sai lầm:**
- A sai hoàn toàn: ngược lại — AH KHÔNG mã hóa

---

### Câu 17 — Đáp án: **B**

> **B. Stateful filter theo dõi trạng thái kết nối TCP (SYN/FIN), chỉ cho phép gói tin thuộc kết nối hợp lệ — ví dụ: không cho ACK đi vào nếu chưa có SYN tương ứng.**

**Giải thích:** Stateless filter xử lý từng gói độc lập → có thể cho qua gói ACK dù chưa có connection (vì ACL rule cho phép dest port 80, ACK set). Stateful filter duy trì bảng trạng thái kết nối: theo dõi SYN → ESTABLISHED → FIN → chỉ cho phép gói thuộc kết nối đã thiết lập. Timeout cho kết nối không hoạt động.

**Quan niệm sai lầm:**
- C sai: deep packet inspection là của IDS/application gateway, không phải stateful packet filter
- A sai: stateful filter CHẬM HƠN (do duy trì state), không nhanh hơn

---

### Câu 18 — Đáp án: **C**

> **C. 3 khóa: private key của Alice (ký digital signature), public key của Bob (mã hóa session key), và symmetric session key mới (mã hóa dữ liệu).**

**Giải thích:** Slides (slide 56) nêu rõ: "Alice uses three keys: her private key, Bob's public key, new symmetric key."
- **K-_Alice:** Ký H(m) → digital signature → đảm bảo integrity + authentication + non-repudiation
- **K+_Bob:** Mã hóa session key K_S → chỉ Bob giải mã được
- **K_S (symmetric):** Mã hóa nội dung email → hiệu quả cho dữ liệu lớn

**Quan niệm sai lầm:**
- B thiếu symmetric session key — không đủ để đảm bảo hiệu năng mã hóa dữ liệu lớn

---

# BẢNG TỔNG HỢP ĐÁP ÁN

| Câu | Đáp án | Chủ đề |
|-----|--------|--------|
| 1 | **B** | CSMA/CA vs CSMA/CD |
| 2 | **B** | Hidden terminal |
| 3 | **C** | RTS/CTS |
| 4 | **C** | 802.11 frame addressing |
| 5 | **B** | CSMA/CA procedure |
| 6 | **B** | Indirect routing — triangle routing |
| 7 | **C** | Mobile IP home agent |
| 8 | **B** | Rate adaptation (SNR/BER) |
| 9 | **B** | Symmetric vs Public key |
| 10 | **C** | RSA + AES hybrid |
| 11 | **C** | Digital Signature vs MAC |
| 12 | **B** | Nonce — replay attack |
| 13 | **B** | Cryptographic hash function |
| 14 | **B** | TLS 1.3 handshake |
| 15 | **B** | IPsec transport vs tunnel mode |
| 16 | **B** | ESP vs AH |
| 17 | **B** | Stateful vs stateless firewall |
| 18 | **C** | Secure email — 3 keys |

---

> **Tài liệu tham chiếu:** Computer Networking: A Top-Down Approach, 8th Edition — J.F. Kurose & K.W. Ross (Pearson, 2020), Chapters 7 & 8.