# 115ED Docker 部署（中文速查）

完整说明见同目录 **[README.md](./README.md)**。

## 最短路径

```bash
mkdir -p /opt/115ed/logs /opt/goemby/media/strm
cd /opt/115ed
# 准备 115ed.env、config.json、docker-compose.yml（见 README）
IMAGE_115ED=tyer199/115ed:1.5.1 docker compose up -d
curl -sS http://127.0.0.1:6090/healthz
# 浏览器：http://IP:6090/ui
```

## 常用命令

```bash
cd /opt/115ed
docker compose ps
docker logs --tail=100 -f 115ed
docker compose restart
IMAGE_115ED=tyer199/115ed:1.5.1 docker compose pull
IMAGE_115ED=tyer199/115ed:1.5.1 docker compose up -d
```

## 记住三点

1. 先有 **config.json 文件**，再挂载（禁止 `:ro`）  
2. 映射源用 **`/115open/...`**  
3. STRM 播放地址用 **局域网 IP/域名**，不要 `127.0.0.1`  
