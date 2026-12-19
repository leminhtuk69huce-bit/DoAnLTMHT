# ĐỀ CƯƠNG ÔN TẬP GIỮA KỲ — LẬP TRÌNH HỆ THỐNG MẠNG (HUCE)
*(Tổng hợp từ toàn bộ Slide bài giảng của ThS. Bùi Thanh Phong + liên hệ trực tiếp code đồ án `FTPClient`)*

> [!NOTE]
> **Cấu trúc thi & quy chế (Slide 1):**
> * **Hình thức:** Trắc nghiệm trên máy tính + Lập trình trên máy tính (tại phòng học trên laptop cá nhân).
> * **Tài liệu:** Được mang slide bài giảng đã in ra giấy (đóng thành 1 quyển, ghi rõ họ tên).
> * **Trọng số điểm:** Điểm giữa kỳ chiếm **50% Điểm quá trình** (và 2 điểm trong Điểm kết thúc).
> * File [client-hoat-dong-bang-hinh.md](file:///C:/Users/Acer/.gemini/antigravity/brain/b8242a6c-488d-4f22-88d2-fb9bcd77021e/client-hoat-dong-bang-hinh.md) được giữ nguyên vẹn để bạn ôn phần đồ án sau.

---

## PHẦN I. LÝ THUYẾT MẠNG & GIAO THỨC (SLIDE 2, 3, 4, 5)

### Chương 1: Tổng quan về Internet & Lập trình Hệ thống Mạng (Slide 2)
1. **Khái niệm Lập trình Hệ thống Mạng (LTHTM):**
   * Là thiết kế và cài đặt các chương trình hoạt động trên **thiết bị cuối (end system / host)** của Internet, trao đổi dữ liệu theo một giao thức truyền thông ở **tầng ứng dụng (Application layer)**.
   * Ứng dụng mạng còn gọi là **ứng dụng phân tán** (các thành phần chạy trên nhiều máy khác nhau, phối hợp qua trao đổi bản tin).
2. **So sánh mô hình TCP/IP (4 tầng) và OSI (7 tầng):**
   | OSI (7 tầng) | TCP/IP (4 tầng) | Giao thức / Thiết bị tiêu biểu |
   |---|---|---|
   | Application, Presentation, Session | **Application** | HTTP, FTP, SMTP, POP3, DNS *(phạm vi môn LTHTM)* |
   | Transport | **Transport** | TCP, UDP |
   | Network | **Internet** | IP, Router (3 tầng dưới) |
   | Data-link, Physical | **Network Interface** | Ethernet, WiFi 802.11, Switch (2 tầng dưới) |

```mermaid
flowchart LR
    subgraph EDGE["Biên mạng (Edge)"]
        PC["Client / Host"]
        SV["Server"]
        SW["Switch / WiFi AP"]
        PC --- SW
    end
    subgraph CORE["Lõi mạng (Core) - Chuyển mạch gói"]
        R1(("Router 1"))
        R2(("Router 2"))
        R3(("Router 3"))
        R1 --- R2 --- R3
    end
    SW --- R1
    R3 --- SV
```

3. **Biên mạng (Edge) & Lõi mạng (Core):**
   * **Edge:** Thiết bị cuối (PC, laptop, server, mobile, IoT) + mạng truy nhập (LAN có dây qua **Switch**, WiFi 802.11 qua **Access Point**).
   * **Core:** Mạng lưới các **Router** truyền dữ liệu theo nguyên lý **Chuyển mạch gói (Packet Switching)**:
     * **Dồn kênh thống kê:** chia sẻ băng thông theo nhu cầu, có hàng đợi (dễ gây trễ/mất gói khi tắc nghẽn).
     * **Store-and-Forward:** Router phải nhận đủ cả gói $L$ bit mới chuyển tiếp sang đường truyền tốc độ $R$ bps. Thời gian truyền qua 1 chặng là $\frac{L}{R}$; qua $N$ chặng (tức $N-1$ router) là $N \cdot \frac{L}{R}$.
     * *Ví dụ hay thi:* $L = 7.5\text{ Mbit}$, $R = 1.5\text{ Mbps}$, đi qua **2 router** (3 chặng) $\Rightarrow \text{Delay} = 3 \times \frac{7.5}{1.5} = 15\text{ s}$.
   * **Cấu trúc phân cấp ISP:** Access ISP $\to$ Regional ISP $\to$ Tier-1 ISP, kết nối trung chuyển tại **IXP (Internet Exchange Point)**.
   * **Lệnh `tracert`:** kiểm tra đường đi gói tin (tối đa 30 hop), dấu `*` nghĩa là router không phản hồi (Request timed out).
4. **Phân loại mức lập trình mạng:**
   * **Mức thấp:** Lập trình trực tiếp Socket API (TCP/UDP), tự định nghĩa giao thức *(môn học dùng C++ Winsock)*.
   * **Mức trung:** Dùng thư viện có sẵn giao thức (HTTP/FTP/SMTP).
   * **Mức cao:** Framework web (Laravel, SpringBoot, ASP.NET...).

---

### Chương 2: Mô hình & Giao thức Tầng Ứng dụng (Slide 3 & 4)
1. **Ba mô hình ứng dụng mạng:**
   * **Client/Server:** Server có **IP tĩnh và cổng (port) cố định**, luôn chạy chờ phục vụ; Client chủ động kết nối khi cần (IP có thể động). Địa chỉ một tiến trình = **IP + Port**.
   * **Peer-to-Peer (P2P):** Không tách Server/Client; mỗi máy (peer) vừa là Client vừa là Server, giao tiếp trực tiếp, mở rộng tốt (BitTorrent).
   * **Hybrid:** Kết hợp cả hai — dùng Server trung tâm để quản lý tài khoản, tra cứu IP khi đăng nhập; dùng P2P để truyền/nhắn tin trực tiếp (Skype, Messenger, Telegram).

```mermaid
flowchart LR
    subgraph CS["1. Client / Server"]
        C1["Client"] -->|"Yêu cầu"| S1[("Server<br/>IP tĩnh + Port")]
        S1 -->|"Phản hồi"| C1
    end
    subgraph P2P["2. Peer-to-Peer"]
        P1["Peer A"] <-->|"Ngang hàng"| P2["Peer B"]
        P2 <--> P3["Peer C"]
        P1 <--> P3
    end
    subgraph HY["3. Hybrid"]
        HC1["User A"] -.->|"Đăng nhập / Tìm IP"| HS[("Server trung tâm")]
        HC2["User B"] -.->|"Đăng nhập / Tìm IP"| HS
        HC1 <-->|"Chat / Gọi trực tiếp (P2P)"| HC2
    end
```

2. **Dịch vụ tầng Giao vận (TCP vs UDP):**
   * **TCP (Connection-oriented):** Phải thiết lập kết nối trước khi truyền; truyền **tin cậy (no loss)**, đúng thứ tự, có điều khiển luồng và tắc nghẽn. Dùng cho: **HTTP, FTP, SMTP, POP3, Telnet**.
   * **UDP (Connectionless):** Không thiết lập kết nối; nhanh, nhẹ nhưng không tin cậy. Dùng cho: **điện thoại Internet (VoIP), game/video thời gian thực** (chịu được mất gói nhẹ — *loss-tolerant*).
3. **Giao thức HTTP (Web — Cổng 80, RFC 2616):**
   * **Phi trạng thái (Stateless):** Server không lưu lịch sử các lần tương tác trước.
   * **Nonpersistent (HTTP/1.0 mặc định):** Mỗi kết nối TCP chỉ tải 1 đối tượng $\Rightarrow$ tốn $2\text{RTT} + t_{\text{file}}$ cho mỗi đối tượng.
   * **Persistent (HTTP/1.1 mặc định, `Connection: keep-alive`):** Tải nhiều đối tượng trên cùng 1 kết nối TCP $\Rightarrow$ tiết kiệm RTT.
   * **Method:** `GET`, `POST`, `HEAD` (chỉ lấy header), `PUT`, `DELETE`.
   * **Mã phản hồi:** `200 OK`, `301 Moved Permanently` (kèm `Location`), `400 Bad Request`, `404 Not Found`, `505 HTTP Version Not Supported`.

```mermaid
sequenceDiagram
    participant C as Web Client
    participant S as Web Server (Port 80)
    Note over C,S: Nonpersistent (mỗi file mở 1 kết nối TCP mới = 2 RTT)
    C->>S: TCP Handshake (1 RTT)
    C->>S: GET index.html
    S-->>C: 200 OK + index.html (1 RTT + t_file)
    Note over C,S: Đóng TCP rồi mở lại cho ảnh tiếp theo...
    Note over C,S: Persistent (1 kết nối TCP dùng chung nhiều file)
    C->>S: TCP Handshake (1 RTT)
    C->>S: GET pic1.jpg
    S-->>C: pic1.jpg
    C->>S: GET pic2.jpg
    S-->>C: pic2.jpg
```

4. **Giao thức FTP (Truyền file — Cổng 21, RFC 959):** *(Trọng tâm đồ án của bạn)*
   * **Có trạng thái (Stateful):** Lưu tài khoản đã xác thực, thư mục hiện tại.
   * **2 kết nối tách biệt (Out-of-band):** Kênh điều khiển (**Port 21**, giữ suốt phiên) và Kênh dữ liệu (mở mới cho mỗi lần truyền danh sách/file, xong thì đóng).
   * **2 chế độ kênh dữ liệu:**
     * **Active (`PORT`):** Client mở cổng chờ, Server chủ động kết nối tới Client (từ port 20).
     * **Passive (`PASV`):** Server mở cổng động $p$ và báo `227 Entering Passive Mode (h1,h2,h3,h4,p1,p2)`; Client chủ động kết nối tới Server. Công thức tính cổng: $\text{port} = p_1 \times 256 + p_2$. *(Ví dụ: `(...,237,147)` $\Rightarrow 237 \times 256 + 147 = 60819$)*.
   * **Lệnh & Mã hay gặp:** `USER`, `PASS`, `PASV`, `LIST`, `RETR` (tải về), `STOR` (tải lên), `CWD`, `PWD`, `QUIT`. Mã: `220` (Sẵn sàng), `331` (Cần pass), `230` (Login OK), `530` (Lỗi login), `227` (PASV), `150` (Bắt đầu truyền), `226` (Truyền xong), `550` (Không thấy file), `221` (Tạm biệt).
5. **Thư điện tử: SMTP (Cổng 25) & POP3 (Cổng 110):**
   * **SMTP (Stateful, RFC 2821):** Chuyển thư từ Client lên Mail Server và giữa các Mail Server với nhau.
     * Lệnh chính: `HELO`, `MAIL FROM:<...>`, `RCPT TO:<...>`, `DATA` (kết thúc nội dung thư bằng **`\r\n.\r\n`**), `QUIT`.
     * Mã SMTP: `220` (Ready), `250` (OK), `354` (Bắt đầu nhập nội dung sau `DATA`), `221` (Closing).
   * **Định dạng Email (RFC 822) & MIME:** Header (`From`, `To`, `Subject`) + **dòng trống** + Body. Đính kèm ảnh/file dùng **MIME** (`MIME-Version: 1.0`, `Content-Type`, `Content-Transfer-Encoding: base64`).
   * **POP3 (Cổng 110):** Dùng để tải thư từ Mail Server về User Agent.
     * **3 pha:** **Authentication** (`USER`, `PASS`) $\to$ **Transaction** (`STAT`, `LIST`, `RETR`, `DELE`, `RSET`) $\to$ **Update** (`QUIT` — lúc này thư đánh dấu `DELE` mới bị xóa thật).
     * Mã phản hồi POP3 chỉ có 2 dạng: **`+OK`** và **`-ERR`**.

```mermaid
flowchart LR
    UA1["Mail Client (An)"] -->|"SMTP (Port 25)"| MS1[("Mail Server A<br/>Hàng đợi Queue")]
    MS1 -->|"SMTP (Port 25)"| MS2[("Mail Server B<br/>Hòm thư Mailbox")]
    MS2 -->|"POP3 (Port 110)"| UA2["Mail Client (Bảo)"]
```

---

### Chương 3: Giao diện Socket & WinSock API (Slide 5)
1. **Socket là gì?** Là **điểm cuối truyền thông (communication endpoint)** giúp 2 tiến trình trao đổi dữ liệu qua mạng; hệ điều hành quản lý mỗi socket qua một số hiệu gọi là **Socket Descriptor**.
2. **Định danh 1 kết nối TCP/IP Socket:** Họ giao thức (`PF_INET`/`AF_INET`), kiểu Socket (`SOCK_STREAM` cho TCP, `SOCK_DGRAM` cho UDP), Local IP & Local Port, Remote IP & Remote Port.
3. **Phân nhóm Port (2 byte: 0 – 65535):**
   * **Well-known ports:** `0 – 1023` (FTP 21, Telnet 23, SMTP 25, HTTP 80, POP3 110).
   * **Private / Registered ports:** `1024 – 49151`.
   * **Dynamic ports:** `49152 – 65535`.
4. **Thư viện WinSock (`winsock2.h`, `ws2_32.lib`):**
   * Khởi tạo & giải phóng: `WSAStartup(...)` và `WSACleanup()`.
   * Chuyển đổi byte order (Host $\leftrightarrow$ Network Byte Order): `htons()` (Host to Network Short), `ntohs()`.
   * Chuyển đổi IP: `inet_addr("192.168.1.1")` (chuỗi $\to$ số 32-bit), `inet_ntoa(in_addr)` (số $\to$ chuỗi).
   * Truy vấn thông tin: `gethostbyname(name)` (trả về `struct hostent*`), `getservbyname(...)`.
   * Cấu trúc địa chỉ IPv4: `struct sockaddr_in` (`sin_family = AF_INET`, `sin_port = htons(port)`, `sin_addr`).
5. **Thứ tự gọi Socket API chuẩn:**
   * **Client TCP:** `socket()` $\to$ `connect()` $\to$ `send()` / `recv()` $\to$ `closesocket()` *(không cần `bind`)*.
   * **Server TCP:** `socket()` $\to$ `bind()` $\to$ `listen()` $\to$ `accept()` (tạo slave socket) $\to$ `recv()` / `send()` $\to$ `closesocket(slave)`.

---

## PHẦN II. KỸ THUẬT LẬP TRÌNH C++ MẠNG (SLIDE 6, 7, REGEX)

### 1. Xử lý Xâu, File & Hướng đối tượng (Slide 6)
* **Xâu C (`<cstring>`, `<cstdlib>`):** Kết thúc bằng `'\0'` (vd `"USER"` tốn 5 byte). Hàm hay dùng: `strcmp`, `strchr`, `strstr`, `strtok` (tách từ), `strcpy`, `strcat`, `sprintf` (tạo xâu theo định dạng), `atoi`/`atof` (đổi sang số).
* **Xâu C++ (`<string>`, `<sstream>`):** `find()` (trả về `string::npos` nếu không thấy), `substr(pos, len)`, `size()`, `empty()`, `to_string()`, `stoi()`, `stof()`. Dùng `ostringstream` để ghép chuỗi lệnh, `istringstream` để tách từ.
* **Tách cặp `key=value` chuẩn thi:**
  ```cpp
  size_t p = line.find('=');
  if (p != string::npos) {
      string key = line.substr(0, p);
      string val = line.substr(p + 1);
  }
  ```
* **Thao tác File:**
  * Chuẩn C (`<cstdio>`): `fopen("a.txt", "r")`, đọc từng dòng `while (fgets(line, 256, f) != NULL)`, `fclose(f)`.
  * Chuẩn C++ (`<fstream>`): `ifstream fin("a.txt");` / `ofstream fout("b.txt");`, đọc dòng `while (getline(fin, s))` hoặc đọc nhị phân theo khối `fin.read(buf, len)` kết hợp `fin.gcount()`.
* **OOP C++:** Lớp con `class D : public B` kế thừa `public` và `protected` của `B`. Hàm `virtual` giúp thực hiện **đa hình động** (dynamic binding) khi gọi qua con trỏ/tham chiếu lớp cha. Khi `delete` qua con trỏ lớp cha, hàm hủy lớp cha nên là `virtual`.

### 2. Tham số hàm `main` & Giao diện dòng lệnh CLI (Slide 7 + `cli.h`)
* **Tham số `main(int argc, char* argv[])`:**
  * `argc`: tổng số tham số dòng lệnh **tính cả tên file `.exe`** (`argv[0]`).
  * Ví dụ `tlp.exe 10 20 30` $\Rightarrow$ `argc = 4`, `argv[0] = "tlp.exe"`, `argv[1] = "10"`, đổi sang số bằng `atoi(argv[1])`.
* **Framework `CmdLineInterface` (`cli.h` / `cli.cpp` của thầy Phong):**
  * Quy trình vòng lặp `run()`: `readCmd()` $\to$ `parseCmd()` (tách thành `cmd_argv[]`, `cmd_argc`) $\to$ `doCmd()` $\to$ gọi hàm `doXxx`.
  * Lệnh `quit` được lớp cha `CmdLineInterface` xử lý sẵn qua `doQuit()` (`bRunning = false`).
  * Cách tạo lớp CLI con (như `FTPClientCLI` của bạn):
    ```cpp
    class MyCLI : public CmdLineInterface {
    public:
        MyCLI() : CmdLineInterface("prompt> ") { initCmd(); }
    protected:
        void initCmd() override {
            addCmd("tenlenh", CLI_CAST(&MyCLI::doTenLenh));
        }
    private:
        void doTenLenh(string cmd_argv[], int cmd_argc); // cmd_argv[0] la ten lenh
    };
    ```
  * *Lưu ý slide 7:* Slide mẫu `TinhtoanCLI::doPow` có lỗi đánh máy `cmd_agrv[1]` (đúng là `cmd_argv[1]`).

### 3. Biểu thức chính quy — RegEx (File RegEx)
* **Ký tự Meta:**
  * `.`: mọi ký tự trừ xuống dòng (`\r`, `\n`).
  * `[abc]` / `[^abc]`: tập ký tự khớp / tập phủ định (không thuộc).
  * `*` (0 hoặc nhiều), `+` (1 hoặc nhiều), `?` (0 hoặc 1), `{n,m}` (từ $n$ đến $m$ lần), `{n}` (đúng $n$ lần), `{n,}` (từ $n$ lần trở lên).
  * `^` (đầu dòng), `$` (cuối dòng), `(a|b)` (nhóm và hoặc), `\` (thoát ký tự đặc biệt như `\.`).
* **Ký hiệu tắt:** `\d` = `[0-9]`, `\D` = `[^\d]`, `\w` = `[a-zA-Z0-9_]`, `\W` = `[^\w]`, `\s` = khoảng trắng, `\S` = khác khoảng trắng, `\b` = ranh giới từ.
* **Trong C++ (`#include <regex>`):**
  * `regex_match(s, m, re)`: **toàn bộ** xâu `s` phải khớp.
  * `regex_search(s, m, re)`: chỉ cần **một đoạn con** khớp.
  * Cờ `regex::icase` để bỏ phân biệt hoa/thường.
  * *Nhớ thoát dấu `\` thành `\\` trong chuỗi C++*, ví dụ: `regex("^USER (\\S+)\\r\\n$")`.

---

## PHẦN III. KIẾN TRÚC CLIENT / SERVER THEO FRAMEWORK THẦY PHONG (SLIDE 8, 9, 10)

### 1. Bộ lớp Framework của thầy Bùi Phong
| Lớp | File | Vai trò & Phương thức chính |
|---|---|---|
| `Socket` | `socket.h/.cpp` | Bọc WinSock: `startUp()`, `cleanUp()`, `close()`, `getHostname()`, `getLocalAddress()`. |
| `TcpSocket` | `tcpsocket.h/.cpp` | Kế thừa `Socket`. Dùng cho kết nối TCP điểm-điểm: `connect()`, `send()`, `recv()`, `recvLine()`, `shutdown()`. |
| `TcpClient` | `tcpclient.h/.cpp` | Chứa `TcpSocket localsocket`. Phương thức: `open(host, port)`, `close()`, `isConnected()`, `sendStringRequest()`, `recvGetLine()`, `recvDataBuffer()`. |
| `TcpServerSocket` | `tcpserversocket.h/.cpp` | Kế thừa `Socket`. Đóng gói `bind`, `listen`, `accept`: `setListen(port)`, `accept()`. |
| `TCPServer` | `tcpserver.h/.cpp` | Chứa `TcpServerSocket master`. Phương thức: `start()`, `stop()`, `isRunning()`, `run()`, `addCmd()`, `doCmd()`, `virtual startNewSession(TcpSocket slave) = 0`. |
| `Session` | `session.h/.cpp` | Đại diện 1 phiên kết nối (chứa `TcpSocket slave`, `bool quitSession`, `isQuit()`). |
| `ServerConfig` | `serverconfig.h/.cpp` | Quản lý cấu hình & tài khoản (`addAccount`, `authenticate`, `getAccount`, `removeAccount`). |

### 2. Lập trình Client (Slide 8)
* **Cấu trúc Client 3 module:** Giao diện (`FTPClientCLI`), Quản lý kết nối (`TcpClient`), Thực thi giao thức (`FTPClient`).
* **Lưu ý buffer khi nhận dữ liệu:** Nếu khai báo `char buffer[256]`, chỉ gọi `recvDataBuffer(buffer, 255)` để chừa 1 byte gán `buffer[bytes] = '\0'`.
* **Liên hệ đồ án `FTPClient` của bạn:**
  * `FTPClient` kế thừa `TcpClient`, dùng `localsocket` làm **kênh điều khiển** (cổng 21) và tạo `TcpSocket dataSocket` làm **kênh dữ liệu** khi gọi `openDataConnection()` (`PASV`).
  * Lệnh trọng tâm `mget` (`bulkDownload`): gọi `listFiles()` (1 lần `PASV` + `LIST`) để lấy danh sách, lọc bỏ thư mục (kết thúc bằng `/`), rồi lặp `downloadFile()` (`PASV` + `RETR`) cho từng file.

### 3. Server Tuần tự vs Server Đồng thời (Slide 9 & 10)
* **Master Socket (Passive):** Lắng nghe cố định ở cổng dịch vụ (vd cổng 21).
* **Slave Socket:** Được tạo ra bởi `accept()` cho riêng từng Client.
* **Server tuần tự (Iterative):** Xong hoàn toàn phiên của Client A (`close(slave)`) mới quay lại `accept()` Client B $\Rightarrow$ Client sau phải xếp hàng chờ.
* **Server đồng thời (Concurrent — Multi-threaded):**
  * **Tiến trình (Process)** là chương trình đang thực thi. **Luồng (Thread)** là đơn vị thực thi bên trong tiến trình.
  * Các luồng trong 1 tiến trình **chia sẻ** mã lệnh, biến toàn cục, tài nguyên (socket, file), nhưng mỗi luồng có **Stack riêng (biến cục bộ riêng)**.
  * **Đa luồng C++11 (`#include <thread>`):**
    * Tạo luồng với hàm thành viên: `std::thread t(&TCPServer::startNewSession, this, slave);`
    * **`join()` (nhập luồng):** luồng chính dừng chờ luồng con chạy xong.
    * **`detach()` (tách luồng):** luồng con chạy độc lập, luồng chính chạy tiếp ngay. *(Lưu ý: Slide 10 bị đặt nhầm tiêu đề giữa 2 trang `join` và `detach` — khi thi nhớ đúng bản chất: `join` = chờ, `detach` = tách chạy độc lập)*.
  * **Trong `TCPServer::run()` đồng thời:** Sau khi `slave = master.accept();`, phải tạo luồng và gọi **`t.detach()`** (nếu gọi `join()` thì server lại trở thành tuần tự!).

```mermaid
flowchart LR
    subgraph IT["Server Tuần tự (Iterative)"]
        I1["accept() Client A"] --> I2["Xử lý xong A"] --> I3["Đóng slave A"] --> I4["accept() Client B (phải chờ)"]
    end
    subgraph CC["Server Đồng thời (Concurrent - std::thread)"]
        C1["accept()"] --> C2["Tạo Thread 1 (detach) phục vụ A"]
        C1 --> C3["accept() ngay lập tức"] --> C4["Tạo Thread 2 (detach) phục vụ B"]
    end
```

---

## PHẦN IV. CÂU HỎI TRẮC NGHIỆM & BÀI TẬP CODE ÔN THI (CÓ ĐÁP ÁN)

### A. 35 Câu Trắc nghiệm Trọng tâm
1. Lập trình hệ thống mạng thuộc phạm vi tầng nào của mô hình TCP/IP?
   **Đáp án:** Tầng **Application** (Ứng dụng).
2. Ba tầng Application, Presentation, Session của OSI gộp thành tầng nào trong TCP/IP?
   **Đáp án:** **Application**.
3. Gói tin $L = 7.5\text{ Mbit}$ truyền qua 2 router với tốc độ đường truyền $R = 1.5\text{ Mbps}$ theo kiểu Store-and-Forward. Tổng độ trễ truyền là bao nhiêu?
   **Đáp án:** **$15\text{ s}$** (2 router = 3 chặng $\Rightarrow 3 \times \frac{7.5}{1.5} = 15\text{ s}$).
4. Điểm trung chuyển nơi các nhà mạng (ISP) kết nối trao đổi lưu lượng với nhau gọi là gì?
   **Đáp án:** **IXP (Internet Exchange Point)**.
5. Địa chỉ của một tiến trình Server trên mạng gồm những gì?
   **Đáp án:** **Địa chỉ IP + Số hiệu cổng (Port)**.
6. Mô hình ứng dụng mạng nào kết hợp Server trung tâm (quản lý đăng nhập/IP) và kết nối trực tiếp giữa các máy trạm?
   **Đáp án:** **Hybrid** (ví dụ Skype, Messenger).
7. Nhóm ứng dụng nào sau đây bắt buộc không được mất dữ liệu (*no loss*): truyền file, email, web hay gọi thoại VoIP?
   **Đáp án:** Truyền file, email, web (còn VoIP/video streaming là *loss-tolerant*).
8. Chế độ HTTP cho phép gửi nhiều cặp request/response trên cùng một kết nối TCP là gì?
   **Đáp án:** **Persistent HTTP** (HTTP/1.1 mặc định).
9. Thời gian tải 1 đối tượng bằng Nonpersistent HTTP (bỏ qua thời gian truyền dữ liệu nhỏ) xấp xỉ bao nhiêu RTT?
   **Đáp án:** **$2\text{ RTT}$** (1 RTT bắt tay TCP + 1 RTT gửi request và nhận response).
10. Method HTTP nào chỉ yêu cầu Server trả về phần Header mà không có Body?
    **Đáp án:** **HEAD**.
11. Mã trạng thái HTTP `301` có ý nghĩa gì?
    **Đáp án:** **Moved Permanently** (tài nguyên đã chuyển sang địa chỉ mới ở trường `Location`).
12. So sánh tính trạng thái của HTTP và FTP?
    **Đáp án:** HTTP là **phi trạng thái (stateless)**; FTP là **có trạng thái (stateful)**.
13. Trong chế độ Passive (`PASV`) của FTP, bên nào chủ động mở kết nối tới kênh dữ liệu?
    **Đáp án:** **Client** chủ động kết nối tới cổng mà Server báo về.
14. Server trả về `227 Entering Passive Mode (127,0,0,1,78,32)`. Cổng dữ liệu là bao nhiêu?
    **Đáp án:** **$20000$** ($78 \times 256 + 32$).
15. Cổng mặc định của HTTP, FTP (điều khiển), Telnet, SMTP, POP3 lần lượt là gì?
    **Đáp án:** **80, 21, 23, 25, 110**.
16. Trong SMTP, Client kết thúc phần nội dung thư sau lệnh `DATA` bằng chuỗi nào?
    **Đáp án:** **`\r\n.\r\n`** (một dòng chỉ chứa duy nhất dấu chấm).
17. Mã phản hồi `354` trong SMTP xuất hiện sau lệnh nào?
    **Đáp án:** Sau lệnh **`DATA`** (báo Server sẵn sàng nhận nội dung thư).
18. Ba pha của một phiên POP3 theo đúng thứ tự là gì?
    **Đáp án:** **Authentication $\to$ Transaction $\to$ Update**.
19. Mã phản hồi của giao thức POP3 gồm những dạng nào?
    **Đáp án:** Chỉ có **`+OK`** và **`-ERR`**.
20. Lệnh POP3 nào đánh dấu xóa thư? Khi nào thư mới bị xóa thật?
    **Đáp án:** Lệnh **`DELE`**. Thư chỉ bị xóa thật khi kết thúc bằng lệnh **`QUIT`** (pha Update).
21. Để truyền tệp ảnh/nhị phân đính kèm trong Email, chuẩn mở rộng nào được sử dụng?
    **Đáp án:** **MIME** (thường mã hóa bằng `base64`).
22. Kiểu Socket nào dùng cho TCP và kiểu nào dùng cho UDP?
    **Đáp án:** TCP dùng **`SOCK_STREAM`**; UDP dùng **`SOCK_DGRAM`**.
23. Dải cổng Well-known ports nằm trong khoảng nào?
    **Đáp án:** **`0 – 1023`**.
24. Hai hàm WinSock chuyển đổi số nguyên 16-bit giữa Host Byte Order và Network Byte Order?
    **Đáp án:** **`htons()`** và **`ntohs()`**.
25. Hàm chuyển chuỗi IP `"192.168.1.1"` sang số nguyên 32-bit?
    **Đáp án:** **`inet_addr()`** (ngược lại từ `in_addr` sang chuỗi là **`inet_ntoa()`**).
26. Client TCP có bắt buộc gọi hàm `bind()` trước `connect()` không?
    **Đáp án:** **Không**, hệ điều hành tự gán cổng tạm cho Client.
27. `char s[] = "FTP";` chiếm bao nhiêu byte trong bộ nhớ?
    **Đáp án:** **4 byte** (gồm `'F'`, `'T'`, `'P'`, `'\0'`).
28. Hàm `string::find()` trả về giá trị gì khi không tìm thấy?
    **Đáp án:** **`string::npos`**.
29. Chạy lệnh `myftp.exe 127.0.0.1 21` thì `argc` và `argv[1]` bằng gì?
    **Đáp án:** `argc = 3`, `argv[1] = "127.0.0.1"`.
30. Trong `CmdLineInterface`, macro `CLI_CAST` dùng để làm gì?
    **Đáp án:** Ép kiểu con trỏ hàm thành phần của lớp CLI con về kiểu `CLI_CMD_FUNC` của lớp cha `CmdLineInterface`.
31. Trong RegEx, mẫu `^[a-z0-9_-]{3,15}$` có khớp với `"Hu_ce"` hoặc `"ab"` không?
    **Đáp án:** **Không** (`"Hu_ce"` có chữ hoa `H`; `"ab"` chỉ có 2 ký tự < 3).
32. `regex_match` và `regex_search` khác nhau điểm nào?
    **Đáp án:** `regex_match` yêu cầu **toàn bộ chuỗi** khớp; `regex_search` chỉ cần **một chuỗi con** khớp.
33. Hàm nào tạo ra **Slave socket** ở phía Server?
    **Đáp án:** **`accept()`**.
34. Các luồng (thread) trong cùng 1 tiến trình KHÔNG chia sẻ thành phần nào?
    **Đáp án:** **Stack và biến cục bộ** (chúng chia sẻ code, biến toàn cục, tài nguyên mở như socket/file).
35. Trong `TCPServer::run()` bản đồng thời, tại sao gọi `t.detach()` mà không gọi `t.join()`?
    **Đáp án:** Vì `join()` sẽ chặn luồng chính chờ phiên kết thúc mới `accept()` tiếp $\Rightarrow$ biến thành Server tuần tự.

---

### B. 6 Dạng Bài tập Lập trình hay gặp (Kèm Code mẫu)

#### Dạng 1: Xử lý xâu giao thức / Tệp cấu hình (`key=value`, HTTP, SMTP)
*Đề mẫu:* Tách tên lệnh và email từ chuỗi `"RCPT TO:<sv@huce.edu.vn>"` hoặc tách cặp `key=value` từ tệp cấu hình.
```cpp
// Tach key=value tu file
ifstream fin("server.conf");
string line;
while (getline(fin, line)) {
    size_t pos = line.find('=');
    if (pos != string::npos) {
        string key = line.substr(0, pos);
        string val = line.substr(pos + 1);
        cout << key << " -> " << val << endl;
    }
}
```

#### Dạng 2: Dùng RegEx C++ kiểm tra định dạng bản tin
*Đề mẫu:* Kiểm tra chuỗi lệnh có đúng dạng `"USER <tên>\r\n"` (tên gồm chữ/số/gạch dưới) và trích xuất tên.
```cpp
#include <regex>
regex re("^USER (\\w+)\\r\\n$");
smatch m;
if (regex_match(cmd, m, re)) {
    cout << "Username: " << m[1] << endl;
}
```

#### Dạng 3: Tham số hàm `main(int argc, char* argv[])`
*Đề mẫu:* Viết chương trình nhận 3 số nguyên từ dòng lệnh và tính tổng lập phương (hoặc đọc tên file từ `argv[1]`).
```cpp
int main(int argc, char* argv[]) {
    if (argc != 4) {
        cerr << "Cach dung: tlp <a > <b> <c>" << endl;
        return 1;
    }
    int a = atoi(argv[1]), b = atoi(argv[2]), c = atoi(argv[3]);
    cout << "Tong = " << (a*a*a + b*b*b + c*c*c) << endl;
    return 0;
}
```

#### Dạng 4: Mở rộng lớp `CmdLineInterface` (`cli.h`)
*Đề mẫu:* Thêm một lệnh mới (ví dụ `add a b` hoặc `ip`) vào lớp CLI kế thừa `CmdLineInterface`.
```cpp
// 1. Trong file .h: khai bao void doAdd(string cmd_argv[], int cmd_argc);
// 2. Trong initCmd(): addCmd("add", CLI_CAST(&MyCLI::doAdd));
// 3. Cai dat:
void MyCLI::doAdd(string cmd_argv[], int cmd_argc) {
    if (cmd_argc != 3) {
        cerr << "Cu phap: add <a> <b>" << endl;
        return;
    }
    double a = atof(cmd_argv[1].c_str());
    double b = atof(cmd_argv[2].c_str());
    cout << "a + b = " << (a + b) << endl;
}
```

#### Dạng 5: Viết Client đơn giản bằng `TcpSocket` hoặc kế thừa `TcpClient`
*Đề mẫu:* Kết nối tới một Server tại `host:port`, gửi chuỗi yêu cầu, nhận phản hồi và in ra (có bắt ngoại lệ `SocketException`).
```cpp
TcpSocket sock;
try {
    sock.connect("127.0.0.1", 80);
    sock.send("GET / HTTP/1.1\r\nHost: 127.0.0.1\r\n\r\n");
    char buf[1024];
    int n;
    while ((n = sock.recv(buf, sizeof(buf) - 1)) > 0) {
        buf[n] = '\0';
        cout << buf;
    }
    sock.close();
} catch (SocketException& e) {
    cerr << "Loi: " << e.what() << endl;
}
```

#### Dạng 6: Viết hàm xử lý phiên trên Server (`startNewSession`) và Đa luồng (`std::thread`)
*Đề mẫu:* Viết vòng lặp nhận từng dòng lệnh của một phiên cho đến khi Client đóng kết nối hoặc gửi `"QUIT"`.
```cpp
void MyServer::startNewSession(TcpSocket slave) {
    char buf[256];
    try {
        while (true) {
            int n = slave.recvLine(buf, sizeof(buf));
            if (n <= 0) break; // Client dong ket noi
            // Xu ly lenh trong buf va gui phan hoi qua slave.send(...)
        }
    } catch (SocketException& e) {
        cerr << e.what() << endl;
    }
    slave.close();
}
```
