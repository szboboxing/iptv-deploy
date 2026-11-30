# iptv-deploy

自托管 IPTV 直播源聚合服务的 Docker 部署方案：一份 `docker-compose.yml` 起服务，自动抓取 CCTV / 卫视 / 地方台 / 体育赛事，产出 M3U/TXT 订阅，自带频道管理后台与网页播放器。

- 部署编排：[docker-compose.yml](docker-compose.yml)（已在飞牛 fnOS / Debian 系 NAS 上实测通过）
- 上游源码镜像：[upstream/](upstream)（GPL-3.0，见 [upstream/LICENSE](upstream/LICENSE)）
- 本仓只做「部署 + 文档 + 源码快照」，不是上游的官方仓库，问题优先反馈给上游作者

## 特性

- 抓取央视、卫视、地方台、IPTV 单播源，自动校验可用性并去重
- 内置体育赛事、EPG 节目单，按小时自动更新
- 自带管理后台：频道增删改、分组、屏蔽规则、别名合并、配置导入导出
- 自带网页播放器，浏览器里直接看
- 输出标准 M3U / TXT 订阅，可直接喂给电视盒子、PotPlayer、VLC、Emby 等

## 快速开始

### 1. 准备目录

```bash
mkdir -p /vol1/1000/docker/iptv/data   # 换成你自己的路径
cd /vol1/1000/docker/iptv
```

把本仓的 `docker-compose.yml` 放进去。

### 2. 改密码

编辑 `docker-compose.yml`，把 `mpass=change-me` 换成你自己的密码（建议 8 位以上，字母数字混合）。不设密码就留空，但公网暴露时强烈建议设。

### 3. 启动

```bash
docker compose up -d
```

首次启动会从公网抓取频道，**通常 3~5 分钟**。期间访问页面可能显示「获取失败」或空列表，属于正常现象，等数据目录里生成 `interface.txt` 后就绪。

### 4. 访问

假设密码是 `YOURPASS`，地址是 `http://NAS_IP:1905`：

| 用途 | 地址 |
| --- | --- |
| 管理后台 | `http://NAS_IP:1905/YOURPASS/admin` |
| 网页播放器 | `http://NAS_IP:1905/YOURPASS/player` |
| M3U 订阅 | `http://NAS_IP:1905/YOURPASS/` |
| TXT 订阅 | `http://NAS_IP:1905/YOURPASS/interface.txt` |

不设密码时去掉 `/YOURPASS` 这一段，管理后台就是 `http://NAS_IP:1905/admin`。

> 注意：管理后台路径固定为 `admin`，访问 `/<密码>/admin` 才能进；只访问根路径拿到的是订阅列表（M3U），不是后台页面。

## 环境变量

| 变量 | 说明 | 默认 / 示例 |
| --- | --- | --- |
| `mpass` | 访问密码前缀，空=不设防 | `change-me` |
| `mport` | 容器内监听端口，必须与端口映射一致 | `1905` |
| `mhost` | 外部访问地址，用于生成订阅链接 | `http://192.168.1.100:1905` |
| `mdataDir` | 数据目录（容器内） | `/iptv/data` |
| `mrateType` | 画质：2 标清 / 3 高清 / 4 蓝光 | `3` |
| `menableHDR` | 是否启用 HDR | `true` |
| `menableH265` | 是否优先 H265 原画 | `true` |
| `mupdateInterval` | 节目信息更新间隔（小时） | `6` |
| `mbrowserConcurrency` | 并发无头 Chromium 数，内存小的机器设 1 | `1` |
| `muserId` / `mtoken` | 咪咕账号（可选，留空为游客模式） | 空 |

完整变量说明见上游 [docker-compose.yml](upstream/docker-compose.yml) 注释与 [upstream/README.md](upstream/README.md)。

## 数据与备份

所有配置、缓存、生成结果都在 `./data`：

- `interface.txt`：生成的频道清单（订阅源）
- `epg-cache/`：节目单缓存
- `alerts-state.json`、`external-sources.json` 等：后台配置

备份直接打包整个 `data` 目录；迁移到新机器时把 `data` 一起搬走，配置不丢。容器重建、升级镜像都不影响数据。

## 升级

```bash
docker compose pull
docker compose up -d
```

只 `restart` 不会切到新镜像，必须 `pull` 后 `up -d` 重建容器。

## 常见问题

**访问根路径返回 403「身份认证失败」**
设置了 `mpass` 但访问时没带密码前缀。改成 `http://IP:1905/密码/...`。

**`/密码/` 打开是一堆 m3u 文本，不是后台页面**
根路径设计上就是订阅输出，后台在 `/密码/admin`，播放器在 `/密码/player`。

**启动后一直「获取失败」或列表为空**
首次抓取还没跑完（3~5 分钟），看日志确认：

```bash
docker logs -f iptv
```

日志出现频道更新完成、`interface.txt` 生成后即正常。

**内存吃满、机器卡顿**
把 `mbrowserConcurrency` 设为 `1`；仍吃紧就再关掉不需要的内容源（见上游 README 的 `mblank` / `menable*` 开关）。

**改了密码不生效**
改完 `mpass` 要 `docker compose up -d` 重建容器，不是 `restart`。

**端口占用**
改 `ports` 左侧（宿主机端口）即可，`mport` 保持 `1905`；同时把 `mhost` 里的端口改掉。

## 公网访问建议

- 必须设 `mpass`，或只在内网/VPN 访问
- 前面加一层反向代理做 HTTPS（Nginx / Caddy / 飞牛反代均可）
- 只在路由器上转发需要的端口，别把 1905 无脑暴露

## 上游与许可

- 上游项目：<https://github.com/akiralereal/iptv>
- 上游镜像：<https://hub.docker.com/r/akiralereal/iptv>
- 本仓 `upstream/` 是上游 `main` 分支 v5.3.0 的源码快照，遵循 **GPL-3.0-only**，版权归上游作者所有，改动请遵守 GPL 条款并保留原许可文件
- 本仓自有的部署文件（`docker-compose.yml`、本文档）可自由取用，无需署名
- 仅供学习与自用，请遵守当地法律与版权规定，不要用于商业用途
