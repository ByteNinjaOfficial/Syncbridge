
# 📂 Real World Examples — SyncBridge

This guide shows **practical scenarios** where SyncBridge shines.  
Each example includes the **server setup** and the **client command**.

---

## 🖥️ Example 1 — Simple File Transfer

Send a folder from one machine to another on the same LAN.

### Server (receiver)
```bash
docker run -d --name syncbridge-server -p 5001:5001 \
  -v /host/downloads:/app/received_folder \
  byteninja16/syncbridge server
````

### Client (sender)

```bash
docker run --rm -v ./project:/app/files \
  byteninja16/syncbridge client \
  --paths /app/files --ip 10.27.27.100
```

✅ The `project/` folder is now transferred to `/host/downloads`.

---

## ⚡ Example 2 — High-Performance Transfer

For **gigabit LANs** or transferring **huge data**, increase buffer and threads.

```bash
docker run --rm -v ./bigdata:/app/files \
  byteninja16/syncbridge client \
  --paths /app/files --ip 10.27.27.100 \
  --threads 8 --buffer 16777216
```

---

## 🔄 Example 3 — Resume Interrupted Transfer

If your transfer is cut off (e.g., laptop sleep, WiFi drop), resume it. Please note that the resume function only works correctly when the correct transfer name is provided.

```bash
# Start with session name
docker run --rm -v ./files:/app/files -v ./logs:/app/logs \
  byteninja16/syncbridge client \
  --paths /app/files --ip 10.27.27.100 --name "backup_20250829"

# Resume later
docker run --rm -v ./files:/app/files -v ./logs:/app/logs \
  byteninja16/syncbridge client \
  --resume "backup_20250829" --ip 10.27.27.100
```

---

## 📦 Example 4 — Send Compressed Files

Save bandwidth by compressing files into a single `.zip` before transfer.Please note that both `--zip` and `--zip-name` options compress the data. If only `--zip` is used, the system automatically assigns a filename—typically based on the current year, date, and time. To specify a custom filename for the zip file, use the `--zip-name` option.

```bash
docker run --rm -v ./reports:/app/files \
  byteninja16/syncbridge client \
  --paths /app/files --ip 10.27.27.100 --zip-name reports_backup.zip
```

---

## 🖧 Example 5 — Custom Server Configuration

Run the server on a custom port with increased timeout.

```bash
docker run -d -p 8080:8080 \
  -v /host/data:/app/received_folder \
  byteninja16/syncbridge server \
  --host 0.0.0.0 --port 8080 --buffer 16777216 --timeout 120
```

---

## 🛡️ Example 6 — Safe LAN Backup

Perform a **nightly backup** of documents to another machine.

```bash
docker run --rm -v ~/Documents:/app/files \
  byteninja16/syncbridge client \
  --paths /app/files --ip 10.27.27.50 --zip --name nightly_docs
```

---

## 🌐 Example 7 — Cross-Platform Transfer

* Sender: **Windows**
* Receiver: **Linux NAS**

```powershell
# Windows PowerShell (client)
docker run --rm -v "C:\Users\me\Videos:/app/files" `
  byteninja16/syncbridge client `
  --paths /app/files --ip 10.27.27.200
```

```bash
# Linux server
docker run -d -p 5001:5001 \
  -v /mnt/nas/videos:/app/received_folder \
  byteninja16/syncbridge server
```

---

## 👥 Example 8 — Multi-User Setup

Multiple clients can send to the same server (files are placed in subfolders).

```bash
# Client 1
docker run --rm -v ./alice:/app/files \
  byteninja16/syncbridge client \
  --paths /app/files --ip 10.27.27.100 --name user1_upload

# Client 2
docker run --rm -v ./bob:/app/files \
  byteninja16/syncbridge client \
  --paths /app/files --ip 10.27.27.100 --name user2_upload
```

---

## 🛠️ Example 9 — Automation with Scripts

Add SyncBridge to your daily backup script.

**backup.sh**

```bash
#!/bin/bash
DATE=$(date +%Y%m%d)

docker run --rm -v ~/Projects:/app/files \
  byteninja16/syncbridge client \
  --paths /app/files --ip 10.27.27.50 --zip --name project_backup_$DATE
```

Run with:

```bash
bash backup.sh
```

---

## ✅ Best Practices

* Use `--threads` and `--buffer` for performance tuning.
* Always set `--name` for important transfers → makes resuming possible.
* Mount host paths with `-v` to ensure files persist.
* Avoid running server as `root` — Docker image defaults to a safe non-root user.

---