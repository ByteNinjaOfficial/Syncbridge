# ⚙️ Performance Tuning — SyncBridge

SyncBridge is optimized for **speed and reliability** out-of-the-box,  
but tuning certain parameters can unlock **gigabit-level throughput** or make it more resilient on weak WiFi.

This guide explains how to tune **buffer size**, **threads**, **timeouts**, and **retry strategies**.

---

## 🔢 Buffer Size

The buffer determines how much data is read/written per transfer operation.  
Larger buffers improve speed on high-bandwidth networks but consume more memory.

| Buffer Size | Bytes        | Best For                 |
| ----------- | ------------ | ------------------------ |
| 1MB         | `1048576`    | Slow WiFi, unstable LAN  |
| 8MB         | `8388608`    | ✅ Default, balanced      |
| 16MB        | `16777216`   | Gigabit LAN, large files |
| 32MB+       | `33554432+`  | High-performance LAN/NAS |

### Example
```bash
docker run --rm -v ./files:/app/files \
  byteninja16/syncbridge client \
  --paths /app/files --ip 10.27.27.100 --buffer 16777216
````

---

## 🧵 Threads

Threads control **parallel file transfers**.

* More threads = better performance on **many small files**.
* Fewer threads = better for **one or two huge files**.

| Threads | Best For                               |
| ------- | -------------------------------------- |
| 1       | Single large file (e.g., ISO, VM)      |
| 4       | ✅ Default, mixed workloads             |
| 8       | Many small files, faster aggregation   |
| 12+     | Thousands of tiny files (logs, images) |

### Example

```bash
docker run --rm -v ./data:/app/files \
  byteninja16/syncbridge client \
  --paths /app/files --ip 10.27.27.100 --threads 8
```

---

## ⏱️ Timeouts

Timeouts define how long SyncBridge waits before assuming the connection is dead.

| Timeout (seconds) | Use Case                        |
| ----------------- | ------------------------------- |
| 30–60             | ✅ Stable LAN                    |
| 120–300           | Weak WiFi, intermittent         |
| 600+              | Very large files, slow disk I/O |

### Example

```bash
docker run -d -p 5001:5001 \
  byteninja16/syncbridge server --timeout 300
```

---

## 🔄 Retry Strategy

Retries help recover from temporary network issues.

| Retries | Best For                   |
| ------- | -------------------------- |
| 0       | Perfect LAN                |
| 3       | ✅ Default                  |
| 10      | Weak WiFi or powerline LAN |
| 20+     | Very unstable connections  |

### Example

```bash
docker run --rm -v ./backup:/app/files \
  byteninja16/syncbridge client \
  --paths /app/files --ip 10.27.27.100 --retries 10
```

---

## ⚡ Recommended Tuning Profiles

### 🏠 Home LAN (WiFi)

* `--buffer 8388608` (8MB)
* `--threads 4`
* `--retries 5`
* `--timeout 120`

### 🖧 Office Gigabit LAN

* `--buffer 16777216` (16MB)
* `--threads 8`
* `--retries 3`
* `--timeout 60`

### 📡 Weak/Unstable Networks

* `--buffer 1048576` (1MB)
* `--threads 2`
* `--retries 20`
* `--timeout 300`

---

## 🛠️ Debugging Performance Issues

If transfers seem slow:

1. **Check hardware limits** → HDDs, SSDs, and network adapters can bottleneck.
2. **Experiment with buffer size** — too small = overhead, too big = memory waste.
3. **Adjust threads** — too many = overhead, too few = under-utilization.
4. **Check CPU usage** → compression (`--zip`) can be CPU-heavy.
5. **Test without Docker** → isolate whether Docker volume mounting is the bottleneck.

---

## ✅ Quick Checklist

* [ ] Use `--threads` for many small files.
* [ ] Increase `--buffer` for large files / fast LAN.
* [ ] Tune `--timeout` + `--retries` for weak WiFi.
* [ ] Always benchmark on your actual LAN before large transfers.

---