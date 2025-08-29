# 🔄 SyncBridge Docker

<p align="center">
  <img src="https://img.shields.io/docker/pulls/byteninja16/syncbridge?style=for-the-badge&logo=docker" alt="Docker Pulls">
  <img src="https://img.shields.io/docker/image-size/byteninja16/syncbridge?style=for-the-badge" alt="Docker Image Size">
  <img src="https://img.shields.io/badge/platform-linux%20%7C%20windows%20%7C%20macos-blue?style=for-the-badge" alt="Platform">
  <img src="https://img.shields.io/github/license/ByteNinjaOfficial/syncbridge?style=for-the-badge" alt="License">
</p>

> **SyncBridge** — a secure, high-performance local network file transfer tool, containerized with Docker.
> Forget USB drives and slow cloud uploads. Transfer files blazingly fast across your LAN.

---

## ✨ Features

* ⚡ **High-Speed Transfers** — multi-threaded for max LAN throughput
* 📦 **Smart Compression** — optional ZIP before transfer
* 🔄 **Resumable Transfers** — restart interrupted sessions seamlessly
* 🔐 **Integrity First** — SHA-256 checksum verification
* 🐳 **Dockerized** — no dependencies, runs anywhere Docker does
* 🌐 **Cross-Platform** — Windows, macOS, Linux
* 👤 **Non-Root Security** — safe container execution

---

## 📦 Quick Start

### 1. Pull the image

```bash
docker pull byteninja16/syncbridge
```

### 2. Start the server (receiver machine)

```bash
docker run -d --name syncbridge-server -p 5001:5001 \
  -v syncbridge_received:/app/received_folder \
  byteninja16/syncbridge server
```

### 3. Send files (client machine)

```bash
docker run --rm -v ./my_files:/app/files \
  byteninja16/syncbridge client \
  --paths /app/files --ip 127.0.0.1 --port 5001
```

✅ Done! Your files are securely transferred.
(Replace `127.0.0.1` with your server’s LAN IP)

---

## 📖 Usage Examples

<details>
<summary><strong>🔹 Start a custom server</strong></summary>

```bash
docker run -d --name syncbridge-server -p 8080:8080 \
  -v /host/received:/app/received_folder \
  byteninja16/syncbridge server \
  --host 0.0.0.0 --port 8080 --buffer 16777216 --timeout 120
```

</details>

<details>
<summary><strong>🔹 High-performance client</strong></summary>

```bash
docker run --rm -v ./large_files:/app/files \
  byteninja16/syncbridge client \
  --paths /app/files --ip 192.168.1.100 --threads 8 --buffer 16777216
```

</details>

<details>
<summary><strong>🔹 Resume interrupted transfer</strong></summary>

```bash
# Start with session name
docker run --rm -v ./files:/app/files -v ./logs:/app/logs \
  byteninja16/syncbridge client \
  --paths /app/files --ip 192.168.1.100 --name "backup_20250829"

# Resume later
docker run --rm -v ./files:/app/files -v ./logs:/app/logs \
  byteninja16/syncbridge client \
  --resume "backup_20250829" --ip 192.168.1.100
```

</details>

---

## 📋 Complete Command Line Reference

### 🌍 Global Arguments

| Argument    | Type    | Default         | Description               | Example             |
| ----------- | ------- | --------------- | ------------------------- | ------------------- |
| `--help`    | Flag    | -               | Show help message         | `--help`            |
| `--buffer`  | Integer | `8388608` (8MB) | Buffer size in bytes      | `--buffer 16777216` |
| `--timeout` | Integer | `60`            | Socket timeout in seconds | `--timeout 300`     |

---

### 🖥️ Server Mode

| Argument | Type    | Default           | Required | Description        |
| -------- | ------- | ----------------- | -------- | ------------------ |
| `--host` | String  | `0.0.0.0`         | OPTIONAL       | IP to bind server  |
| `--port` | Integer | `5001`            | OPTIONAL       | Port to listen on  |
| `--dest` | String  | `received_folder` | OPTIONAL       | Destination folder |

#### Server Examples

```bash
docker run -d -p 5001:5001 byteninja16/syncbridge server
docker run -d -p 8080:8080 byteninja16/syncbridge server --host 0.0.0.0 --port 8080
docker run -d -p 5001:5001 byteninja16/syncbridge server --buffer 16777216 --timeout 300
docker run -d -p 5001:5001 byteninja16/syncbridge server --dest /app/important_files
```

---

### 📤 Client Mode

| Argument     | Type    | Default     | Required | Description               |
| ------------ | ------- | ----------- | -------- | ------------------------- |
| `--paths`    | List    | -           | ✅ Yes    | Files/directories to send |
| `--ip`       | String  | `127.0.0.1` | ✅ Yes    | Server IP                 |
| `--port`     | Integer | `5001`      | OPTIONAL       | Server port               |
| `--threads`  | Integer | `4`         | OPTIONAL       | Transfer threads (1–16)   |
| `--retries`  | Integer | `3`         | OPTIONAL       | Retry attempts            |
| `--name`     | String  | Auto        | OPTIONAL       | Custom session name       |
| `--resume`   | String  | -           | OPTIONAL | Resume session            |
| `--zip`      | Flag    | `False`     | OPTIONAL | Enable ZIP compression    |
| `--zip-name` | String  | Auto        | OPTIONAL       | Custom ZIP filename       |

#### Client Examples

```bash
# Basic transfer
docker run --rm -v ./files:/app/files byteninja16/syncbridge client --paths /app/files --ip 192.168.1.100

# Multiple paths
docker run --rm -v ./data:/app/data byteninja16/syncbridge client --paths /app/data/docs /app/data/images --ip 192.168.1.100

# High-performance transfer
docker run --rm -v ./files:/app/files byteninja16/syncbridge client --paths /app/files --ip 192.168.1.100 --threads 8 --buffer 16777216

# Reliable transfer
docker run --rm -v ./files:/app/files byteninja16/syncbridge client --paths /app/files --ip 192.168.1.100 --retries 10 --timeout 300

# ZIP compression
docker run --rm -v ./project:/app/files byteninja16/syncbridge client --paths /app/files --ip 192.168.1.100 --zip
```

---

## 📊 Performance Tuning

### 🔢 Buffer Size

| Value | Human Readable | Use Case             |
| ----- | -------------- | -------------------- |
| 1MB   | `1048576`      | Slow networks        |
| 8MB   | `8388608`      | ✅ Default            |
| 16MB  | `16777216`     | Gigabit LAN          |
| 32MB+ | `33554432+`    | High-performance LAN |

### 🧵 Threads

| Threads | Best For                |
| ------- | ----------------------- |
| 1       | Huge single file        |
| 4       | ✅ Default, mixed        |
| 8       | Many small files        |
| 12+     | Thousands of tiny files |

### 🔄 Retry Strategy

| Retries | Network       |
| ------- | ------------- |
| 0       | Perfect LAN   |
| 3       | ✅ Default     |
| 10      | Weak WiFi     |
| 20+     | Very unstable |

---

## 🔒 Security

* Runs as **non-root user**
* **Checksum verification** (SHA-256)
* **Path traversal protection**
* Designed for **local LAN** (not internet-facing)

---

## 📄 License

Released under the **Apache License 2.0**.
See [LICENSE](LICENSE) for details.

---

## ❤️ Support

* ⭐ Star this repo if you find it useful
* 🐛 Report bugs → [GitHub Issues](https://github.com/ByteNinjaOfficial/syncbridge/issues)
* 📧 Contact → [arunkumaar16.yt@gmail.com](mailto:arunkumaar16.yt@gmail.com)

---

<p align="center">
Made with ❤️ for developers who want <strong>fast, reliable file transfers</strong>.
</p>

---

