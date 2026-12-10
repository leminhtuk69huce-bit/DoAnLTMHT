# Cách hoạt động của FTP Client (bằng hình)

## 1. Bức tranh tổng thể: ai gọi ai?

```mermaid
flowchart TD
    U["Người dùng gõ lệnh<br/>ftp_client&gt; mget docs"] --> CLI
    subgraph APP["Code của bạn"]
        CLI["FTPClientCLI<br/>(kế thừa CmdLineInterface của Thầy)<br/>Nhận lệnh, tách tham số"]
        FC["FTPClient<br/>(kế thừa TcpClient của Thầy)<br/>Nói chuyện giao thức FTP"]
    end
    subgraph LIB["Thư viện của Thầy"]
        TC["TcpClient<br/>open / close / sendStringRequest / recvGetLine"]
        TS["TcpSocket<br/>connect / send / recv"]
        SK["Socket<br/>startUp / cleanUp"]
    end
    CLI -->|"gọi hàm"| FC
    FC -->|"kế thừa"| TC
    TC -->|"chứa localsocket"| TS
    TS -->|"kế thừa"| SK
    FC -->|"Mạng TCP"| SV[("FTP Server<br/>cổng 21")]
```

**Nhớ nhanh:** `FTPClientCLI` = "lễ tân" nghe khách gõ lệnh. `FTPClient` = "nhân viên" làm việc thật với Server.

---

## 2. Khởi động chương trình

```mermaid
flowchart LR
    A["main()"] --> B["Socket::startUp()<br/>nạp Winsock"]
    B --> C["FTPClientCLI cli;<br/>→ initCmd() đăng ký lệnh"]
    C --> D["cli.run()<br/>vòng lặp: in prompt, đọc lệnh,<br/>gọi hàm tương ứng"]
    D -->|"gõ quit"| E["Socket::cleanUp()"]
```

Các lệnh được đăng ký trong `initCmd()`:

| Lệnh gõ | Hàm CLI chạy | Gọi tiếp |
|---|---|---|
| `login` | `doLogin` | `FTPClient::login` |
| `list` | `doList` | `FTPClient::listFiles` |
| `get` | `doGet` | `FTPClient::downloadFile` |
| `mget` | `doMGet` | `FTPClient::bulkDownload` |
| `ip` | `doIP` | (tự lấy IP máy) |
| `quit` | do lớp cha xử lý | hàm hủy gọi `quitSession` |

---

## 3. Hai kênh kết nối của FTP (điểm quan trọng nhất)

```mermaid
flowchart LR
    subgraph CL["CLIENT"]
        LS["localsocket<br/>(kênh điều khiển)"]
        DS["dataSocket<br/>(kênh dữ liệu)"]
    end
    subgraph SV["SERVER"]
        P21["Cổng 21<br/>nhận lệnh"]
        PD["Cổng động 20000-25000<br/>truyền dữ liệu"]
    end
    LS <-->|"USER, PASS, PASV, LIST, RETR, QUIT<br/>+ mã 220, 230, 227, 150, 226"| P21
    DS <-->|"nội dung danh sách file<br/>hoặc byte của file"| PD
```

* **Kênh điều khiển:** mở 1 lần lúc `login`, giữ suốt phiên, chỉ gửi chữ ngắn.
* **Kênh dữ liệu:** mở mới **mỗi lần** `list` hoặc `get`, truyền xong thì đóng.

---

## 4. Chức năng `login`

```mermaid
sequenceDiagram
    actor U as Người dùng
    participant CLI as FTPClientCLI
    participant FC as FTPClient
    participant SV as Server (cổng 21)
    U->>CLI: login 192.168.1.168 admin admin123
    CLI->>FC: login(host, 21, user, pass)
    FC->>SV: open() - kết nối TCP
    SV-->>FC: 220 Welcome
    FC->>SV: USER admin
    SV-->>FC: 331 Need password
    FC->>SV: PASS admin123
    alt Đúng mật khẩu
        SV-->>FC: 230 Logged in
        FC-->>U: isAuthed = true, đăng nhập thành công
    else Sai mật khẩu
        SV-->>FC: 530 Invalid credentials
        FC-->>U: close(), báo thất bại
    end
```

---

## 5. Hàm lõi `openDataConnection` (mở kênh dữ liệu bằng PASV)

```mermaid
sequenceDiagram
    participant FC as FTPClient
    participant SV as Server
    FC->>SV: PASV (qua kênh điều khiển)
    Note over SV: Mở cổng động, ví dụ 20000
    SV-->>FC: 227 Entering Passive Mode (127,0,0,1,78,32)
    Note over FC: Tách 6 số trong ngoặc<br/>IP = 127.0.0.1<br/>Port = 78 x 256 + 32 = 20000
    FC->>SV: dataSocket.connect(127.0.0.1, 20000)
    Note over FC,SV: Kênh dữ liệu đã sẵn sàng
```

Công thức cổng: `port = p1 × 256 + p2`.

---

## 6. Chức năng `list`

```mermaid
sequenceDiagram
    participant FC as FTPClient
    participant C as Kênh điều khiển
    participant D as Kênh dữ liệu
    FC->>FC: Kiểm tra isAuthed
    FC->>C: PASV rồi mở dataSocket
    FC->>C: LIST docs
    C-->>FC: 150 Here comes the listing
    D-->>FC: file1.txt, file2.txt, file3.txt
    Note over FC: recv() lặp đến khi Server đóng kênh
    FC->>D: close()
    C-->>FC: 226 Directory send OK
    FC->>FC: Tách từng dòng thành vector danh sách
```

---

## 7. Chức năng `get` (tải 1 file)

```mermaid
flowchart TD
    A["get docs/file1.txt"] --> B{"isAuthed?"}
    B -->|"Chưa"| X1["Báo: chưa đăng nhập"]
    B -->|"Rồi"| C["openDataConnection (PASV)"]
    C --> D["Gửi RETR docs/file1.txt"]
    D --> E{"Mã phản hồi<br/>bắt đầu bằng 150?"}
    E -->|"Không (vd 550)"| X2["Đóng dataSocket, trả false"]
    E -->|"Có"| F["Tách tên file: file1.txt<br/>Mở client_downloads/file1.txt<br/>chế độ binary"]
    F --> G["Lặp recv 4096 byte<br/>rồi ghi xuống file"]
    G -->|"recv trả về 0"| H["Đóng file và dataSocket"]
    H --> I{"Đọc phản hồi<br/>có 226?"}
    I -->|"Có"| OK["Thành công: in số byte"]
    I -->|"Không"| X3["Báo tải thất bại"]
```

---

## 8. Chức năng `mget` (trọng tâm Đề tài 13)

```mermaid
flowchart TD
    A["mget docs"] --> B["listFiles(docs)<br/>nhận: file1.txt, file2.txt, file3.txt, sub/"]
    B --> C["Lọc bỏ mục kết thúc bằng /<br/>còn: file1, file2, file3"]
    C --> D["i = 0"]
    D --> E{"i < tổng số file?"}
    E -->|"Có"| F["In: i+1 / tổng - Đang tải ..."]
    F --> G["downloadFile(docs/file_i)"]
    G --> H{"Thành công?"}
    H -->|"Có"| I["successCount++"]
    H -->|"Không"| J["bỏ qua"]
    I --> K["i++"]
    J --> K
    K --> E
    E -->|"Hết"| L["In: Kết quả successCount / tổng"]
```

Ví dụ màn hình thực tế:

```
[1/3] Dang tai: file1.txt...
[2/3] Dang tai: file2.txt...
[3/3] Dang tai: file3.txt...
Ket qua: 3/3 file tai ve thanh cong.
```

**Điểm cần nhớ:** FTP không có lệnh tải cả thư mục, nên `mget` chỉ là **tự động hóa**: 1 lần `LIST`, sau đó lặp `RETR` cho từng file (mỗi file một kênh dữ liệu mới).

---

## 9. Chức năng `quit`

```mermaid
sequenceDiagram
    participant U as Người dùng
    participant CLI as CmdLineInterface
    participant FC as FTPClient
    participant SV as Server
    U->>CLI: quit
    CLI->>CLI: bRunning = false, thoát vòng lặp
    CLI->>FC: hàm hủy ~FTPClient()
    FC->>SV: QUIT
    SV-->>FC: 221 Goodbye
    FC->>FC: close(), isAuthed = false
```

---

## Bảng mã phản hồi cần thuộc

| Mã | Ý nghĩa | Xuất hiện khi |
|---|---|---|
| 220 | Server sẵn sàng | Vừa kết nối |
| 331 | Cần mật khẩu | Sau USER |
| 230 | Đăng nhập OK | Sau PASS đúng |
| 530 | Chưa/không đăng nhập được | PASS sai |
| 227 | Vào chế độ PASV | Sau lệnh PASV |
| 150 | Bắt đầu truyền dữ liệu | Sau LIST/RETR |
| 226 | Truyền xong | Kết thúc LIST/RETR |
| 550 | Không thấy file | RETR file không tồn tại |
| 221 | Tạm biệt | Sau QUIT |
