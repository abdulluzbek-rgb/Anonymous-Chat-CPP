# Anonymous Multithreaded Chat (C++ / WinSock2) 💬

A real-time, two-user console chat for Windows built with **C++17**, **WinSock2** and **`std::thread`**.
One side runs as the server (*Anonymous 1*), the other connects as the client (*Anonymous 2*), and both can send and receive messages at the same time.

## ✨ Features
- **Full-duplex messaging** – a background `std::thread` receives messages while the main thread sends, so typing never blocks incoming text.
- **TCP sockets with WinSock2** – server listens on port `5555`, client connects to `127.0.0.1:5555` by default.
- **Colored console UI** – ANSI colors distinguish *You* and the other user.
- **Clean exit** – type `exit` to close the connection; the other side is notified when the connection drops.

## 🛠️ Built With
- C++17
- WinSock2 (`ws2_32`)
- MinGW-w64 / MSYS2 (GCC)

## 🚀 Getting Started

### Prerequisites
- Windows 10 / 11
- GCC (MinGW-w64 via MSYS2) or any compiler that supports C++17

### Compile
```bash
g++ -std=c++17 server.cpp -o server.exe -lws2_32
g++ -std=c++17 client.cpp -o client.exe -lws2_32
```

### Run
1. Start the server first:
   ```bash
   server.exe
   ```
2. In a second terminal, start the client:
   ```bash
   client.exe
   ```
3. Type messages in either window. Type `exit` to quit.

> To chat between two computers on the same network, change `127.0.0.1` in `client.cpp` to the server's IP address and allow port `5555` in Windows Firewall.

## 📁 Project Structure
```
├── server.cpp   # Anonymous 1 – listens on port 5555 and accepts one client
├── client.cpp   # Anonymous 2 – connects to the server
├── LICENSE
└── README.md
```

## ⚠️ Limitations
- Supports **one client per server** (a 1-to-1 chat).
- Messages are sent as **plain text** – there is no encryption, so use it only on trusted networks.
- Windows only (WinSock2).

## 🗺️ Possible Improvements
- Accept multiple clients (one thread per client) and broadcast messages
- Add TLS encryption (e.g. OpenSSL / Schannel)
- Usernames and timestamps

## 📄 License
This project is licensed under the [MIT License](LICENSE).
