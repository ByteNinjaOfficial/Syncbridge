# 🔒 Security Guide — SyncBridge

SyncBridge is designed with a **LAN-first, security-conscious architecture**.  
This document explains the built-in protections and recommended best practices.

---

## 🐳 Dockerized Security

- **Runs as a non-root user** inside the container  
  → Minimizes risk even if the container is compromised.  

- **Isolated filesystem**  
  → Only folders you `-v` mount are accessible.  

- **No external dependencies**  
  → Fewer attack vectors compared to Python environments or system packages.  

---

## 🧾 Integrity Checks

Every transferred file is verified using **SHA-256 checksums**:  
- Sender computes checksum before transfer.  
- Receiver verifies checksum after transfer.  
- Any mismatch → transfer is rejected.  

✅ Protects against data corruption.  
✅ Guarantees **bit-for-bit integrity**.  

---

## 🚫 Path Traversal Protection

- SyncBridge prevents malicious file paths like `../../etc/passwd`.  
- Files are always stored **inside the configured destination folder**.  
- Safer when receiving files from untrusted sources.  

---

## 🌐 Network Model

⚠️ **Important**: SyncBridge is designed for **local networks (LAN)**, not the public internet.  

- No encryption (to keep LAN transfers blazing fast).  
- Assumes trusted LAN environment (home/office).  

If you need remote transfers:  
- Use a **VPN** (e.g., WireGuard, Tailscale).  
- Or tunnel traffic with **SSH**.  

---

## 🛡️ Recommended Docker Run Flags

1. Run with **limited access**:  
```bash
docker run -d --name syncbridge-server \
  --user 1000:1000 \
  -v /safe/data:/app/received_folder \
  -p 5001:5001 \
  byteninja16/syncbridge server
````

* `--user 1000:1000` → maps to a non-root host user.
* `-v /safe/data:/app/received_folder` → restricts access to a single directory.

---

## 🔑 Best Practices

✅ **Keep it LAN-only** (don’t expose ports to the internet).
✅ **Mount only necessary folders** (`-v` volumes).
✅ **Use VPN** if transferring over WAN.
✅ **Monitor Docker logs** (`docker logs syncbridge-server`).
✅ **Rotate received folders** if multiple users are sending files.

---

## ❌ What Not to Do

* Don’t run with `--privileged`.
* Don’t mount `/` or sensitive system folders.
* Don’t forward ports to the public internet without a VPN.

---

## 🔍 Security Checklist

* [ ] Running as **non-root user**
* [ ] Bound only to **LAN IP** (e.g., `10.27.x.x` or `192.168.x.x`)
* [ ] Limited **volume mounts**
* [ ] **Checksum verification enabled** (default)
* [ ] VPN in place if using across networks

---

## ✅ TL;DR

SyncBridge is **secure by default** for **LAN use** inside Docker.
With basic Docker hygiene + a VPN, it can also be used safely across remote locations.

---