# Inkstone：绿联 NAS 独立部署

目标：DXP4800 (x86-64/amd64)，与既有 Reader 并行试用；不修改旧应用、原数据目录或端口。

## 方式 A：直接使用已发布公开镜像（无需构建）

配置文件：`deploy/docker-compose.nas.yml`，可作为新 Docker Compose 项目的完整 YAML。宿主端口默认 8083（未检查目标 NAS 是否空闲；冲突时改 `READER_PORT`），容器固定 8080。

在 NAS 创建新项目目录 `/volume1/docker/inkstone`；将配置文件复制为该目录下的 `docker-compose.yml`。新建同目录的 `.env`，自行生成随机邀请码。例如在本地终端运行：

```bash
openssl rand -hex 24
```

将输出填入私有 `.env`，不要提交、发送或共享邀请码。示例（占位符须替换）：

```dotenv
INKSTONE_INVITE_CODE=替换为你自己生成的随机值
READER_PORT=8083
INKSTONE_USER_LIMIT=1
READER_CAMOUFOX_DISABLE=1
```

在新项目目录运行：

```bash
docker compose config --quiet
docker compose pull
docker compose up -d
```

在可信局域网访问 `http://NAS地址:8083`，选择「初入注册」，输入自行设置的用户名、至少12位的独立强密码及上述邀请码。空数据库的首个注册用户即管理员（[源码](../backend/src/api/auth.rs#L93-L165)）；默认仅允许1个用户。登录后如需本地导入或 WebDAV，按需在用户管理中给该账号开启相关权限（上游默认关闭）。如需家庭成员多个账号，明确提高 `INKSTONE_USER_LIMIT`，重新部署。公网反代需使用 HTTPS，并应在开启外部访问前完成首位管理员注册；不公开邀请码、保留默认私网访问限制。

本版本实际鉴权使用账号管理员身份，不需要旧 JVM 版的 `READER_APP_SECUREKEY` 管理密码。单用户免登录模式不推荐公网部署；如明确只在可信 LAN 使用，可将 `READER_APP_MODE` 改为 `single`、`READER_APP_SECURE` 改为 `"false"` 并删除邀请码环境项。切换安全模式前先备份，已有多用户书架不会自动切换命名空间。

### 镜像身份与升级

默认使用自有 `ghcr.io/godmiracle/inkstone:latest`。2026-12-26 [构建记录](https://github.com/godmiracle/Inkstone/actions/runs/51845569184) 成功发布 linux/amd64 与 linux/arm64，源提交 `db777a2af23b6d626d9146d00a8a22485c7fb09f`。已匿名访问 GHCR manifest 确认两架构；DXP4800 使用 amd64。

首次验证的多架构镜像 digest 为 `sha256:cbbe6f1ea593f9746c825e5ce39614c0cadbbe3ffeff8488ddb0e144ec4274ea`，其中 AMD64 manifest 为 `sha256:9ab106263fd44b71b5fb45998bf49c308bf62260456b3a47822ac4902351ee60`。需要固定版本或回滚时，私有 `.env` 可填 `READER_IMAGE=ghcr.io/godmiracle/inkstone@sha256:cbbe6f1ea593f9746c825e5ce39614c0cadbbe3ffeff8488ddb0e144ec4274ea`。`latest` 在未来自有镜像构建成功后更新；手动 `docker compose pull && docker compose up -d` 升级，升级前备份数据库并记录现有 digest。固定 digest 不会自行升级。上游旧固定镜像仍可用于相同初始基线的回滚，但不要对升级后的数据库随意降级。

如只需个人低内存阅读，默认关闭可选浏览器组件；依赖浏览器的书源可能不可用。SQLite 连接池默认4，可按并发需求和实测调整，增加连接并不必然降低时延。图片缓存上限512MB指磁盘缓存，并非容器 RSS。不要将项目文档中的最低内存宣传当作 NAS实测。

## 方式 B：从自己的源码构建（包含本 fork 的后续修改）

从自己的 GitHub 克隆到独立源码目录（非数据库目录）。使用 NAS 私有 `.env` 以及同一 NAS Compose 为基底，叠加 `deploy/docker-compose.nas-build.yml`，构建目标 `inkstone:local`。构建阶段会下载依赖并占用数 GB 磁盘和 CPU/RAM，请先确认空间；不会拉取尚不存在的自有镜像。

在**源码仓库根**执行：

```bash
docker compose --env-file /volume1/docker/inkstone/.env -f deploy/docker-compose.nas.yml -f deploy/docker-compose.nas-build.yml config --quiet
docker compose --env-file /volume1/docker/inkstone/.env -f deploy/docker-compose.nas.yml -f deploy/docker-compose.nas-build.yml build
docker compose --env-file /volume1/docker/inkstone/.env -f deploy/docker-compose.nas.yml -f deploy/docker-compose.nas-build.yml up -d --no-build --pull never
```

该方式通过源码构建生成本地镜像，并不发布 GitHub Package。两种方式使用相同 Inkstone 项目名称、容器名与数据目录，**二选一**。切换前停该 Inkstone 实例、备份，再用同一组 Compose 命令更新，保留可回滚的旧镜像。

## 数据、权限和回滚

- `/volume1/docker/inkstone/storage` 对应容器 `/storage/storage`，保存 SQLite 数据库、书源、书架、阅读进度、缓存和本地书。
- `/volume1/docker/inkstone/data` 对应容器 `/data` 杂项持久卷。只建新目录；不得将旧 Reader 的存储挂载给 Inkstone。
- 必须备份两个目录；SQLite 的 WAL/SHM 可能存在，完整文件级备份前应停止 Inkstone。服务自带的启动数据库快照不能替代完整备份。
- 原仓库的通用部署脚本 `deploy/pull-deploy.sh` 针对旧 Caddy/reader 容器迁移，可能停止名为 reader 的旧容器。**不要在已有 Reader 服务的 NAS 上为此次独立部署运行该脚本。**
- 旧 Reader 的 JSON 数据目录不是当前 SQLite 数据库的可替换文件；采用书源导入或独立备份恢复，小批核对后再决定迁移。
- 上游作者与许可证保持不变；本配置仅调整部署，不变更应用代码或分发许可证。
