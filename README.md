<div align="center">

<img src="assets/FTP-Client-Server-cover-modified.png" alt="FTP Client–Server cover" width="100%" />

# FTP Client–Server

**Java socket file-transfer app modelled on FTP: a multithreaded server with a control channel and a data channel, user authentication and file download by category.**

<p>
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/Java_Sockets-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java Sockets" />
</p>

<a href="https://khaledashraf.vercel.app/en/projects/ftp-client-server"><b>Portfolio</b></a> &nbsp;•&nbsp; <a href="https://github.com/KhaledAshrafH/FTP-Client-Server-Application/issues"><b>Report an Issue</b></a>

</div>

---

## 📖 About

A simplified **FTP-style** file server and client written with raw **Java sockets** for the *Computer Networks* course. Like real FTP, it separates the **control connection** (commands and replies) from the **data connection** (file bytes):

| Channel | Port | Used for |
|---|:-:|---|
| Control | **33222** | Login, directory choice, file request, replies |
| Data | **33223** | Opened per download to stream the file, then closed |

## ✨ Features

- **Multithreaded server**: every accepted client is handled by its own `ClientConnection` thread.
- **Authentication**: the username is checked against `UserNames/<user>/<user>.txt`, then the password is verified. A failed login closes the session.
- **Browse and download**: choose a category (**Movies**, **Music** or **Docs**), then a file name. The server streams the file over the data port and the client saves it locally.
- **Multiple downloads per session**: the data socket closes after each file while the control connection stays open, until the client answers **Y** to *"Do you want close connection?"*
- The client saves each download to `UserNames/<user>/<category>/`.
- Wrong usernames and passwords are rejected and the session ends.

## 🔄 Protocol

```text
Client                                   Server (33222 control / 33223 data)
  │ ── username ─────────────────────────► │  user folder exists?
  │ ◄──────────────────────── true/false ── │
  │ ── password ─────────────────────────► │
  │ ◄──────────────── "Login Successfuly." ─│
  │    (client: "Do you want close connection?(Y/N)" → N)
  │ ── "Show my directories" ────────────► │
  │ ◄── "the available dirs.(Movies, …)" ── │
  │ ── "Music" ──────────────────────────► │
  │ ◄── available files ── / ── ".MP3" ──── │
  │ ── file name ────────────────────────► │
  │ ═══ connect :33223, send path, receive bytes ═══  ← data channel
  │    … loop until the client answers Y
```

## 📸 Screenshots

| Server | Client |
|:-:|:-:|
| <img src="Run_FTP_Server.PNG" alt="Server console" width="420" /> | <img src="Run_FTP_Client.PNG" alt="Client console" width="360" /> |

## 🛠️ Tech Stack

| Area | Technologies |
|---|---|
| **Language** | Java 8 |
| **Networking** | TCP sockets (ServerSocket / Socket), DataInputStream / DataOutputStream, Separate control (33222) & data (33223) ports |
| **Concurrency** | Thread per client |
| **Build** | NetBeans (Ant) |

## 📁 Project Structure

```text
FTP-Client-Server-Application
├── src/
│   ├── ftp_server/FTP_Server.java   # ServerSocket ×2, ClientConnection thread
│   └── ftp_client/FTP_Client.java   # console client
├── Directories/                     # files served: movies/, music/, docs/
├── UserNames/<user>/<user>.txt      # one folder per user, holding the password
├── dist/FTP_Project.jar
└── build.xml, nbproject/            # NetBeans (Ant) project
```

## 🚀 Getting Started

**Prerequisites:** Java 8 or newer, on **Windows** (see the note below).

```bat
git clone https://github.com/KhaledAshrafH/FTP-Client-Server-Application.git
cd FTP-Client-Server-Application
mkdir UserNames\khaled\Movies UserNames\khaled\Music UserNames\khaled\Docs
javac -d out src/ftp_server/FTP_Server.java src/ftp_client/FTP_Client.java
java -cp out ftp_server.FTP_Server      # terminal 1
java -cp out ftp_client.FTP_Client      # terminal 2 (open more for more clients)
```

The `mkdir` line creates the download folders for the sample user, because the client does not create them. Log in as **`khaled`** (the password is in `UserNames/khaled/khaled.txt`), answer **N**, then pick a category and a file that exists in `Directories/`:

| Category | Sample file in the repo |
|---|---|
| `Movies` | `Free Fire` |
| `Music` | `Amr Diab` |
| `Docs` | `File 1` |

To add a user, create `UserNames/<name>/<name>.txt` with the password on its first line.

> [!WARNING]
> - File paths use Windows separators (`UserNames\\…`, `Directories\\…`), so as written the project runs on Windows. Switch to `File.separator` or `Paths.get(...)` to run it on Linux or macOS.
> - The client always connects to `localhost`, so the client and server must run on the same machine.
> - Typing a category that does not exist leaves the client waiting forever. Restart it and choose `Movies`, `Music` or `Docs`.

## 📄 License

Distributed under the **MIT License**. See [`LICENSE.md`](LICENSE.md) for details.

---

<div align="center">
  <sub>Built by <a href="https://github.com/KhaledAshrafH">Khaled Ashraf</a> &nbsp;·&nbsp; <a href="https://khaledashraf.vercel.app/en">Portfolio</a> &nbsp;·&nbsp; <a href="https://linkedin.com/in/5aleda4rf">LinkedIn</a></sub>
  <br />
  <sub>If you find this project useful, consider giving it a ⭐</sub>
</div>
