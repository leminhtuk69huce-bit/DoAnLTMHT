# TÀI LIỆU ÔN THI CUỐI KỲ — LẬP TRÌNH HỆ THỐNG MẠNG
*(Bám sát 100% nội dung Thầy khoanh vùng trên bảng và ghi chú ôn tập — đặc biệt phần Tự luận > 3 điểm)*

---

## CHUYÊN ĐỀ 1. KIẾN TRÚC INTERNET, OSI – TCP/IP & MÔ HÌNH CLIENT–SERVER

### 1.1. So sánh Mô hình OSI (7 tầng) và TCP/IP (4 tầng) — *Học kỹ*
| OSI (7 tầng) | TCP/IP (4 tầng) | Chức năng & Giao thức / Thiết bị tiêu biểu |
|---|---|---|
| 7. Application | **4. Application** *(Ứng dụng)* | Cung cấp dịch vụ mạng cho người dùng: **HTTP, FTP, SMTP, POP3, DNS, Telnet** *(Phạm vi môn LTHTM)* |
| 6. Presentation | *(gộp vào Application)* | Mã hóa, nén, biểu diễn dữ liệu |
| 5. Session | *(gộp vào Application)* | Thiết lập, quản lý, kết thúc phiên |
| 4. Transport | **3. Transport** *(Giao vận)* | Truyền dữ liệu giữa các tiến trình: **TCP** (tin cậy, có kết nối) & **UDP** (nhanh, không kết nối) |
| 3. Network | **2. Internet** *(Mạng)* | Định tuyến gói tin từ nguồn tới đích qua **IP**, **Router** |
| 2. Data Link | **1. Network Interface** *(Truy nhập mạng)* | Truyền khung dữ liệu giữa 2 nút kề nhau: Ethernet, WiFi 802.11, **Switch** |
| 1. Physical | *(gộp vào Network Interface)* | Truyền bit (0/1) trên cáp đồng, cáp quang, sóng |

### 1.2. Internet gồm những gì?
1. **Biên mạng (Edge):**
   * Các thiết bị cuối (*end system / host*): PC, Laptop, Server, Smartphone, thiết bị IoT — nơi chạy các ứng dụng mạng.
   * Mạng truy nhập (*Access Network*): mạng LAN có dây (qua **Switch**) và WiFi 802.11 (qua **Access Point**).
2. **Lõi mạng (Core):**
   * Là mạng lưới các **Router** kết nối với nhau, truyền dữ liệu theo nguyên lý **Chuyển mạch gói (Packet Switching)**:
     * Dữ liệu được cắt thành các gói tin (*packet*).
     * **Store-and-Forward:** Router phải nhận đủ cả gói $L$ bit rồi mới chuyển tiếp sang đường truyền kế tiếp tốc độ $R$ bps.
     * Độ trễ truyền 1 chặng: $\frac{L}{R}$. Qua $N$ chặng (tức $N-1$ router) $\Rightarrow \text{Delay} = N \cdot \frac{L}{R}$.
     * **Dồn kênh thống kê:** Chia sẻ băng thông theo nhu cầu, dùng hàng đợi (có thể gây trễ hàng đợi hoặc mất gói khi tắc nghẽn).
3. **Hệ thống nhà cung cấp dịch vụ (ISP toàn cầu & ISP địa phương):**
   * **ISP địa phương (Access ISP / Regional ISP):** Nối các mạng gia đình, trường học, công ty lên mạng vùng.
   * **ISP toàn cầu (Tier-1 ISP):** Các nhà mạng xương sống phủ toàn cầu, nối trực tiếp với nhau (peering) hoặc qua điểm trung chuyển **IXP (Internet Exchange Point)**.

```mermaid
flowchart LR
    H1["Máy trạm A"] --> AI1["Access ISP"] --> RI1["Regional ISP"] --> T1["Tier-1 ISP (Toàn cầu)"]
    T1 <-->|"IXP (Điểm trung chuyển)"| T2["Tier-1 ISP (Toàn cầu)"]
    T2 --> RI2["Regional ISP"] --> AI2["Access ISP"] --> H2["Máy chủ B"]
```

### 1.3. Mô hình Client–Server — *Học kỹ*
* **Tiến trình Server:** Luôn chạy ở trạng thái "sẵn sàng" chờ phục vụ; có **địa chỉ IP tĩnh và số cổng (Port) xác định**; phục vụ nhiều Client cùng lúc nên cần máy cấu hình mạnh.
* **Tiến trình Client:** Chủ động khởi tạo kết nối và gửi yêu cầu khi cần; chỉ nối tới 1 hoặc vài Server; có thể dùng **IP động** và cổng tạm do hệ điều hành cấp.
* **Địa chỉ của một tiến trình trên mạng:** `Địa chỉ IP + Số hiệu cổng (Port)`.

---

## CHUYÊN ĐỀ 2. BÀI TẬP GIAO THỨC TẦNG ỨNG DỤNG (HTTP, SMTP, POP3)

### 2.1. Giao thức HTTP (Web — Cổng `80`, chạy trên TCP)
* **Tính phi trạng thái (Stateless):** Server **không lưu** trạng thái/lịch sử của các phiên làm việc trước đó của Client.
* **2 chế độ kết nối (liên quan bài tập RTT):**
  * **RTT (Round-Trip Time):** Thời gian để một gói tin nhỏ đi từ Client tới Server rồi quay lại Client.
  * **Nonpersistent HTTP (HTTP/1.0 mặc định):** Mỗi kết nối TCP chỉ tải **1 đối tượng**.
    * 1 đối tượng tốn: $1\text{ RTT}$ (mở TCP) $+ 1\text{ RTT}$ (gửi request & nhận response) $+ t_{\text{truyền file}} = 2\text{RTT} + t_{\text{file}}$.
  * **Persistent HTTP (HTTP/1.1 mặc định, `Connection: keep-alive`):** Giữ nguyên 1 kết nối TCP để tải nhiều đối tượng liên tiếp $\Rightarrow$ chỉ tốn $1\text{ RTT}$ mở TCP ban đầu.

```mermaid
sequenceDiagram
    participant C as Trình duyệt (Client)
    participant S as Web Server (Port 80)
    Note over C,S: Nonpersistent (mỗi file mở 1 TCP = 2 RTT)
    C->>S: TCP Handshake (1 RTT)
    C->>S: GET index.html
    S-->>C: index.html (1 RTT)
    C->>S: TCP Handshake mới cho pic1.jpg (1 RTT)
    C->>S: GET pic1.jpg
    S-->>C: pic1.jpg (1 RTT + t_ảnh)
    Note over C,S: Persistent (dùng chung 1 TCP)
    C->>S: TCP Handshake (1 RTT)
    C->>S: GET index.html
    S-->>C: index.html
    C->>S: GET pic1.jpg .. pic5.jpg
    S-->>C: 5 ảnh liên tiếp
```

#### Bài tập tính thời gian phản hồi RTT (Chắc chắn phải biết làm)
> **Đề mẫu:** Một trang Web `index.html` có kích thước nhỏ (thời gian truyền $\approx 0$) và chứa tham chiếu đến **$5$ bức ảnh JPEG** trên cùng Server. Thời gian truyền mỗi ảnh là $t_{\text{ảnh}}$, thời gian khứ hồi là $\text{RTT}$. Tính tổng thời gian tải xong trang Web (gồm `index.html` + 5 ảnh) trong các trường hợp:
> 1. **Nonpersistent HTTP (mở tuần tự từng kết nối):**
>    * Tải `index.html`: $2\text{RTT}$
>    * Tải 5 ảnh tuần tự: $5 \times (2\text{RTT} + t_{\text{ảnh}})$
>    * **Tổng = $12\text{RTT} + 5\,t_{\text{ảnh}}$**
> 2. **Nonpersistent HTTP (trình duyệt mở 5 kết nối TCP song song để tải 5 ảnh):**
>    * Tải `index.html`: $2\text{RTT}$
>    * Tải 5 ảnh song song cùng lúc: $2\text{RTT} + t_{\text{ảnh}}$
>    * **Tổng = $4\text{RTT} + t_{\text{ảnh}}$**
> 3. **Persistent HTTP (không pipelining — gửi từng ảnh một trên cùng 1 kết nối):**
>    * Mở TCP + tải `index.html`: $2\text{RTT}$
>    * Tải lần lượt 5 ảnh (không cần mở lại TCP): $5 \times (\text{RTT} + t_{\text{ảnh}})$
>    * **Tổng = $7\text{RTT} + 5\,t_{\text{ảnh}}$**
> 4. **Persistent HTTP (có pipelining — gửi liên tiếp 5 request cùng lúc):**
>    * Mở TCP + tải `index.html`: $2\text{RTT}$
>    * Gửi 1 lượt 5 request và nhận 5 ảnh: $1\text{RTT} + 5\,t_{\text{ảnh}}$
>    * **Tổng = $3\text{RTT} + 5\,t_{\text{ảnh}}$**

*(Lưu ý: Nếu đề chỉ hỏi thời gian tải 5 ảnh khi đã có HTML thì trừ đi $2\text{RTT}$ của `index.html`)*

---

### 2.2. Giao thức SMTP (Gửi thư — Cổng `25`, chạy trên TCP, Stateful)
* **Kiến trúc Mail Server:**
  * **Hòm thư người dùng (Mailbox):** Lưu thư đến của từng tài khoản.
  * **Hàng đợi máy chủ mail (Message Queue):** Lưu thư đang chờ gửi đi sang Mail Server khác (nếu gửi lỗi sẽ thử lại theo chu kỳ).

```mermaid
flowchart LR
    C1["User Agent<br/>(Người gửi)"] -->|"SMTP (Port 25)"| MS1[("Mail Server Gửi<br/>Message Queue")]
    MS1 -->|"SMTP (Port 25)"| MS2[("Mail Server Nhận<br/>Mailbox người dùng")]
    MS2 -->|"POP3 (Port 110)"| C2["User Agent<br/>(Người nhận)"]
```
* **Quy tắc phiên SMTP chuẩn:**
  * Lệnh Client: `HELO <tên>`, `MAIL FROM:<email_gửi>`, `RCPT TO:<email_nhận>`, `DATA`, nội dung thư kết thúc bằng **một dòng chỉ có dấu chấm** (`\r\n.\r\n`), `QUIT`.
  * Mã Server: `220` (Sẵn sàng), `250` (Thành công / OK), `354` (Bắt đầu nhập nội dung sau `DATA`), `221` (Đóng kết nối).

#### Dạng bài tập: Cho phiên SMTP bị xóa đi vài dòng, phải viết lại cho đúng!
> **Đề luyện tập 1 (Điền vào chỗ `...`):**
> ```text
> S: 220 huce.edu.vn ESMTP Ready
> C: (1) _________________________
> S: 250 Hello sinhvien
> C: MAIL FROM:<an@ktht.net>
> S: (2) _________________________
> C: (3) _________________________
> S: 250 bao@huce.edu.vn... Recipient OK
> C: DATA
> S: (4) _________________________
> C: Chao Bao, mai thi cuoi ky nhe!
> C: (5) _________________________
> S: 250 Message accepted for delivery
> C: (6) _________________________
> S: (7) _________________________
> ```
> **Đáp án chuẩn:**
> * `(1)` `HELO sinhvien`
> * `(2)` `250 an@ktht.net... Sender OK`
> * `(3)` `RCPT TO:<bao@huce.edu.vn>`
> * `(4)` `354 Enter mail, end with "." on a line by itself`
> * `(5)` `.` *(hoặc `\r\n.\r\n`)*
> * `(6)` `QUIT`
> * `(7)` `221 huce.edu.vn closing connection`

---

### 2.3. Giao thức POP3 (Tải thư — Cổng `110`, chạy trên TCP)
* **3 pha của một phiên POP3:**
  1. **Authentication (Xác thực):** `USER <tên>` $\to$ `PASS <mật khẩu>`.
  2. **Transaction (Giao dịch):** `STAT` (xem số thư + tổng byte), `LIST` (liệt kê STT và kích thước từng thư), `RETR <số>` (tải thư), `DELE <số>` (đánh dấu xóa), `RSET` (hủy đánh dấu xóa).
  3. **Update (Cập nhật):** `QUIT` — lúc này Server mới **xóa thật** các thư đã đánh dấu `DELE`.
* **Mã phản hồi POP3 chỉ có 2 dạng:** **`+OK`** (thành công) và **`-ERR`** (lỗi).
* **Ví dụ phiên POP3 chuẩn:**
  ```text
  S: +OK POP3 server ready
  C: USER bao456              -> S: +OK
  C: PASS happy               -> S: +OK successfully logged
  C: LIST                     -> S: +OK / 1 498 / 2 912 / .
  C: RETR 1                   -> S: +OK <noi dung thu 1> \r\n.\r\n
  C: DELE 1                   -> S: +OK email 1 marked
  C: QUIT                     -> S: +OK Goodbye
  ```

---

## CHUYÊN ĐỀ 3. WINSOCK API & SƠ ĐỒ CLIENT–SERVER *(Thuộc lòng)*

### 3.1. Chuyển đổi Byte Order: `htons()` và `ntohs()`
* Các máy tính khác nhau lưu số nguyên nhiều byte theo thứ tự khác nhau (Little-Endian vs Big-Endian), nên chuẩn mạng quy định dùng chung **Network Byte Order (Big-Endian)**.
* **`htons(hostshort)`** (*Host to Network Short*): Chuyển số cổng 16-bit từ máy sang dạng mạng **trước khi** gán vào `sockaddr_in.sin_port` để gửi/bind.
* **`ntohs(netshort)`** (*Network to Host Short*): Chuyển số cổng 16-bit từ dạng mạng về dạng máy **sau khi** nhận.

### 3.2. Các hàm Socket API cốt lõi
| Hàm | Chức năng | Phía dùng |
|---|---|---|
| `socket(AF_INET, SOCK_STREAM, 0)` | Tạo socket TCP mới, trả về descriptor | Cả Client & Server |
| `connect(s, &addr, len)` | Thiết lập kết nối TCP tới Server (`host`, `port`) | **Chỉ Client** |
| `bind(s, &addr, len)` | Gắn địa chỉ IP và cổng cố định cho Master socket | **Chỉ Server** |
| `listen(s, backlog)` | Đưa Master socket vào trạng thái lắng nghe | **Chỉ Server** |
| `accept(s, &addr, &len)` | Chấp nhận kết nối từ Client, trả về **Slave socket** | **Chỉ Server** |
| `send(s, buf, len, 0)` | Gửi dữ liệu qua socket đã kết nối | Cả Client & Server |
| `recv(s, buf, len, 0)` | Nhận dữ liệu từ socket (trả `0` nếu bên kia đóng, `-1` nếu lỗi) | Cả Client & Server |
| `closesocket(s)` | Đóng kết nối và giải phóng socket | Cả Client & Server |

### 3.3. Sơ đồ trình tự gọi hàm Client–Server *(Học thuộc lòng)*

```mermaid
sequenceDiagram
    participant SV as SERVER (Master & Slave)
    participant CL as CLIENT
    Note over SV: 1. socket()<br/>2. bind(IP, port)<br/>3. listen()
    Note over CL: 1. socket()
    CL->>SV: 2. connect(IP_Server, port)  <-->  4. accept() tạo Slave socket
    loop Trao đổi dữ liệu
        CL->>SV: 3. send(yêu cầu)  -->  5. recv() nhận yêu cầu
        SV->>CL: 6. send(phản hồi) -->  4. recv() nhận phản hồi
    end
    Note over CL: 5. closesocket()
    Note over SV: 7. closesocket(slave)<br/>quay lại accept()
```

---

## CHUYÊN ĐỀ 4. KIẾN TRÚC TOÀN BỘ FRAMEWORK THẦY PHONG *(Theo sơ đồ bảng)*

### 4.1. Sơ đồ Class toàn hệ thống Thầy vẽ trên bảng
```mermaid
classDiagram
    class CmdLineInterface {
        #initCmd()
        +addCmd(name, func)
        +run()
    }
    class MyClientCLI
    class MyServerCLI
    CmdLineInterface <|-- MyClientCLI
    CmdLineInterface <|-- MyServerCLI

    class Socket {
        +startUp()
        +cleanUp()
        +close()
    }
    class TcpSocket {
        +connect()
        +send()
        +recv()
        +recvLine()
    }
    class TcpServerSocket {
        +setListen()
        +accept()
    }
    Socket <|-- TcpSocket
    Socket <|-- TcpServerSocket

    class TcpClient {
        #TcpSocket localsocket
        +open()
        +close()
        +sendStringRequest()
        +recvDataBuffer()
    }
    class MyClient
    TcpClient <|-- MyClient
    TcpClient o-- TcpSocket
    MyClientCLI o-- MyClient

    class TCPServer {
        #TcpServerSocket master
        +start()
        +stop()
        +run()
        #startNewSession(slave)
    }
    class MyServer
    class Session {
        #TcpSocket slave
        +isQuit()
    }
    class MySession
    class ServerConfig
    class Account
    TCPServer <|-- MyServer
    Session <|-- MySession
    TCPServer o-- TcpServerSocket
    TCPServer --> TcpSocket
    TCPServer --> Session
    TCPServer o-- ServerConfig
    ServerConfig o-- Account
    MyServerCLI o-- MyServer
```

### 4.2. Hai lưu đồ `startNewSession` Thầy vẽ trên bảng (Ảnh 2 & Ảnh 5)

```mermaid
flowchart LR
    subgraph M1["Mô hình 1: Phiên lặp giữ kết nối (Ảnh 2)"]
        A1(["StartNewSession"]) --> A2[/"Nhận Slave socket"/] --> A3{"isConnected?"}
        A3 -->|"Đúng"| A4["send / recv"] --> A3
        A3 -->|"Sai"| A5(["quit"])
    end
    subgraph M2["Mô hình 2: Phiên hỏi-đáp 1 lần (Ảnh 5)"]
        B1(["StartNewSession"]) --> B2[/"Nhận Slave socket"/] --> B3["recv()"] --> B4["Xử lý yêu cầu"] --> B5["send()"] --> B6(["quit"])
    end
```

```cpp
// Code chuẩn Mô hình 1 (EchoTcpServer — giữ kết nối cho tới khi Client đóng):
void EchoTcpServer::startNewSession(TcpSocket slave) {
    char buf[256];
    try {
        while (true) {
            int n = slave.recv(buf, sizeof(buf));
            if (n <= 0) break;       // Client đóng hoặc lỗi -> thoát
            slave.send(buf, n);      // Gửi trả lại đúng dữ liệu vừa nhận
        }
    } catch (SocketException& e) {
        cerr << e.what() << endl;
    }
    slave.close();
}
```

---

## CHUYÊN ĐỀ 5. TỰ LUẬN CODE (> 3 ĐIỂM) — CLI HƯỚNG ĐỐI TƯỢNG & `EchoTcpClient`

### 5.1. Cách triển khai CLI hướng đối tượng (`CmdLineInterface`)
* **Nguyên lý hoạt động của `run()`:** Vòng lặp `while (bRunning)`:
  1. `showCmdPrompt()` (in dấu nhắc, vd `Echo>`).
  2. `readCmd(cmd)` (đọc dòng lệnh từ bàn phím).
  3. `parseCmd(cmd, cmd_argv, cmd_argc)` (tách từ vào `cmd_argv[]`, `cmd_argv[0]` là tên lệnh).
  4. `doCmd(...)` gọi con trỏ hàm đã đăng ký trong `addCmd(...)` qua macro `CLI_CAST`.

```mermaid
flowchart LR
    A(["run()"]) --> B["showCmdPrompt()<br/>in dấu nhắc"] --> C["readCmd()<br/>đọc phím"] --> D["parseCmd()<br/>tách cmd_argv, cmd_argc"] --> E["doCmd()<br/>gọi hàm qua CLI_CAST"] --> B
```
* **Lệnh `addCmd` ở Client gửi lên / Đăng ký lệnh mới:**
  1. Khai báo hàm thành phần `void doTenLenh(string cmd_argv[], int cmd_argc);` trong lớp `...CLI`.
  2. Trong `initCmd()`, đăng ký bằng:
     ```cpp
     addCmd("tenlenh", CLI_CAST(&MyCLI::doTenLenh));
     ```
  3. Viết thân hàm `doTenLenh` kiểm tra `cmd_argc` và gọi phương thức của đối tượng `client` (ví dụ `client.echo(...)`).

### 5.2. Code mẫu chuẩn `EchoTcpClient` & `EchoCLI` *(Phải thuộc cách viết)*

#### A. Lớp `EchoTcpClient` kế thừa `TcpClient`
```cpp
// echotcpclient.h
#include "tcpclient.h"

class EchoTcpClient : public TcpClient {
private:
    string myMsg = "Hello Echo Client";
public:
    EchoTcpClient() : TcpClient() {}
    string echo(const string& message);
    string echo() { return echo(myMsg); }
};

// echotcpclient.cpp
string EchoTcpClient::echo(const string& message) {
    this->sendStringRequest(message);               // Gửi bản tin
    char buffer[256];
    int bytes = this->recvDataBuffer(buffer, 255);  // Chừa 1 byte cho '\0'
    if (bytes > 0) {
        buffer[bytes] = '\0';
    } else {
        buffer[0] = '\0';
    }
    return string(buffer);
}
```

#### B. Lớp `EchoCLI` kế thừa `CmdLineInterface` + Thêm lệnh bằng `addCmd`
```cpp
// echocli.h
#include "cli.h"
#include "echotcpclient.h"

class EchoCLI : public CmdLineInterface {
private:
    EchoTcpClient client;
public:
    EchoCLI() : CmdLineInterface("Echo> ") { initCmd(); }
protected:
    void initCmd() override {
        addCmd("open",  CLI_CAST(&EchoCLI::doOpen));
        addCmd("echo",  CLI_CAST(&EchoCLI::doEcho));
        addCmd("close", CLI_CAST(&EchoCLI::doClose));
        addCmd("help",  CLI_CAST(&EchoCLI::doHelp));
    }
private:
    void doOpen(string cmd_argv[], int cmd_argc);
    void doEcho(string cmd_argv[], int cmd_argc);
    void doClose(string cmd_argv[], int cmd_argc);
    void doHelp(string cmd_argv[], int cmd_argc);
};
```

```cpp
// Cài đặt xử lý open & echo
void EchoCLI::doOpen(string cmd_argv[], int cmd_argc) {
    if (cmd_argc != 3) {
        cerr << "Cu phap: open <hostname> <port>\n";
        return;
    }
    if (client.isConnected()) {
        cout << "Da ket noi roi!\n";
        return;
    }
    if (client.open(cmd_argv[1], (unsigned short)atoi(cmd_argv[2].c_str())))
        cout << "Connected.\n";
}

void EchoCLI::doEcho(string cmd_argv[], int cmd_argc) {
    if (!client.isConnected()) {
        cout << "Not connected\n";
        return;
    }
    if (cmd_argc == 2) {
        cout << "Server response: " << client.echo(cmd_argv[1]) << endl;
    } else if (cmd_argc == 1) {
        cout << "Message: ";
        string msg;
        getline(cin, msg);
        cout << "Server response: " << client.echo(msg) << endl;
    } else {
        cerr << "Cu phap: echo [msg]\n";
    }
}
```

#### C. Hàm `main()` chuẩn chạy chương trình Client
```cpp
int main() {
    Socket::startUp();
    EchoCLI cli;
    cli.run();
    Socket::cleanUp();
    return 0;
}
```

---

## CHUYÊN ĐỀ 6. ĐỀ THI THỬ CUỐI KỲ (TỰ LUYỆN CÓ ĐÁP ÁN)

### Phần I. Câu hỏi lý thuyết & bài tập ngắn
1. **Lõi Internet sử dụng thiết bị gì và kỹ thuật chuyển mạch nào?**
   * *Đáp án:* **Router** và **Chuyển mạch gói (Packet Switching)** theo nguyên lý Store-and-Forward.
2. **Nếu một trang Web có 1 file HTML + 3 ảnh, tổng thời gian tải bằng Nonpersistent HTTP (tuần tự) là bao nhiêu RTT (bỏ qua $t_{\text{file}}$)?**
   * *Đáp án:* $(1 + 3) \times 2\text{RTT} = \mathbf{8\text{RTT}}$. *(Nếu dùng Persistent HTTP không pipeline: $2 + 3 = 5\text{RTT}$; có pipeline: $2 + 1 = 3\text{RTT}$)*.
3. **Điền 3 dòng bị thiếu trong phiên SMTP sau:**
   ```text
   S: 220 mail.huce.edu.vn Ready
   C: HELO An
   S: 250 Hello An
   C: (1) _______________
   S: 250 Sender OK
   C: RCPT TO:<binh@huce.edu.vn>
   S: 250 Recipient OK
   C: (2) _______________
   S: 354 Start mail input; end with <CRLF>.<CRLF>
   C: Xin chao Binh
   C: (3) _______________
   S: 250 OK
   ```
   * *Đáp án:* `(1) MAIL FROM:<an@huce.edu.vn>`, `(2) DATA`, `(3) .` (hoặc `\r\n.\r\n`).
4. **Trong POP3, lệnh nào đánh dấu xóa thư và lệnh nào xóa thư thật sự?**
   * *Đáp án:* `DELE <id>` chỉ đánh dấu xóa; **`QUIT`** (pha Update) mới xóa thật.
5. **Viết đúng thứ tự các hàm Socket API bên Server TCP:**
   * *Đáp án:* `socket()` $\to$ `bind()` $\to$ `listen()` $\to$ `accept()` $\to$ `recv()` / `send()` $\to$ `closesocket(slave)`.
6. **Vì sao phải dùng `htons(port)` trước khi gán vào `sin_port`?**
   * *Đáp án:* Để đổi số nguyên 16-bit từ định dạng bộ nhớ máy (*Host Byte Order*) sang chuẩn mạng (*Network Byte Order — Big-Endian*).

### Phần II. Tự luận lập trình (> 3 điểm)
> **Đề tự luận mẫu:** Sử dụng bộ thư viện `CmdLineInterface` và `TcpClient` của môn học:
> 1. Khai báo lớp `EchoTcpClient` kế thừa `TcpClient` và viết phương thức `string echo(const string& msg)` gửi thông điệp lên Server và nhận phản hồi (tối đa 255 ký tự).
> 2. Khai báo lớp `EchoCLI` kế thừa `CmdLineInterface`, đăng ký thêm lệnh `"ping"` bằng `addCmd` sao cho khi người dùng gõ `ping`, Client gửi chuỗi `"PING\r\n"` lên Server và in kết quả trả về (nếu chưa kết nối thì báo `"Chua ket noi"`).
>
> **Đáp án gợi ý:**
> * Câu 1: Xem mục 5.2.A ở trên.
> * Câu 2:
>   * Trong `EchoCLI` khai báo `void doPing(string cmd_argv[], int cmd_argc);`
>   * Trong `initCmd()` thêm: `addCmd("ping", CLI_CAST(&EchoCLI::doPing));`
>   * Cài đặt:
>     ```cpp
>     void EchoCLI::doPing(string cmd_argv[], int cmd_argc) {
>         if (!client.isConnected()) {
>             cout << "Chua ket noi" << endl;
>             return;
>         }
>         cout << "Phan hoi: " << client.echo("PING\r\n") << endl;
>     }
>     ```
