# Đồ Án Lập Trình Hệ Thống Mạng: FTP v5 (Bulk Download)

Chương trình Client - Server viết bằng **C++ Winsock** mô phỏng giao thức FTP phiên bản 5 cho phép tải về toàn bộ các tệp tin trong một thư mục chỉ định từ máy chủ về máy khách (Bulk Download).

---

## 1. Yêu Cầu Đề Tài & Các Lệnh Hoạt Động

### Phía Server:
- `start`: Khởi động máy chủ và lắng nghe kết nối tại cổng điều khiển `21`.
- `stop`: Tạm dừng máy chủ.
- `adduser <username> <password>`: Tạo thêm tài khoản mới cho người dùng.
- `users`: Xem danh sách tất cả tài khoản trong hệ thống.
- `help`: Hiển thị danh sách hướng dẫn lệnh.
- `exit`: Tắt máy chủ và thoát chương trình.

### Phía Client:
- `login <IP server> <username> <password>`: Kết nối và xác thực theo giao thức FTP (Tài khoản mặc định: `admin` / `1234` hoặc tài khoản do admin tạo).
- `list <tên thư mục>` (hoặc `ls`): Xem danh sách các file có trong thư mục trên server trước khi tải.
- `get <đường dẫn file>`: Tải một file đơn lẻ từ server về máy (VD: `get docs/file1.txt` hoặc `get docs\file1.txt`).
- `mget <tên thư mục>`: Tải toàn bộ file trong thư mục về máy (hoặc tải 1 file cụ thể). Client tự động tạo kết nối dữ liệu (Data Connection), tải về thư mục `client_downloads/` và hiển thị tiến trình (VD: `Đã tải 1/3 file: file1.txt`).
- `help`: Hiển thị danh sách hướng dẫn lệnh.
- `quit`: Đóng phiên làm việc và ngắt kết nối.

---

## 2. Cấu Trúc Thư Mục Dự Án (Chuẩn C++ .cpp & .h)

```
├── .gitignore               # Loại bỏ các file rác, file nhị phân, cấu hình cá nhân
├── README.md                # Tài liệu tổng quan dự án
├── LICENSE                  # Giấy phép mã nguồn
├── docs/                    # Tài liệu đặc tả và thiết kế hệ thống
│   ├── bao-cao-thiet-ke-ftp-v5.md  # Báo cáo phân tích thiết kế đầy đủ (UseCase, Sequence, Class...)
│   ├── de-tai-13-ftp-v5-dac-ta.md  # Đặc tả kỹ thuật chi tiết
│   └── tong-hop-de-tai-13.md       # Hướng dẫn tổng hợp & prompts
└── ftp_v5/
    ├── FTPServer/           # Project độc lập phía Server (gồm Framework + Server)
    │   ├── ServerMain.cpp   # Hàm main() khởi chạy Server
    │   ├── FTPServer.h/.cpp
    │   ├── ftpservercli.h/.cpp
    │   ├── ftpserverconfig.h/.cpp
    │   ├── ftpsession.h/.cpp
    │   ├── socket.h/.cpp, tcpsocket.h/.cpp, tcpserversocket.h/.cpp
    │   ├── tcpserver.h/.cpp, session.h/.cpp, serverconfig.h/.cpp, cli.h/.cpp
    │   └── server_files/    # Thư mục gốc chứa dữ liệu trên Server (có docs/)
    ├── FTPClient/           # Project độc lập phía Client (gồm Framework + Client)
    │   ├── ClientMain.cpp   # Hàm main() khởi chạy Client
    │   ├── FTPClient.h/.cpp
    │   ├── ftpclientcli.h/.cpp
    │   ├── socket.h/.cpp, tcpsocket.h/.cpp, tcpclient.h/.cpp, cli.h/.cpp
    │   └── client_downloads/ # Thư mục lưu các file tải về từ Server
    └── HUONG_DAN_CHAY.md    # Hướng dẫn chi tiết biên dịch và chạy
```

---

## 3. Hướng Dẫn Biên Dịch & Chạy (G++ / Code::Blocks)

### A. Project Server (`ftp_v5/FTPServer/`):
```powershell
cd E:\LTHTM\ftp_v5\FTPServer
g++ -std=c++14 -static -static-libgcc -static-libstdc++ ServerMain.cpp FTPServer.cpp ftpservercli.cpp ftpserverconfig.cpp ftpsession.cpp cli.cpp socket.cpp tcpsocket.cpp tcpserversocket.cpp tcpserver.cpp session.cpp serverconfig.cpp -lws2_32 -o FTPServer.exe
```

### B. Project Client (`ftp_v5/FTPClient/`):
```powershell
cd E:\LTHTM\ftp_v5\FTPClient
g++ -std=c++14 -static -static-libgcc -static-libstdc++ ClientMain.cpp FTPClient.cpp ftpclientcli.cpp cli.cpp socket.cpp tcpsocket.cpp tcpclient.cpp -lws2_32 -o FTPClient.exe
```

Nếu dùng Code::Blocks, tạo 2 project riêng (`FTPServer` và `FTPClient`), thêm toàn bộ các file `.h` và `.cpp` trong từng thư mục tương ứng, và thêm linker options `-lws2_32 -static`.

Xem hướng dẫn chi tiết từng bước tại [`ftp_v5/HUONG_DAN_CHAY.md`](ftp_v5/HUONG_DAN_CHAY.md).
