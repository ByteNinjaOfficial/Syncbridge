# Usage Guide — SyncBridge

This document explains all available **commands, arguments, and options** for SyncBridge.  
Whether you’re a beginner or power user, this guide will help you run servers and clients effectively.

---

## 🌍 Global Arguments

These options work for **both server and client**.

| Argument    | Type    | Default         | Description               | Example             |
| ----------- | ------- | --------------- | ------------------------- | ------------------- |
| `--help`    | Flag    | -               | Show help message         | `--help`            |
| `--buffer`  | Integer | `8388608` (8MB) | Buffer size in bytes      | `--buffer 16777216` |
| `--timeout` | Integer | `60`            | Socket timeout in seconds | `--timeout 300`     |

---

## 🖥️ Server Mode

Run SyncBridge in **server mode** to receive files.  
By default, the server listens on `0.0.0.0:5001` and stores files in `/app/received_folder`.

### Arguments

| Argument | Type    | Default           | Required | Description        |
| -------- | ------- | ----------------- | -------- | ------------------ |
| `--host` | String  | `0.0.0.0`         | Optional        | IP to bind server  |
| `--port` | Integer | `5001`            | Optional        | Port to listen on  |
| `--dest` | String  | `received_folder` | Optional        | Destination folder |

### Examples

```bash
# Start server on default port
docker run -d -p 5001:5001 byteninja16/syncbridge server

# Start on custom port
docker run -d -p 8080:8080 byteninja16/syncbridge server --port 8080

# Save to custom destination
docker run -d -p 5001:5001 \
  -v /host/received:/app/important_files \
  byteninja16/syncbridge server --dest /app/important_files
````

---

## 📤 Client Mode

Run SyncBridge in **client mode** to send files.
You must specify the server’s **IP** and one or more **paths** to transfer.

### Arguments

| Argument     | Type    | Default     | Required | Description               |
| ------------ | ------- | ----------- | -------- | ------------------------- |
| `--paths`    | List    | -           | ✅ Yes    | Files/directories to send |
| `--ip`       | String  | `127.0.0.1` | ✅ Yes    | Server IP                 |
| `--port`     | Integer | `5001`      | Optional        | Server port               |
| `--threads`  | Integer | `4`         | Optional        | Transfer threads (1–16)   |
| `--retries`  | Integer | `3`         | Optional        | Retry attempts            |
| `--name`     | String  | Auto        | Optional        | Custom session name       |
| `--resume`   | String  | -           | Optional        | Resume session            |
| `--zip`      | Flag    | False       | Optional        | Enable ZIP compression    |
| `--zip-name` | String  | Auto        | Optional        | Custom ZIP filename       |

### Examples

```bash
# Basic transfer
docker run --rm -v ./files:/app/files \
  byteninja16/syncbridge client \
  --paths /app/files --ip 10.27.27.100

# Multiple paths
docker run --rm -v ./data:/app/data \
  byteninja16/syncbridge client \
  --paths /app/data/docs /app/data/images \
  --ip 10.27.27.100

# High-performance transfer
docker run --rm -v ./files:/app/files \
  byteninja16/syncbridge client \
  --paths /app/files --ip 10.27.27.100 \
  --threads 8 --buffer 16777216

# Reliable transfer with retries
docker run --rm -v ./files:/app/files \
  byteninja16/syncbridge client \
  --paths /app/files --ip 10.27.27.100 \
  --retries 10 --timeout 300

# ZIP compression before sending
docker run --rm -v ./project:/app/files \
  byteninja16/syncbridge client \
  --paths /app/files --ip 10.27.27.100 --zip
```

---

## 🔑 Quick Notes

* Always **mount volumes** (`-v`) to provide access to files.
* Replace `10.27.27.100` with the **server’s LAN IP**.
* Use `--resume` with the same `--name` to continue an interrupted session.
* Larger buffers + more threads = faster transfers (see [tuning](./tuning.md)).

---