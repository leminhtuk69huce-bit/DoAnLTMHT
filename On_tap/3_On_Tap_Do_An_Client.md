# Cách hoạt động của FTP Client (bằng hình)

> [!NOTE]
> * **Phạm vi lệnh cần học:** **`login`, `mget`, `help`, `quit`** *(đã xóa lệnh `ip` khỏi code; không học `list` và `get` làm lệnh riêng — chỉ học `listFiles()` và `downloadFile()` như các bước chạy bên trong `mget`)*.
> * **Quy tắc Thầy chấm:** Không hỏi ruột thư viện của Thầy, **chỉ hỏi dùng cái nào từ thư viện Thầy**. Lưu ý khi bảo vệ chính thức Thầy **cấm comment (`//`)** trong code (hiện tại tạm giữ lại để bạn đọc học).

---

## 1. Ai gọi ai?

```mermaid
flowchart TD
    U["Người dùng gõ lệnh<br/>ftp_client&gt; mget docs"] --> CLI
    subgraph APP["Code của bạn"]
        CLI["FTPClientCLI<br/>(kế thừa CmdLineInterface của Thầy)<br/>Nhận lệnh, tách tham số"]
        FC["FTPClient<br/>(kế thừa TcpClient của Thầy)<br/>Nói chuyện giao thức FTP"]
    end
    subgraph LIB["Thư viện của Thầy (chỉ nhớ dùng hàm nào)"]
        TC["TcpClient<br/>open / close / isConnected<br/>sendStringRequest / recvGetLine"]
        TS["TcpSocket<br/>connect / recv / close"]
        SK["Socket<br/>startUp / cleanUp"]
    end
    CLI -->|"có thành viên: FTPClient client"| FC
    FC -->|"kế thừa"| TC
    TC -->|"chứa socket"| TS
    TS -->|"kế thừa"| SK
    FC -->|"Mạng TCP"| SV[("FTP Server<br/>cổng 21")]
```

**Nhớ nhanh:** `FTPClientCLI` = "lễ tân" nghe khách gõ lệnh. `FTPClient` = "nhân viên" làm việc thật với Server.

### Các file trong `ftp_v5/FTPClient/`

```mermaid
flowchart LR
    subgraph MINE["Code bạn viết"]
        M["ClientMain.cpp<br/>hàm main()"]
        H1["ftpclientcli.h / .cpp<br/>lớp FTPClientCLI"]
        H2["FTPClient.h / .cpp<br/>lớp FTPClient"]
    end
    subgraph THAY["Code của Thầy"]
        F1["cli.h / .cpp"]
        F2["tcpclient.h / .cpp"]
        F3["tcpsocket.h / .cpp"]
        F4["socket.h / .cpp"]
    end
    M --> H1
    H1 --> F1
    H1 --> H2
    H2 --> F2 --> F3 --> F4
    DL[("client_downloads/")]
    H2 -.ghi file.-> DL
```

---

## 2. Khởi động chương trình

```mermaid
flowchart LR
    A["main()"] --> B["Socket::startUp()<br/>nạp Winsock"]
    B --> C["FTPClientCLI cli;<br/>in banner + initCmd()"]
    C --> D["cli.run()<br/>vòng lặp: in prompt,<br/>đọc lệnh, gọi hàm"]
    D -->|"gõ quit"| E["hủy cli<br/>→ Socket::cleanUp()"]
```

| Lệnh gõ | Ai xử lý | Gọi tiếp |
|---|---|---|
| `login` | `FTPClientCLI::doLogin` | `FTPClient::login` |
| `mget` | `FTPClientCLI::doMGet` | `FTPClient::bulkDownload` |
| `help` | `FTPClientCLI::doHelp` | chỉ in chữ |
| `quit` | lớp cha `CmdLineInterface::doQuit` | hàm hủy `~FTPClient` → `quitSession` |

`initCmd()` đăng ký bằng `addCmd("tên", CLI_CAST(&FTPClientCLI::doXxx))`. `quit` **không** cần đăng ký vì lớp cha có sẵn.

---

## 3. Hai kênh kết nối của FTP

```mermaid
flowchart LR
    subgraph CL["CLIENT"]
        LS["socket chính<br/>(kênh điều khiển)"]
        DS["dataSocket<br/>(kênh dữ liệu)"]
    end
    subgraph SV["SERVER"]
        P21["Cổng 21<br/>nhận lệnh"]
        PD["Cổng động 20000-25000<br/>truyền dữ liệu"]
    end
    LS <-->|"USER, PASS, PASV, LIST, RETR, QUIT<br/>+ mã 220, 230, 227, 150, 226"| P21
    DS <-->|"danh sách file / byte của file"| PD
```

* **Kênh điều khiển:** mở 1 lần lúc `login`, giữ suốt phiên.
* **Kênh dữ liệu:** mở mới mỗi lần cần lấy danh sách hoặc tải 1 file, xong thì đóng.

---

## 4. Lệnh `login`

**Cú pháp:** `login <ip> <user> <pass> [port]`, ví dụ `login 127.0.0.1 admin admin123`.

**Bước 1 — `doLogin` kiểm tra tham số:**

```mermaid
flowchart TD
    A["doLogin(cmd_argv, cmd_argc)"] --> B{"cmd_argc < 4?"}
    B -->|"Có"| X["In hướng dẫn cú pháp, return"]
    B -->|"Không"| C["host = argv[1], user = argv[2], pass = argv[3]<br/>port = 21"]
    C --> D{"cmd_argc >= 5?"}
    D -->|"Có"| E["port = atoi(argv[4])"]
    D -->|"Không"| F
    E --> F["client.login(host, port, user, pass)"]
```

**Bước 2 — `FTPClient::login` nói chuyện với Server:**

```mermaid
sequenceDiagram
    participant FC as FTPClient
    participant SV as Server (cổng 21)
    FC->>FC: quitSession() (đóng phiên cũ nếu có)
    FC->>SV: open(host, port) - kết nối TCP
    SV-->>FC: 220 Welcome
    FC->>SV: USER admin
    SV-->>FC: 331 Need password
    FC->>SV: PASS admin123
    alt Đúng mật khẩu
        SV-->>FC: 230 Logged in
        FC->>FC: isAuthed = true, currentUser = admin
    else Sai mật khẩu
        SV-->>FC: 530 Invalid credentials
        FC->>FC: isAuthed = false, close()
    end
```

Mọi lệnh gửi đi đều qua `sendCommand(cmd, resp)`: gửi `cmd + "\r\n"` rồi đọc 1 dòng phản hồi bằng `readResponse()`.

---

## 5. Hàm lõi `openDataConnection` (PASV)

`mget` cần hàm này để mở kênh dữ liệu.

```mermaid
sequenceDiagram
    participant FC as FTPClient
    participant SV as Server
    FC->>SV: PASV
    Note over SV: Mở cổng động, ví dụ 20000
    SV-->>FC: 227 Entering Passive Mode (127,0,0,1,78,32)
    Note over FC: Lấy 6 số trong ngoặc<br/>IP = 127.0.0.1<br/>Port = 78 x 256 + 32 = 20000
    FC->>SV: dataSocket.connect(127.0.0.1, 20000)
```

Công thức: `port = p1 × 256 + p2`.

---

## 6. Lệnh `mget` (trọng tâm Đề tài 13)

**Cú pháp:** `mget docs`. `doMGet` chỉ lấy tên thư mục rồi gọi `client.bulkDownload(folder)`.

### 6.1 Tổng thể `bulkDownload`

```mermaid
flowchart TD
    A["bulkDownload(docs)"] --> B["Bước 1: listFiles(docs)<br/>nhận: file1.txt, file2.txt, file3.txt, sub/"]
    B --> B1{"Danh sách rỗng?"}
    B1 -->|"Có"| X1["Báo không có file, return"]
    B1 -->|"Không"| C["Bước 2: Lọc bỏ mục kết thúc bằng /<br/>còn: file1, file2, file3"]
    C --> D["Bước 3: lặp i = 0 .. tổng-1"]
    D --> F["In: [i+1/tổng] Dang tai ..."]
    F --> G["downloadFile(docs/file_i)"]
    G --> H{"Thành công?"}
    H -->|"Có"| I["successCount++"]
    H -->|"Không"| J["bỏ qua, tải file tiếp"]
    I --> K{"Còn file?"}
    J --> K
    K -->|"Còn"| F
    K -->|"Hết"| L["Bước 4: In kết quả successCount / tổng"]
```

### 6.2 Bên trong bước 1 — `listFiles()` lấy danh sách

```mermaid
sequenceDiagram
    participant FC as FTPClient
    participant C as Kênh điều khiển
    participant D as Kênh dữ liệu
    FC->>FC: kiểm tra isAuthed
    FC->>C: PASV → mở dataSocket
    FC->>C: LIST docs
    C-->>FC: 150 Here comes the listing
    D-->>FC: file1.txt, file2.txt, file3.txt
    Note over FC: recv() lặp đến khi trả về 0
    FC->>D: close()
    C-->>FC: 226 Directory send OK
    FC->>FC: tách từng dòng → vector
```

### 6.3 Bên trong bước 3 — `downloadFile()` tải 1 file

```mermaid
flowchart TD
    A["downloadFile(docs/file1.txt)"] --> C["openDataConnection (PASV)"]
    C --> D["Gửi RETR docs/file1.txt"]
    D --> E{"Phản hồi bắt đầu bằng 150?"}
    E -->|"Không (550)"| X["Đóng dataSocket, false"]
    E -->|"Có"| F["Lấy tên sau dấu / cuối: file1.txt<br/>mở client_downloads/file1.txt (binary)"]
    F --> G["Lặp: recv 4096 byte → ghi file"]
    G --> H["Đóng file, đóng dataSocket"]
    H --> I{"Phản hồi 226?"}
    I -->|"Có"| OK["In số byte, true"]
    I -->|"Không"| X
```

### 6.4 Cả `mget docs` nhìn theo thời gian

```mermaid
sequenceDiagram
    participant FC as FTPClient
    participant SV as Server
    FC->>SV: PASV + LIST docs
    SV-->>FC: file1.txt, file2.txt, file3.txt
    loop Mỗi file
        FC->>SV: PASV
        SV-->>FC: 227 (cổng mới)
        FC->>SV: RETR docs/file_i
        SV-->>FC: 150 → dữ liệu file → 226
    end
```

Màn hình thực tế:

```
[*] Phat hien 3 tap tin can tai ve.
[1/3] Dang tai: file1.txt...
[2/3] Dang tai: file2.txt...
[3/3] Dang tai: file3.txt...
Ket qua: 3/3 file tai ve thanh cong.
```

**Câu trả lời Thầy:** FTP không có lệnh tải cả thư mục. `mget` tự động hóa: **1 lần `LIST`**, rồi **lặp `RETR`** từng file, mỗi file một kênh dữ liệu PASV mới. File lỗi thì bỏ qua và đếm kết quả.

---

## 7. Lệnh `help`

```mermaid
flowchart LR
    A["gõ help"] --> B["doHelp()"] --> C["cout in bảng hướng dẫn các lệnh"]
```

Chỉ in chữ, không gửi gì lên mạng.

---

## 8. Lệnh `quit`

```mermaid
sequenceDiagram
    participant U as Người dùng
    participant CLI as CmdLineInterface (lớp cha của Thầy)
    participant M as main()
    participant FC as FTPClient
    participant SV as Server
    U->>CLI: quit
    CLI->>CLI: doQuit(): bRunning = false
    CLI-->>M: run() kết thúc
    M->>M: đối tượng cli hết phạm vi, C++ tự hủy
    Note over M,FC: ~FTPClientCLI() rồi tới ~FTPClient() của thành viên client
    FC->>SV: QUIT (trong quitSession)
    SV-->>FC: 221 Goodbye
    FC->>FC: close(), isAuthed = false
```

---

## 9. Khi Server bị `stop` giữa chừng

```mermaid
flowchart TD
    A["sendCommand(cmd)"] --> B["sendStringRequest(cmd + CRLF)"]
    B --> C{"Gửi được?"}
    C -->|"Không"| X["isAuthed = false<br/>currentUser = rỗng<br/>close()"]
    C -->|"Có"| D["readResponse()"]
    D --> E{"Có phản hồi?"}
    E -->|"Rỗng"| X
    E -->|"Có"| OK["true"]
    X --> R["false → mget báo lỗi / chưa đăng nhập"]
```

---

## Bảng mã phản hồi cần thuộc

| Mã | Ý nghĩa | Khi nào |
|---|---|---|
| 220 | Server sẵn sàng | Vừa kết nối (`login`) |
| 331 | Cần mật khẩu | Sau USER |
| 230 | Đăng nhập OK | Sau PASS đúng |
| 530 | Đăng nhập lỗi | PASS sai |
| 227 | Vào chế độ PASV | Trong `mget` |
| 150 | Bắt đầu truyền | Sau LIST / RETR |
| 226 | Truyền xong | Hết LIST / RETR |
| 550 | Không thấy file | RETR lỗi |
| 221 | Tạm biệt | `quit` |

---

## 10. Dùng cái nào của Thư viện Thầy? *(Không hỏi ruột thư viện)*

| Lớp của Thầy | Bạn dùng để làm gì? | Các hàm gọi tới |
|---|---|---|
| `Socket` | Bật / tắt Winsock trong `ClientMain.cpp` | `Socket::startUp()`, `Socket::cleanUp()` |
| `CmdLineInterface` | Tạo giao diện dòng lệnh `FTPClientCLI` | `initCmd()`, `addCmd()`, `CLI_CAST`, `run()`, sẵn `doQuit()` |
| `TcpClient` | Làm lớp cha cho `FTPClient` (kênh điều khiển cổng 21) | `open()`, `close()`, `isConnected()`, `sendStringRequest()`, `recvGetLine()` |
| `TcpSocket` | Tạo biến `dataSocket` cho kênh dữ liệu `PASV` | `connect()`, `recv()`, `close()` |

---

## 11. Chuẩn bị 3 Level Thầy chấm đồ án

### Level 1 — Biết chức năng nằm ở đâu *(trả lời ngay file + hàm)*
* **Khởi động & thoát Winsock:** `ClientMain.cpp` $\to$ `main()`.
* **Nhận lệnh `login`, `mget`, `help`:** `ftpclientcli.cpp` $\to$ `initCmd()`, `doLogin()`, `doMGet()`, `doHelp()`.
* **Xử lý giao thức `login`:** `FTPClient.cpp` $\to$ `login()`.
* **Mở kênh dữ liệu `PASV`:** `FTPClient.cpp` $\to$ `openDataConnection()`.
* **Tải cả thư mục `mget`:** `FTPClient.cpp` $\to$ `bulkDownload()` (gọi `listFiles()` và `downloadFile()`).
* **Thoát phiên `quit`:** Lớp cha `CmdLineInterface` dừng `run()`, sau đó `~FTPClient()` $\to$ `quitSession()` trong `FTPClient.cpp`.

### Level 2 — Hiểu code: câu lệnh / tham số để làm gì *(phản xạ < 10 giây)*
* **`CLI_CAST(&FTPClientCLI::doMGet)` để làm gì?** $\to$ Ép kiểu con trỏ hàm lớp con về lớp cha `CmdLineInterface` để đăng ký vào bảng lệnh `addCmd`.
* **`cmd_argv[]` và `cmd_argc` là gì?** $\to$ `cmd_argc` là tổng số từ bạn gõ; `cmd_argv[0]` là tên lệnh (`"login"`, `"mget"`), từ `cmd_argv[1]` trở đi là tham số.
* **Tại sao `doLogin` kiểm tra `cmd_argc < 4`?** $\to$ Vì lệnh đủ cần 4 từ: `login <ip> <user> <pass>` (tham số thứ 5 `[port]` không bắt buộc, mặc định `21`).
* **Tại sao `sendCommand` cộng thêm `"\r\n"`?** $\to$ Chuẩn giao thức FTP quy định mỗi dòng lệnh phải kết thúc bằng CRLF (`\r\n`).
* **Trong `openDataConnection`, vì sao tính `nums[4] * 256 + nums[5]`?** $\to$ Chuẩn FTP mã `227 (h1,h2,h3,h4,p1,p2)` tách số cổng 16-bit thành 2 byte `p1` (byte cao $\times 256$) và `p2` (byte thấp).
* **Trong `bulkDownload`, dòng `item[item.size() - 1] != '/'` để làm gì?** $\to$ Lọc bỏ thư mục con (tên có `/` ở cuối), chỉ lấy file để tải.
* **Trong `downloadFile`, tham số `ios::binary` để làm gì?** $\to$ Mở file chế độ nhị phân để ghi đúng từng byte, không bị biến đổi ký tự xuống dòng với file ảnh/exe/docx.
* **Tại sao `listFiles` gọi `recv(buffer, sizeof(buffer) - 1)` còn `downloadFile` gọi `recv(buffer, sizeof(buffer))`?** $\to$ `listFiles` đọc chữ nên chừa 1 byte cuối gắn `'\0'`; `downloadFile` đọc dữ liệu nhị phân nên dùng hết cả 4096 byte theo đúng `bytesRead`.

### Level 3 — Các hàm trọng tâm cần tự viết lại được
1. `FTPClientCLI::initCmd()`, `doLogin()`, `doMGet()`
2. `FTPClient::login()`
3. `FTPClient::openDataConnection()` *(PASV)*
4. `FTPClient::bulkDownload()` + `downloadFile()` *(vòng lặp `mget`)*
