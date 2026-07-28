# 115ED · 客户中心部署说明

**给谁看**：自己用 NAS / VPS 部署 115ED 的用户  
**仓库**：https://github.com/wsx112233/Link115  
**镜像**：`tyer199/115ed`（Docker Hub 公开）

---

## 一句话是什么

115ED 帮你：

1. 用 **CloudDrive2** 扫 115 云盘目录  
2. 在本地生成 **STRM** 小文件  
3. Emby 扫这些 STRM 播放  
4. 有授权码 + 115 Cookie 时，尽量 **302 直链**（少走代理）

**你不用装**：授权中心、MySQL、Redis（那是开发者侧）。

---

## 你需要准备

| 项目 | 说明 |
|------|------|
| 系统 | Linux（Debian / Ubuntu 等），x86 或 arm64 |
| Docker | 已装 Docker + `docker compose` |
| CloudDrive2 | 已登录 115，并有 **API Token**（至少能列目录） |
| Emby | 能访问；媒体库**只挂 STRM 目录** |
| 授权码 | 开发者发给你（没有也能进后台，但 302 用不了） |
| 115 Cookie | 浏览器登录 115 后复制，**只给 302 用** |

建议目录（可改，但要三处一致：compose 挂载、后台本地路径、Emby 挂载）：

```text
/opt/115ed/              # 配置与 compose
/opt/115ed/config.json
/opt/115ed/logs/
/opt/goemby/media/strm/  # STRM 输出
```

---

## 快速部署（约 10 分钟）

### 1. 装 Docker（没有再装）

```bash
curl -fsSL https://get.docker.com | bash
systemctl enable --now docker
docker compose version
```

### 2. 建目录与文件

```bash
mkdir -p /opt/115ed/logs /opt/goemby/media/strm
cd /opt/115ed
```

**`115ed.env`：**

```bash
cat > /opt/115ed/115ed.env <<'EOF'
TZ=Asia/Shanghai
EOF
```

**`config.json`（必须先是文件，再挂载）：**

> 宿主机没有这个文件时，Docker 会建成**目录**，容器起不来。  
> **禁止**只读挂载（不能加 `:ro`），网页要写回配置。

```bash
cat > /opt/115ed/config.json <<'EOF'
{
  "emby_url": "http://127.0.0.1:8096",
  "emby_api_key": "",
  "cookie_115": "",
  "user_agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/126.0.0.0 Safari/537.36",
  "listen_port": ":6090",
  "strm_play_base_url": "",
  "strm_proxy_enabled": false,
  "strm_delete_sync_enabled": false,
  "mappings": [],
  "admin_user": "admin",
  "admin_pass": "CHANGE_ME_ON_FIRST_LOGIN",
  "tg_bot_token": "",
  "tg_chat_id": "",
  "tg_api_url": "https://api.telegram.org",
  "notify_types": ["add", "delete", "play_start", "play_stop"],
  "license_key": "",
  "license_server_url": "https://115.mdjp.eu.org/api/v1/check-heartbeat",
  "sync_schedule": "0 2 * * *",
  "sync_schedule_enabled": false,
  "sync_schedule_mode": "incremental",
  "clouddrive2_watch_enabled": false,
  "clouddrive2_grpc_addr": "127.0.0.1:19798",
  "clouddrive2_token": "",
  "clouddrive2_watch_debounce_ms": 1500
}
EOF
chmod 600 /opt/115ed/config.json
```

**`docker-compose.yml`（与 CloudDrive2 同机推荐 host 网络）：**

```bash
cat > /opt/115ed/docker-compose.yml <<'EOF'
services:
  115ed:
    image: ${IMAGE_115ED:-tyer199/115ed:1.5.1}
    container_name: 115ed
    restart: unless-stopped
    network_mode: host
    env_file:
      - ./115ed.env
    environment:
      TZ: Asia/Shanghai
      115ED_CONFIG: /app/config.json
    volumes:
      - ./config.json:/app/config.json
      - ./logs:/app/logs
      - /opt/goemby/media/strm:/opt/goemby/media/strm
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
    healthcheck:
      test: ["CMD", "wget", "-q", "-O", "-", "http://127.0.0.1:6090/healthz"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 20s
EOF
```

> 不必把 CloudDrive2 的 FUSE 盘挂进 115ED。列目录走 gRPC，不依赖本机网盘挂载。

### 3. 启动

```bash
cd /opt/115ed
IMAGE_115ED=tyer199/115ed:1.5.1 docker compose up -d

docker compose ps
curl -sS http://127.0.0.1:6090/healthz
```

浏览器打开：

```text
http://服务器IP:6090/ui
```

| 项 | 默认 |
|----|------|
| 账号 | `admin` |
| 密码 | `CHANGE_ME_ON_FIRST_LOGIN`（进后台会要求改掉） |

界面资源都在镜像里，**不依赖外网 CDN**。

---

## 首次配置（建议按顺序）

每改一块**先保存**，再测下一块。

1. **改管理员密码**（弱密码会强制改）  
2. **Emby 地址 / ApiKey**（host 网络下常用 `http://127.0.0.1:8096`）  
3. **授权码 + 授权服务器**（开发者给的地址，一般带 `/api/v1/check-heartbeat`）  
4. **115 Cookie**（仅 302；可点检测）  
5. **CloudDrive2**：`127.0.0.1:19798` + Token  
6. **STRM 访问地址**：手机/电视能打开的地址，如 `http://192.168.x.x:6090`  
   - **不要**填 `127.0.0.1`（别的设备播不了）  
7. **路径映射（最容易错）**

| 字段 | 正确 | 错误 |
|------|------|------|
| 源目录 | 云端路径，如 `/115open/mov` | `/CloudNAS/...`、主机绝对路径 |
| 本地 STRM | 容器内路径，如 `/opt/goemby/media/strm` | 没挂进容器的路径 |

建议：用「浏览」选目录 → 保存映射 → 增量同步 → 需要时再全量。

8. **Emby**：只把 STRM 目录挂进 Emby，扫库。  
9. 可选：Telegram、Webhook、定时同步、事件监听。

Webhook 地址示例：

```text
http://服务器IP:6090/api/emby/webhook
```

---

## 常用命令

```bash
cd /opt/115ed

# 状态 / 健康
docker compose ps
curl -sS http://127.0.0.1:6090/healthz

# 日志
docker logs --tail=200 -f 115ed

# 重启 / 停 / 开
docker compose restart
docker compose stop
docker compose start

# 换版本升级（把版本号改成开发者公布的）
IMAGE_115ED=tyer199/115ed:1.5.1 docker compose pull
IMAGE_115ED=tyer199/115ed:1.5.1 docker compose up -d
docker image prune -f
```

升级后若页面异常，可在浏览器**强制刷新**一次（Ctrl+F5）。正常情况资源带版本号会自动更新。

离线包：

```bash
docker load -i 115ed-image.tar
IMAGE_115ED=加载后的标签 docker compose up -d
```

---

## 注意事项（红线）

1. **`config.json` 必须是文件**，启动前建好；不要 `:ro`。  
2. **不要公开**：密码、Cookie、授权码、CD2 Token、完整明文配置。  
3. 求助只用面板里的**脱敏导出 / 脱敏日志**。  
4. 映射源路径用 **`/115open/...`**，不是本机挂载路径。  
5. STRM 播放地址填**局域网 IP 或域名**，别填本机回环。  
6. 默认进程可用 root（方便写挂载）；也可按开发者说明降权到 10001。  
7. 客户**不要**自建授权中心，也不要向别人要授权中心密钥。  
8. 重建容器后，只要 `config.json` 还在挂载里，授权码会保留；若以前被清空过，在面板里再保存一次即可。

---

## 常见问题

| 现象 | 怎么办 |
|------|--------|
| 容器起不来，说 config 是目录 | 删掉误建的目录，重新创建 `config.json` 文件 |
| 网页保存失败 | 去掉 `:ro`；检查宿主文件可写 |
| STRM 写不出 | 检查 STRM 目录权限与挂载路径 |
| 映射 NotFound / 提到 CloudNAS | 源目录改成 `/115open/...` |
| 不能 302 | 查授权状态、Cookie、STRM 里是否有 pickcode、是否开了 302 |
| CD2 列目录失败 | CD2 是否开着、Token、19798、是否 host 网络 |
| Emby 没片 | 是否挂了同一 STRM、是否扫库 |
| 手机页面空白 / 加载失败 | 更新镜像后打开 `/ui`；必要时清站点数据或强制刷新 |
| 升级后还要重填授权码 | 确认挂载的是持久 `config.json`；面板再保存一次授权 |

---

## 简单验收

1. `curl /healthz` 返回 ok  
2. 能登录并改密  
3. 保存映射并完成一次同步  
4. Emby 能播一部  
5. 有授权时尽量走直链  

---

## 反馈时请带这些（打码密钥）

- `docker compose ps`  
- 脱敏后的配置结构  
- 映射**源路径**长什么样（是否 `/115open`）  
- 报错原文（密码/Cookie/Token 打码）  

---

## 文档与镜像

| 内容 | 地址 |
|------|------|
| 本说明（本仓库） | https://github.com/wsx112233/Link115 |
| 客户镜像 | `tyer199/115ed` |
| 管理界面 | `http://IP:6090/ui` |
| 健康检查 | `http://IP:6090/healthz` |

版本号以开发者公布为准；生产请**固定版本标签**，少用 `:latest`。
