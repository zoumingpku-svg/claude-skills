---
name: boox-send
description: Send files to the user's Boox e-reader (MaxLumi2) over the local network. Use when the user asks to send/transfer/push files, documents, ebooks, or content to their Boox device, e-reader, or electronic book. Also use when the user mentions "传到电子书", "发送到Boox", "boox", or "maxlumi".
---

# Boox Send

通过 BOOX Drop 局域网服务将文件发送到用户的 Boox MaxLumi2 电子书设备。

## 设备信息

| 项目 | 值 |
|------|-----|
| 设备型号 | MaxLumi2 |
| 设备 ID | `00:0a:f5:e9:d5:f4` |
| 默认 IP | `192.168.3.60:8085`（DHCP 动态分配，每次使用前务必验证） |
| 内网服务 | BOOX Drop（浏览器文件传输） |

## 操作流程

### 1. 验证设备可达（必须）

发送文件前，**必须**先用 `/api/ping` 确认设备在线。如果设备 IP 发生变化，用 `/api/device` 获取新 IP。

```
curl -s http://192.168.3.60:8085/api/ping
# 预期返回: ok
```

若 ping 失败，尝试 `/api/device` 或提示用户在 Boox 设备上确认 BOOX Drop 服务已开启。

### 2. 准备内容并上传

上传 API：`POST /api/storage/upload`

参数：
- `file`：文件（multipart/form-data）
- `dir`：目标目录，留空则存入默认路径 `/storage/emulated/0/Books/`

**必须使用 Python requests 库**（curl 方式会返回 500，原因未知）：

```python
import requests

with open("<本地文件绝对路径>", "rb") as f:
    files = {"file": ("<目标文件名>", f.read(), "text/markdown")}
    data = {"dir": ""}
    resp = requests.post("http://<BOOX_HOST>/api/storage/upload", files=files, data=data)
    print(resp.status_code, resp.text)
```

成功响应：
```json
{"code":0,"message":"/storage/emulated/0/Books/<文件名>","successful":true}
```

> 文件名中的中文等 Unicode 字符正常保留；如有乱码不影响实际使用。

### 3. 结果确认

上传成功后告知用户：
- 文件名和在设备上的存储路径
- 用户可在 Boox 设备的 **Books（书库）** 目录中找到该文件，直接用内置阅读器打开

## 约束

- **禁止使用 curl** 上传文件——已验证 curl 构造的 multipart 请求会被 BOOX Drop 服务端拒绝（500），必须用 Python `requests` 库
- **禁止使用 WebSocket 协议**——HTTP POST 直接上传已验证可用，无需先经过 WebSocket 握手
- **文件较大时**（>10MB）考虑先压缩或用分片；一般文档/电子书直接上传即可
- **每次操作前必须 ping**——设备 IP 由 DHCP 分配，可能发生变化
