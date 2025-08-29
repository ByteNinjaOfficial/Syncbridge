
# SyncBridge

<p align="center">
  <img src="https://img.shields.io/docker/pulls/byteninja16/syncbridge?style=for-the-badge&logo=docker" alt="Docker Pulls">
  <img src="https://img.shields.io/docker/image-size/byteninja16/syncbridge?style=for-the-badge" alt="Docker Image Size">
  <img src="https://img.shields.io/badge/platform-linux%20%7C%20windows%20%7C%20macos-blue?style=for-the-badge" alt="Platform">
  <img src="https://img.shields.io/github/license/ByteNinjaOfficial/SyncBridge?style=for-the-badge" alt="License">
</p>

> **SyncBridge** - A secure, high-performance local network file transfer tool, containerized with Docker.  
Forget USB drives and slow cloud uploads — transfer files blazingly fast across your LAN.

---

## ✨ Features

- ⚡ **High-Speed Transfers** — multi-threaded for max LAN throughput  
- 📦 **Smart Compression** — optional ZIP before transfer  
- 🔄 **Resumable Transfers** — continue interrupted sessions seamlessly  
- 🔐 **Integrity First** — SHA-256 checksum verification  
- 🐳 **Dockerized** — no dependencies, runs anywhere Docker does  
- 🌐 **Cross-Platform** — Windows, macOS, Linux  
- 👤 **Non-Root Security** — safe container execution  

---

## 📦 Quick Start

### 1. Pull the image
```bash
docker pull byteninja16/syncbridge
````

### 2. Start the server (Receiver machine)

```bash
docker run -d --name syncbridge-server -p 5001:5001 \
  -v syncbridge_received:/app/received_folder \
  byteninja16/syncbridge server
```

### 3. Start the client (Transferring machine)

```bash
docker run --rm -v ./my_files:/app/files \
  byteninja16/syncbridge client \
  --paths /app/files --ip 10.27.27.150 --port 5001
```

✅ Done! Your files are securely transferred.
(Replace `10.27.27.150` with your server’s LAN IP)

---

## 📚 Documentation

To keep things clear, full guides are split into separate docs:

* [Usage Guide](./docs/usage.md) → Server & client arguments, options explained
* [Examples](./docs/examples.md) → Real-world `docker run` commands
* [Performance Tuning](./docs/tuning.md) → Optimize buffer, threads, retries
* [Advanced Features](./docs/advanced.md) → Resume, ZIP compression, Docker networking

---

## 🔒 Security

* Runs as **non-root user**
* **Checksum verification** (SHA-256) for every transfer
* **Path traversal protection**
* Designed for **local LAN use** (not exposed to the internet by default)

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

