# pgAdmin 4（社区打包版）— TerraMaster TOS 7 Docker 应用

> **非官方声明**：本应用（App ID: `lfy-pgadmin`，发布者：`LFY`）由第三方开发者基于开源项目 **pgAdmin 4（PostgreSQL License）** 打包适配 TerraMaster TOS 7，**非官方出品**（Unofficial third-party package based on the open-source pgAdmin 4 project, PostgreSQL License）。
>
> - 上游开源仓库：<https://github.com/pgadmin-org/pgadmin4>（PostgreSQL License）
> - 上游官方文档：<https://www.pgadmin.org/docs/pgadmin4/latest/container_deployment.html>
> - 官方容器镜像：`dpage/pgadmin4:9.20.0`（Docker Hub，支持 `linux/amd64` 与 `linux/arm64`，`config.ini` 版本号 `9.20.0` 与镜像标签完全一致）
> - **原样分发声明**：本打包工程仅原样引用上游 Docker Hub 官方镜像 `dpage/pgadmin4:9.20.0`，**未对上游源码或镜像内容进行任何修改、重新编译或二次封装**。

## 简介

pgAdmin 4 是面向 PostgreSQL 的开源自托管 Web 管理与 SQL 开发平台，内置 PostgreSQL 14–19 命令行工具集（`psql`、`pg_dump`、`pg_restore`），所有服务器连接定义、查询脚本与配置均保存在您的本地 TerraMaster NAS 中：

- 完整的 PostgreSQL 数据库对象树浏览、Schema / 索引 / 角色 / 权限可视化管理
- 功能强大的 SQL Query Tool、图形化 EXPLAIN 执行计划分析与 ER 图设计器
- 内置服务器仪表盘实时监控、一键备份与恢复（`pg_dump` / `pg_restore`）
- 轻量 Alpine 容器运行，零外部元数据库依赖，支持 100% 离线启动

## 认证模式取舍与安全警告（重要）

### 1. 为何默认选用桌面模式（Desktop Mode）+ 零硬编码密码引导

在 TerraMaster TOS 7 开箱即用体验与安全红线（严禁硬编码默认密码、严禁向日志输出明文密码）之间，本包选用 **桌面模式（`PGADMIN_CONFIG_SERVER_MODE=False` + `PGADMIN_CONFIG_MASTER_PASSWORD_REQUIRED=False`）**：

- **开箱即用**：安装完成后打开 `http://<NAS-IP>:18050` 即可直接进入管理界面，无登录拦截墙，也不存在硬编码弱密码或把初始明文密码打印到容器日志的风险。
- **零硬编码凭据的首次引导**：上游 `/entrypoint.sh` 在首次初始化 `/var/lib/pgadmin/pgadmin4.db` 时仍会校验 `PGADMIN_DEFAULT_EMAIL` / `PGADMIN_DEFAULT_PASSWORD` 非空。本包通过轻量 `/bin/sh -ec` 入口包装器，仅当 `pgadmin4.db` 尚不存在且用户未提供 `PGADMIN_DEFAULT_EMAIL` 时，在内存中调用 `/venv/bin/python3 -c 'import secrets; print(secrets.token_urlsafe(24))'` 生成一次性 CSPRNG 随机密码传给 `/entrypoint.sh`（绝不写死、绝不输出至日志），随后 `exec /entrypoint.sh` 完成初始化。

### 2. 安全风险警告（切勿直接暴露公网）

> **⚠️ 安全警告**：默认桌面模式（`SERVER_MODE=False`）下 **无登录认证界面，且启用了内置 PSQL 终端工具**，**仅供受信任局域网内的个人/单用户使用**！
>
> - **严禁直接将端口 `18050` 暴露至公网或不受信任的多人网络**。
> - 如需在共享局域网或公网使用，请务必采用以下两种方案之一：
>   1. **前置带身份认证的 HTTPS 反向代理**（如结合 Authelia / HTTP Basic Auth + TLS）。
>   2. **切换为多用户服务器模式（Server Mode）并配置 HTTPS 反向代理**（步骤见下）。

### 3. 切换至多用户服务器模式（Server Mode）与 HTTPS 反向代理

如需开启多用户邮箱/密码登录认证，请在 **全新空数据目录**（卸载保留数据不适用——若已初始化桌面模式，请先备份并清空或重建 `/Volume<N>/DockerAppData/lfy-pgadmin/data`）上调整以下环境变量并重启容器：

1. 将 `PGADMIN_CONFIG_SERVER_MODE=True`（如需主密码保护已存数据库密码，可将 `PGADMIN_CONFIG_MASTER_PASSWORD_REQUIRED=True`）。
2. 设置您的管理员登录邮箱与密码（推荐文件密文方式，切勿使用弱口令）：
   - `PGADMIN_DEFAULT_EMAIL=<您的真实管理员邮箱>`
   - `PGADMIN_DEFAULT_PASSWORD_FILE=/path/to/secret_file`（或直接在受控的 TOS 容器环境变量面板设置 `PGADMIN_DEFAULT_PASSWORD`）
3. 配合 **HTTPS 反向代理**（Nginx / Caddy / Traefik / TOS 反向代理，启用 WebSocket 转发）时，添加以下反代头信任变量并透传 `X-Forwarded-For`、`X-Forwarded-Host`、`X-Forwarded-Proto`：
   - `PGADMIN_CONFIG_PROXY_X_HOST_COUNT=1`
   - `PGADMIN_CONFIG_PROXY_X_PROTO_COUNT=1`

## 非 root（`5050:5050`）与 100% 离线架构设计

本包严格遵循 TerraMaster TOS 7 非 root 安全规范与 100% 离线启动要求，针对上游源码中的 4 处关键行为进行了精准适配：

1. **为何必须使用 `user: "5050:5050"`（而非 `1000:1000`）**：
   - 上游 `Dockerfile` 创建了专用非 root 用户 `pgadmin`（UID `5050`），并将 `/pgadmin4/config_distro.py`（权限 `0664`）与 `/run/pgadmin`（权限 `0775`）属主设为 `5050:0`。
   - 若使用 `user: "1000:1000"`，启动阶段 `/entrypoint.sh` 向 `/pgadmin4/config_distro.py` 写入 `PGADMIN_CONFIG_*` 时将立即触发 `Permission denied` 失败退出。
   - 使用 `user: "5050:5050"` 既与 `/pgadmin4/config_distro.py`、`/run/pgadmin` 的所有者 UID `5050` 完全匹配，又避免使用 GID `0`；同时 TOS 7 安装阶段按 §9.6.1 自动对 `./data`（`/Volume<N>/DockerAppData/lfy-pgadmin/data`）执行 `chown` 至 UID `5050`，全程零权限报错。
2. **禁用 Postfix 消除 root `sudo`（`PGADMIN_DISABLE_POSTFIX=1`）**：
   - 上游 `/entrypoint.sh` 在未设置 `PGADMIN_DISABLE_POSTFIX` 时会执行 `sudo /usr/sbin/postfix start` 启动 root 邮件守护进程。显式设置 `PGADMIN_DISABLE_POSTFIX=1` 可彻底跳过 `sudo` 与 Postfix，实现纯净最小权限运行。
3. **非特权端口与 IPv4 兼容监听**：
   - 上游默认绑定 `[::]:80`（特权端口 80 且依赖 IPv6）。本包显式设置 `PGADMIN_LISTEN_ADDRESS=0.0.0.0` 与 `PGADMIN_LISTEN_PORT=8080`（宿主机映射 `18050:8080`），兼容纯 IPv4 Docker 网桥且无需任何特权能力。
4. **100% 离线洁净启动**：
   - `PGADMIN_CONFIG_UPGRADE_CHECK_ENABLED=False`：关闭启动时访问 `pgadmin.org/versions.json` 的在线版本检查。
   - `PGADMIN_CONFIG_SHOW_GRAVATAR_IMAGE=False`：关闭外网 Gravatar 头像请求。
   - `PGADMIN_CONFIG_USE_OS_SECRET_STORAGE=False`：禁用桌面系统钥匙串依赖，适配容器无头环境。
   - `PGADMIN_CONFIG_MAIL_SERVER=None`：禁用本地邮件服务器外联。
   - 基础镜像内置 `tzdata`，原生支持 `TZ=${TZ:-Asia/Shanghai}`。

## 安装要求与步骤

### 运行前提

- TerraMaster **TOS 7.0 及以上**（支持 `x86_64` 与 `aarch64` 双架构）
- 已从 TOS 应用中心安装并启用 **DockerEngine**

### 安装方式

1. 在 TOS 应用中心搜索 **pgAdmin 4（社区打包版）** 点击安装（或通过开发者工具加载对应架构的发布包 `lfy-pgadmin-x86_64.tar.gz` / `lfy-pgadmin-aarch64.tar.gz`）。
2. 系统将自动拉取 Docker Hub 官方镜像 `dpage/pgadmin4:9.20.0`、创建 `./data` 目录并将属主设置为 `5050:5050`，随后启动容器并完成首次 SQLite 元数据库迁移（ARM64 首次初始化约需 10–30 秒）。
3. **升级说明**：当前 TOS 7 平台的 Docker 应用不支持在线原地升级；升级版本时请先卸载旧版本（**切勿勾选“同时删除数据”**），再安装新版本，原有数据目录 `/Volume<N>/DockerAppData/lfy-pgadmin/data`（含 `pgadmin4.db` 与 `storage/`）将自动保留。

> **发布提示（开发者，遵循 TOS 7 §15.2 规范）**：提交至 TerraMaster 开发者平台时，打包仓库必须为 **GitHub/Gitee 公开仓库**；请将构建产物 `lfy-pgadmin-x86_64.tar.gz` 与 `lfy-pgadmin-aarch64.tar.gz` 上传至仓库的 **Releases** 资产中（**切勿将 `.tar.gz` 提交到仓库根目录**），且单一 Release 中勿混放 `.deb` 与 `.tar.gz` 格式，并确保已发布的 Release 资产长期可用。

## 使用说明

1. 安装启动后，点击桌面图标或访问 `http://<您的NAS局域网IP>:18050`（新标签页打开）。
   - 本应用采用端口映射模式；非管理员 TOS 用户需经 NAS 管理员授权后方可在桌面看到应用入口。
2. 在左侧对象浏览器右键 **Servers -> Register -> Server** 添加您的 PostgreSQL 实例（支持局域网内其他容器或远程 PostgreSQL 服务器）。
3. **数据备份**：定期备份 `/Volume<N>/DockerAppData/lfy-pgadmin/data`（尤其是 `pgadmin4.db` 与 `storage/` 目录中的 SQL 脚本及导出备份）。

## 端口说明

| 宿主机端口 | 容器端口 | 协议 | 用途 |
|---|---|---|---|
| `18050` | `8080` | TCP (HTTP) | pgAdmin 4 Web 管理界面与 `/misc/ping` 健康检查入口（公网访问请启用认证并前置 HTTPS 反向代理） |

## 数据目录与权限声明（TOS 7 §10.8）

| 权限项 | 说明与用途 |
|---|---|
| 网络：端口 `18050` | 提供 pgAdmin 4 Web UI 服务（桥接网络端口映射 `18050:8080`，未使用 `network_mode: host`） |
| 文件系统：`/Volume<N>/DockerAppData/lfy-pgadmin/data` | 挂载至容器内 `/var/lib/pgadmin`（`./data:/var/lib/pgadmin`），持久化保存配置数据库 `pgadmin4.db`、会话文件与用户存储文件 |
| 用户：`lfy-pgadmin`（TOS 平台用户）/ `5050:5050`（容器内非 root `pgadmin` UID `5050`） | 非 root 最小权限运行，未启用 `privileged` 特权模式且已禁用 Postfix `sudo`；TOS 7 安装阶段自动将 `./data` 属主设置为 `5050` |
| 共享文件夹：无（`None`） | Docker 应用不创建也不挂载任何 TNAS 共享文件夹 |

## 运行时文件清单（TOS 7 §12.9.6）

所有持久化运行时文件均严格写入 `/Volume<N>/DockerAppData/lfy-pgadmin/data`（容器内 `/var/lib/pgadmin`），不向宿主机 `/tmp`、`/etc`、`/usr` 等系统目录写入文件：

| 路径（相对 `/Volume<N>/DockerAppData/lfy-pgadmin/data/`，除非特别注明） | 用途 | 格式 | 创建时机 | 增长与轮转策略 | 生命周期 |
|---|---|---|---|---|---|
| `pgadmin4.db`（及升级时可选 `pgadmin4.db.prev.bak`） | pgAdmin 4 主 SQLite 元数据库（模式 `0600`，保存服务器定义、用户偏好及自动生成的 `SECRET_KEY` / `SECURITY_PASSWORD_SALT`） | SQLite3 | 首次启动 Alembic 迁移自动创建 | 较小（通常 < 5 MB），建议定期备份 | 持久化：重启与重装均保留 |
| `sessions/` | 加密与 HMAC 签名的服务端会话文件目录（模式 `0700`） | 加密会话文件 | 用户访问 Web 界面时创建 | 后台每 5 分钟自动清理过期会话 | 临时运行时文件：自动清理 |
| `storage/` | Storage Manager 用户 SQL 脚本、数据库备份与导入导出文件目录（模式 `0700`） | SQL / 备份归档 | 首次启动初始化，用户保存/导出时写入 | 随用户保存脚本与备份增长，可于界面管理删除 | 持久化：重启与重装均保留 |
| `azurecredentialcache/` | 上游 `create_app_data_directory()` 无条件创建的目录（模式 `0700`） | 目录 | 首次启动自动创建 | 离线默认空目录（0 B） | 持久化目录 |
| `.pgpass`、`krbccache/`（可选） | 仅当用户主动挂载 `PGPASS_FILE` 或在服务器模式启用 Kerberos 认证时使用 | 文本（`0600`）/ 票据缓存 | 按需创建 | < 1 MB | 按需持久化/临时 |
| 容器内部临时路径（非持久化，仅限容器可写层）：`/pgadmin4/config_distro.py`、`/run/pgadmin/` | 每次启动时由 `PGADMIN_CONFIG_*` 环境变量生成的分发配置（属主 `5050:0`）及可选 Unix 套接字目录（TCP 模式下为空） | Python 配置 / 空目录 | 容器启动时写入 | < 4 KB（不写入宿主机目录） | 临时：随容器重建自动重置 |
| 容器标准输出日志（Docker 日志驱动托管） | Gunicorn 访问与运行日志（容器内 `LOG_FILE=/dev/null`，日志直出 stdout/stderr） | 结构化文本 | 容器启动后持续输出 | 由 TOS DockerEngine 日志驱动管理，可通过容器管理器或 `docker logs lfy-pgadmin` 查看 | 随容器生命周期管理 |

## 配置与健康检查

- **环境变量**（零硬编码密钥）：
  - `TZ=${TZ:-Asia/Shanghai}`：时区设置（支持覆盖；Alpine 镜像内置 `tzdata`）
  - `PGADMIN_LISTEN_ADDRESS=0.0.0.0` 与 `PGADMIN_LISTEN_PORT=8080`：IPv4 兼容的非特权监听地址与端口
  - `PGADMIN_DISABLE_POSTFIX=1`：禁用内置 Postfix 与 `sudo` 提权调用
  - `PGADMIN_CONFIG_SERVER_MODE=False`、`PGADMIN_CONFIG_MASTER_PASSWORD_REQUIRED=False`：开箱即用局域网桌面模式
  - `PGADMIN_CONFIG_USE_OS_SECRET_STORAGE=False`、`PGADMIN_CONFIG_UPGRADE_CHECK_ENABLED=False`、`PGADMIN_CONFIG_SHOW_GRAVATAR_IMAGE=False`、`PGADMIN_CONFIG_MAIL_SERVER=None`：100% 离线与无头容器安全参数
- **健康检查**：每 `30s` 通过镜像内置 Alpine BusyBox `wget` 执行 `wget -qO- http://127.0.0.1:8080/misc/ping | grep -q '^PING$'`（`timeout: 5s`、`retries: 3`、`start_period: 30s` 预留 ARM64 首次迁移时间）。`/misc/ping` 端点免认证、免 CSRF 且在 `SESSION_SKIP_PATHS` 中不会在磁盘产生任何会话文件，在桌面模式与服务器模式下均稳定工作。
- **应用元数据**：通过 `x-app-meta.web` 声明 Web 访问入口（`port: 18050`，`protocol: http`）。

## 本地构建

在 `lfy-pgadmin/` 目录下执行构建脚本（支持 Linux、macOS 与 Windows Git Bash）：

```bash
cd lfy-pgadmin
./build.sh
```

脚本将从 `src/` 读取源文件，自动去除 BOM 并将换行符规范化为纯 LF，分别生成 `platform` 为 `x86_64` 与 `aarch64` 的 `config.ini`，打包输出以下两个双架构安装归档（根目录仅包含 `config.ini`、`lfy-pgadmin.lang`、`lfy-pgadmin.svg`、`docker-compose.yml` 共 4 个 `0644` 常规文件，并自动完成完整性自检）：

- `dist/lfy-pgadmin-x86_64.tar.gz`
- `dist/lfy-pgadmin-aarch64.tar.gz`

## 售后与技术支持

- 打包维护者：`LFY`
- 售后联系邮箱：`2160763843a@gmail.com`
- 打包仓库 Issue：<https://github.com/2160763843a-cpu/lfy-pgadmin-tos7/issues>
- 上游官方文档：<https://www.pgadmin.org/docs/pgadmin4/latest/container_deployment.html>
- 上游项目仓库：<https://github.com/pgadmin-org/pgadmin4>

> 问题反馈提示：与 TerraMaster TOS 7 打包适配相关的问题请提交至上方打包仓库 Issue 或联系维护者邮箱；与 pgAdmin 4 功能本身相关的问题请反馈至上游仓库或社区。

## 更新日志

### 9.20.0
- 首次发布，适配 TerraMaster TOS 7.0+（`x86_64` / `aarch64` 双架构）
- 原样引用 Docker Hub 官方多架构镜像 `dpage/pgadmin4:9.20.0`
- 配置原生非 root 用户（`5050:5050`）、`PGADMIN_LISTEN_ADDRESS=0.0.0.0` + `PGADMIN_LISTEN_PORT=8080`（宿主机映射 `18050`）、`PGADMIN_DISABLE_POSTFIX=1`、桌面模式（零硬编码密码运行时 CSPRNG 引导）、持久化目录 `./data:/var/lib/pgadmin`、100% 离线安全参数、`/misc/ping` 健康检查、`x-app-meta` 元数据与完整 26 语言 `lfy-pgadmin.lang`

## 许可证与合规声明

- **打包文件许可证**：本仓库中的 TOS 7 打包配置、构建脚本、原创图标与说明文档（`src/`、`build.sh`、`README.md`）采用 **MIT License** 发布，详见 [LICENSE](./LICENSE)。
- **上游软件许可证**：上游项目 **pgAdmin 4**（<https://github.com/pgadmin-org/pgadmin4>，`Copyright (C) 2013 - 2026, The pgAdmin Development Team`）采用 **PostgreSQL License** 开源，完整未删节的上游 PostgreSQL License 全文附于 [LICENSE](./LICENSE)。
- **未修改原样分发声明**：本应用仅通过 `docker-compose.yml` 引用 Docker Hub 官方发布的 `dpage/pgadmin4:9.20.0` 镜像，未修改或重新编译任何上游 pgAdmin 4 源码或二进制文件。

## Privacy Policy

Privacy policy (data stored on your NAS, retention, user rights, security
measures, third-party sharing, deletion channel):
https://github.com/2160763843a-cpu/lfy-pgadmin-tos7/blob/main/PRIVACY.md

Third-party API disclosure: pgAdmin connects only to PostgreSQL servers you configure, sending the queries you run. Version check and Gravatar are disabled in this package.
