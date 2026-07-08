# Link115 / 115 客户中心 Docker 部署教程

本文面向普通用户，按步骤部署 115 客户中心，用于 CloudDrive2 生成 STRM、Emby 播放接管、115 直链 302 播放、Webhook 和通知。

## 1. 准备

你需要：

- 一台已安装 Docker 和 Docker Compose 的服务器
- 已部署并可访问的 Emby
- 已挂载到服务器本地的 CloudDrive2 目录
- 授权码、115 Cookie、Emby API Key
- 可选：域名、HTTPS、Telegram Bot

建议部署目录使用 `/opt/115ed`。

## 2. 创建目录

```bash
mkdir -p /opt/115ed/logs /opt/115ed/media/strm
cd /opt/115ed
```

目录用途：

- `/opt/115ed/config.json`：主配置文件，包含账号、Cookie、授权码等敏感信息
- `/opt/115ed/logs`：日志目录
- `/opt/115ed/media/strm`：STRM 输出目录

不要把 `config.json` 发给别人。

## 3. 创建配置文件

创建 `config.json`：

```bash
nano /opt/115ed/config.json
```

写入基础配置：

```json
{
  "admin_user": "admin",
  "admin_pass": "请改成强密码",
  "listen_port": ":6090",
  "emby_url": "",
  "emby_api_key": "",
  "cookie_115": "",
  "license_key": "",
  "strm_play_base_url": "",
  "sync_schedule_enabled": false,
  "sync_schedule": "0 2 * * *",
  "sync_schedule_mode": "incremental",
  "mappings": []
}
```

首次启动后，大部分配置可以在网页后台继续填写并保存。

## 4. 创建 Docker Compose

创建 `docker-compose.yml`：

```bash
nano /opt/115ed/docker-compose.yml
```

写入：

```yaml
services:
  115ed:
    image: tyer199/115ed:latest
    container_name: 115ed
    restart: unless-stopped
    environment:
      TZ: Asia/Shanghai
      115ED_CONFIG: /app/config.json
    ports:
      - "6090:6090"
    volumes:
      - ./config.json:/app/config.json
      - ./logs:/app/logs
      - ./media/strm:/opt/115kf/media/strm
      - /你的CloudDrive2挂载目录:/media/CloudDrive:ro
```

把 `/你的CloudDrive2挂载目录` 改成服务器上的真实 CloudDrive2 挂载路径，例如：

```text
/mnt/CloudDrive
```

## 5. 启动

```bash
cd /opt/115ed
docker compose up -d
docker logs -f 115ed
```

看到类似下面内容说明已启动：

```text
115ED listening on :6090
```

浏览器打开：

```text
http://服务器IP:6090
```

或：

```text
http://服务器IP:6090/ui
```

登录账号和密码来自 `config.json` 里的 `admin_user`、`admin_pass`。首次登录后请改成强密码。

## 6. 首次配置顺序

进入 115 客户中心后，建议按这个顺序配置：

1. 服务连接配置：填写 Emby 地址和 Emby API Key
2. 授权与凭证：填写授权码和 115 Cookie
3. STRM 配置：填写 STRM 播放基地址，按需开启 302 播放
4. 路径映射管理：添加 CloudDrive2 源目录到 STRM 输出目录的映射
5. 手动同步：先跑一次增量同步测试，再根据需要执行全量同步
6. Emby：把 STRM 输出目录加入媒体库并扫描

STRM 播放基地址必须是播放器能访问到的地址，例如：

```text
https://你的域名
```

或：

```text
http://服务器IP:6090
```

不要填 `127.0.0.1`、`localhost`、`172.17.0.1`。这些地址对手机、电视和播放器通常不可用。

## 7. 路径映射示例

如果 Docker Compose 中这样挂载：

```yaml
- /mnt/CloudDrive:/media/CloudDrive:ro
- ./media/strm:/opt/115kf/media/strm
```

后台路径映射可以填写：

```text
CloudDrive2 源目录：/media/CloudDrive/电影
本地 STRM 路径：/opt/115kf/media/strm/电影
```

如果 Emby 也是 Docker 部署，需要让 Emby 挂载同一批 STRM 文件，例如：

```yaml
volumes:
  - /opt/115ed/media/strm:/strm
```

然后在 Emby 媒体库中添加：

```text
/strm
```

## 8. Emby Webhook

Webhook 地址：

```text
http://服务器IP:6090/api/emby/webhook
```

使用域名时：

```text
https://你的域名/api/emby/webhook
```

Emby 通知建议勾选：

- 媒体入库
- 媒体删除
- 播放开始
- 播放停止

Webhook 用于同步媒体变化、播放接管和播放记录，不配置也可以手动同步。

## 9. 更新

```bash
cd /opt/115ed
docker compose pull
docker compose up -d
docker logs -f 115ed
```

更新前建议备份：

```bash
cp /opt/115ed/config.json /opt/115ed/config.json.bak
```

## 10. 常用命令

```bash
docker ps
docker logs -f 115ed
docker logs --tail 100 115ed
docker compose restart
docker compose down
```

检查 STRM 数量：

```bash
find /opt/115ed/media/strm -type f -name "*.strm" | wc -l
```

查看某个 STRM 内容：

```bash
cat "/opt/115ed/media/strm/影片名/影片名.strm"
```

STRM 里面应该是播放器能访问的 Link115 播放地址。

## 11. 常见问题

### 后台打不开

检查容器和端口：

```bash
docker ps
docker logs --tail 100 115ed
```

同时确认服务器防火墙和云服务器安全组已放行 `6090` 端口。

### 115 Cookie 失效

表现通常是同步失败、取链失败或 302 播放回退。重新获取 115 Cookie 后，在后台保存即可。Cookie 不要频繁检测，避免触发 115 风控。

### 播放器无法播放

优先检查 STRM 播放基地址是否能被播放器访问。不要把内网 Docker 地址、`localhost` 或 `127.0.0.1` 写进 STRM。

如果日志显示 `302 播放回退本地中转`，说明暂时没有取得可用 115 直链，程序会自动走回退机制。后续缓存命中后会优先 302。

### Emby 没扫到影片

确认三件事：

- STRM 文件已经生成
- Emby 媒体库挂载的是同一批 STRM 文件
- Emby 已完成媒体库扫描

### 修改配置后不生效

网页后台保存后一般会立即生效。直接修改 `config.json` 后，请重启容器：

```bash
docker compose restart
```

## 12. 安全提醒

- `config.json` 包含 Emby API Key、115 Cookie、授权码、Telegram Token，不要公开
- 后台密码必须改强密码
- 生产环境建议使用 HTTPS 域名访问
- 如果只通过反向代理访问后台，可以把端口绑定到 `127.0.0.1`
- 如果播放器需要直连 `6090`，不要只绑定本机地址

部署完成后，普通使用只需要在后台维护授权码、115 Cookie、路径映射和同步任务即可。
