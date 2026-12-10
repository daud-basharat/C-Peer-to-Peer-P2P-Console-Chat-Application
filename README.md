# C-Peer-to-Peer-P2P-Console-Chat-Application
Console-based C++ Peer-to-Peer (P2P) chat app using Winsock2 and multithreading. Features automatic client-server fallback on port 8888, 32-char name validation, case-insensitive regex slang filtering, local timestamps, and automatic chat history logging to chatlog.txt .

# P2P Console Chat in C++

A simple peer-to-peer (P2P) console chat application written in C++ using Windows Sockets (`Winsock2`) and multithreading (`std::thread`). I built this project to practice socket programming, TCP connections, and basic thread handling in C++.

## How It Works

Instead of requiring a separate dedicated server, the program uses a simple fallback mechanism on port `8888`:
1. When you enter the peer's IP address, it first tries to connect as a **client**.
2. If the other peer isn't online or listening yet, it automatically switches to **server mode**, binds to port `8888`, and waits for the peer to connect.
3. Once connected, a separate background thread handles incoming messages while the main thread lets you type and send messages simultaneously.

## Features

- **Automatic Client/Server Fallback:** Connects to an existing peer or waits for an incoming connection on port `8888`.
- **Simultaneous Send & Receive:** Uses `std::thread` so incoming messages don't block user input.
- **Username Validation:** Ensures the display name is not empty and does not exceed 32 characters.
- **Basic Slang Filter:** Uses C++ `<regex>` to detect specific words (`damn`, `hell`, `stupid`, `idiot`, `crap`) case-insensitively and replaces them with asterisks (`*`).
- **Timestamps & Chat History:** Adds local date/time (`YYYY-MM-DD HH:MM:SS`) to every message and saves the conversation to `chatlog.txt`.

## Requirements

- **OS:** Windows (uses `WinSock2.h` and `ws2_32.lib`)
- **Compiler:** MSVC (Visual Studio) or MinGW (`g++`) with C++11 or higher

## Compilation & Running

### Using g++ (MinGW)
```bash
g++ -std=c++14 main.cpp -o chat.exe -lws2_32
chat.exe
```

### Using Visual Studio (MSVC)
Open the Developer Command Prompt and run:
```bat
cl /EHsc /std:c++14 main.cpp /link ws2_32.lib
main.exe
```
*(Or simply open the `.cpp` file in Visual Studio IDE and build/run — `ws2_32.lib` is already linked via `#pragma comment`.)*

## Sample Output

**Peer 1 (Waiting for connection):**
```text
=== P2P Chat ===
Enter Peer IP (e.g., 127.0.0.1): 127.0.0.1
Enter Your Name (Max 32 characters): Daud
Connecting to peer at 127.0.0.1...
Peer not reachable yet. Waiting for peer to connect on port 8888...

[Connected! Start chatting]
You: hello!
[2026-12-10 21:25:10] Ali: hi, working fine!
You: 
```

**Peer 2 (Connecting to Peer 1):**
```text
=== P2P Chat ===
Enter Peer IP (e.g., 127.0.0.1): 127.0.0.1
Enter Your Name (Max 32 characters): Ali
Connecting to peer at 127.0.0.1...

[Connected! Start chatting]
[2026-12-10 21:25:04] Daud: hello!
You: hi, working fine!
```

## Known Limitations

- Port `8888` is currently hardcoded.
- Messages are sent as plain text over TCP without encryption.
- Using `\r` in the console to print incoming messages can sometimes misalign the `You: ` prompt if a message arrives mid-typing.

## Author

**Daud Basharat**
