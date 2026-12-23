# Docker Compose 部署与配置

从 0.5.35 起，新安装使用一份完整应用镜像。后续兼容更新可单独下载网页、程序补丁或完整程序。0.5.34 到 0.5.35 沿用原有 17 份数据库迁移。镜像为 `docker.io/jaelinker/airmux`，平台为 `linux/amd64`，最低升级版本为 0.5.0。旧 0.4.x 安装需要独立空库。

从 0.5.31 或更早版本升级还会执行 0016 和 0017。先备份数据库和原加密主密钥，保留配置文件，为现有方案副本预留额外存储空间和维护时间。必须使用镜像内置迁移程序完成旧数据转换，不可单独执行 SQL。升级后配置库修改不会自动覆盖方案，请在方案内主动同步。

**从 0.5.9 之前升级会执行 0.5.9 的新增 SQL 清空旧公共方案、客户端方案、相关归档和全部访问链接，不进行迁移或兼容。** 账号、节点来源、节点、管理员地区与规则集、系统配置及历史迁移保留。升级前完成数据库备份并保管原加密主密钥。升级后重新创建配置、方案和访问链接；原链接失效。恢复旧方案需将升级前备份恢复到独立数据库，并使用原密钥和旧版镜像。

## 更新器的发行查询

稳定渠道优先读取 GitHub 发行目录。限流或临时连接失败时仅核验同一仓库的最新稳定版附件。日志会记录首次异常与备用查询的结果。备用入口无法提供完整历史。预发布渠道、证书错误或内容校验失败不会切换入口。遇到限流请按日志提示的时间重试。网络故障请核对容器访问 api.github.com、github.com 和 release-assets.githubusercontent.com 的 DNS 与 HTTPS 连接。

## 旧版首次启用组件更新

从 0.5.34 升级需要一次完整镜像更新和一次挂载调整。两步可安排在同一个维护窗口。应用升级不会自动替换更新器或修改 Compose。首次安装直接按下文操作，无需重复本节。

1. 确认没有进行中、已准备或待人工恢复的任务。保留项目名、部署绝对路径、原有全部卷、主密钥、凭据文件和自定义挂载。备份部署文件和数据库，将备份存放在部署目录之外。以下示例用于自带 PostgreSQL 的标准部署，外置库应按实际连接执行备份并验证。

```sh
cd /srv/airmux
umask 077
backup=$(mktemp -d "$HOME/airmux-before-0.5.35.XXXXXXXX")
cp compose.yaml .env config.yaml "$backup/"
docker compose exec -T postgres sh -ec 'pg_dump -U "$POSTGRES_USER" -d "$POSTGRES_DB" -Fc' > "$backup/database.dump"
docker compose exec -T postgres pg_restore --list < "$backup/database.dump" > /dev/null
```

2. 仍使用旧编排和旧更新器。管理员在系统更新选择 v0.5.35，点击「下载并更新」。准备成功后在维护窗口点击「立即重启」。等待成功，重新登录并确认版本。更新器会把完整镜像摘要写入原 `.env` 的 `AIRMUX_APP_IMAGE`。若未启用在线更新，完成并验证备份后停止 API，在原 `.env` 手工将这个字段设为已核实的同版 `release-manifest.json` 中的完整 `image` 值，在下一步一起重建。API 启动时会使用原密钥执行所需迁移。
3. 没有未完成任务时，将 `AIRMUX_UPDATER_IMAGE` 也设为该 `image` 值。将同版 `compose.yaml` 的命名卷 `airmux-releases` 合并到原编排。外置库用同版 `compose.external.yaml` 作为对照。顶层 `volumes` 增加 `airmux-releases:`，API 和前端分别挂载 `airmux-releases:/var/lib/airmux-releases:ro`，更新器挂载 `airmux-releases:/var/lib/airmux-releases`。保留原配置，不能拿新版示例覆盖现有 `.env` 或 `config.yaml`。不要执行 `docker compose down -v`。
4. 在原目录使用原项目名执行下列命令。若此前禁用了在线更新，先确认数据库可由更新器备份，再设置 `COMPOSE_PROFILES=updates`、`updater.enabled: true` 和同一份有效更新凭据。仅手动维护的部署保持更新器关闭，命令中省略 `--profile updates` 和 `updater`。

```sh
docker compose --profile updates config --quiet
docker compose --profile updates pull api updater
docker compose --profile updates up -d --no-deps --force-recreate --wait --wait-timeout 180 api frontend updater
docker compose --profile updates ps
```

5. 确认 API 健康、首页和旧账号可用，系统更新可读取当前版本。后续普通更新不需要重复合并挂载。组件卷存放当前和上一版文件，重建容器或迁移主机时与原镜像、数据库、配置、更新状态卷和 SSH 主机记录卷一起保留。丢失组件卷可能使重建的服务退回基础镜像版本。

## 文件职责

| 文件 | 修改内容 |
| --- | --- |
| compose.yaml | 服务 网络 依赖 挂载 数据卷 健康检查与重启策略 |
| .env | 镜像 版本 平台 项目名 宿主端口 部署目录与 PostgreSQL 首次初始化值 |
| config.yaml | 数据库连接 程序监听 CORS 密钥 日志 首位管理员与更新器程序参数 |

API 环境变量只定位程序 YAML，不以 .env 覆盖程序参数。动态业务设置应由管理页写入数据库，不再复制到 YAML。config.yaml 不接受旧 deployment 段。

## 首次安装

1. 安装 Docker 和 Compose 插件，创建独立部署目录，例如 /srv/airmux。
2. 从同一兼容发行版本获取 compose.yaml config.yaml .env，放在该目录。使用源码示例时将 .env.example 复制为 .env。
3. 在 config.yaml 替换数据库密码 管理员初始密码 Base64 主密钥和更新凭据。可用 openssl rand -base64 32 生成主密钥，openssl rand -hex 32 生成更新凭据。保管原主密钥，后续更新不能随意更换。
4. 在 .env 设置镜像版本或将 AIRMUX_APP_IMAGE 和 AIRMUX_UPDATER_IMAGE 同时设为同版发行清单中完整的 image 摘要引用。保留模板中的组件卷和 COMPOSE_PROFILES=updates，使 POSTGRES_PASSWORD 与应用 database.url 中的密码一致。AIRMUX_DEPLOY_DIR 使用部署目录的绝对路径，AIRMUX_CONFIG_FILE 指向本份 YAML。
5. 按访问地址设置 server.allowed_origins 和 server.public_base_url。HTTPS 使用 server.cookie_secure 为 true。空库必须填写 administrator.email 和 administrator.password，邮箱视为已验证但首次登录必须改密。已有管理员时这些初始化值不覆盖数据库账号；旧 administrator.username 不再接受。管理员配置并启用 SMTP 后可邀请邮箱账号，临时密码或确认链接首次登录后必须设置新密码。

```sh
cd /srv/airmux
chmod 600 config.yaml .env
docker compose config --quiet
docker compose pull
docker compose up -d --wait --wait-timeout 180
docker compose ps
docker compose logs --tail=50 api
```

默认访问端口为 8080。宿主公开端口由 .env 的 AIRMUX_HTTP_PORT 控制，程序内部监听由 config.yaml 的 server.listen 控制。容器中使用 0.0.0.0 监听；前端代理 健康检查与更新就绪检查从 YAML 读取 API 端口。

更改 .env 不会修改已有 PostgreSQL 密码，实际轮换需先修改数据库并同步应用连接，不能只更改 POSTGRES_PASSWORD。

## 外置 PostgreSQL

用同版 compose.external.yaml 替换部署目录的 compose.yaml，再修改 config.yaml 的 database.url。应用不会创建外部数据库，账号需有建表和迁移权限。宿主机数据库可通过 host.docker.internal 访问；加入既有 Docker 网络时配置 .env 中的 AIRMUX_NETWORK_NAME 和 AIRMUX_NETWORK_EXTERNAL。

启用在线更新时必须设置 AIRMUX_DATABASE_CONTAINER，指向可执行 pg_dump 与 pg_restore 的 PostgreSQL 容器。当前更新器不直接备份远程非容器数据库；这种情况应关闭 updater.enabled，移除 COMPOSE_PROFILES 中的 updates，人工备份和更新。

## SSH 默认身份与主机记录

0.5.1 的 SSH 密钥认证允许私钥留空，使用 API 运行用户的默认身份文件或 SSH agent。密码认证仍需填写密码。指纹和 known_hosts 记录均可不填，此时使用运行环境已有记录及 fetch.ssh_known_hosts_file 指定的持久化文件，首次公钥会被记录，已记录公钥变化时拒绝连接。需要预先锁定主机时，可填写指纹或显式公钥记录。

Docker 不会自动使用宿主机密钥。需要宿主身份时，在私有 Compose 中给 api 显式只读挂载所需身份文件，例如 /root/.ssh/id_ed25519；使用 agent 时显式挂载套接字并设置 SSH_AUTH_SOCK。不要将私钥写入发行文件。默认 Compose 已持久化 /var/lib/airmux-ssh，升级时保留该卷。

## 更新与人工恢复

config.yaml 的 updater.enabled 和 .env 的 COMPOSE_PROFILES=updates 分别声明程序配置及更新器服务。管理员点击左上品牌旁版本徽标打开系统更新弹窗。检查更新只读取发行信息。点击「下载并更新」仅准备并核验内容。查看准备日志，选择生效时间后点击「立即重启」。该按钮沿用现有名称，纯网页更新不会重启 API。

更新器需要 Docker socket 以及宿主和容器完全相同的可写部署目录。Compose 只显式传入镜像仓库 部署目录 项目名 目标数据库容器四个编排参数，不将完整 .env 注入 API 或更新器。

默认状态与备份路径 /var/lib/airmux-updater 必须持久化。修改 updater.state_directory 时同步调整 Compose 卷目标。使用 token_file 或 encryption_key_file 时，按各消费服务声明只读文件挂载；私有镜像仓库 Docker 凭据也通过 Compose 单独挂载。

| 准备结果 | 下载和生效方式 |
| --- | --- |
| 纯网页或发行信息变化 | 仅在网页摘要变化时下载网页组件。原子切换后核对运行程序和实际首页，API 持续运行，不备份数据库。首页检查失败时恢复原指针。 |
| 后端程序变化 | 精确匹配当前程序摘要时下载一个差分，否则下载完整程序组件。网页有变化才额外下载。先在独立目录还原并校验，执行时停止 API、备份并检查数据库、切换、执行迁移并验收就绪。 |
| 运行环境或迁移变化 | 使用固定摘要的完整镜像。校验数据库代际和全部 SQL 后停机备份，更新 AIRMUX_APP_IMAGE，迁移并重建 API 和前端。 |

签名更新器在准备和执行时使用内置公钥核对清单。验签失败、文件被改动、挂载异常或实际程序与记录不一致时停止操作。没有内置公钥的旧版和普通本地构建仅支持完整镜像流程。更新器本身仍需单独维护。组件更新不修改 `.env`，查看「关于」或系统更新确认生效版本。每个基础镜像版本保留最近五个组件任务目录并保护当前和上一版本。Docker 层缓存由宿主管理。

程序或整镜像执行失败进入 needs_recovery 并尝试停止 API，停止失败会明确记录无法确认停止状态。新更新器支持任务范围的独立只读观察 API 停止后仍可读取备份 迁移和失败收尾的真实状态 前端重建时可能短暂断开并自动重连 不将网络错误当作确定的失败阶段 旧更新器没有此能力时仍在 API 恢复后补读日志。先保留更新状态 数据库备份 原主密钥及部署文件，再按失败阶段恢复数据库与原镜像。若迁移已经执行，不可只回退镜像并假定旧程序兼容新表。恢复后检查健康和业务数据，不绕过迁移校验和或删除迁移记录。

源码辅助工具 deploy/manage.py 可在新目录初始化三份文件，render 只检查配置一致性，不重写 .env。直接使用 Compose 不需要该工具；docker compose config --quiet 只验证编排语法，不能代替启动时的程序 YAML 校验。

人工恢复时先读取持久化 state.json 的 phase、steps、backup 和 sourceImage，再核对 Docker 中的真实运行情况。sourceImage 是准备时实际运行的本地不可变镜像标识；恢复完成前不要清理该镜像或更新状态。对备份先执行 pg_restore --list 验证。无效或未完成的备份不能用于恢复。

组件任务还需核对 `componentOrigin.base`、`componentOrigin.current` 和 `taskId`。对应目录是更新器内的 `/var/lib/airmux-releases/<base>`。恢复前保存该卷、状态和备份。若网页指针无法自动恢复，保留 API 的实际运行状态并核实原目录。程序恢复时先确认 API 已停止，核实数据库和原密钥后再切回。仅当 `current` 仍指向失败的任务时，将它原子改回 `componentOrigin.current` 指向的旧目录。旧值为空表示原先使用镜像自带文件，只移除该任务的 `current` 链接，保留版本目录。基础镜像与组件记录必须成对恢复。

若迁移尚未开始，核对数据库未改变后恢复原镜像。若迁移已经运行，将验证后的备份恢复到独立空数据库，先验证数据，再在 config.yaml 切换到恢复库，并将 .env 的 AIRMUX_APP_IMAGE 设为原镜像。保留失败库用于核查，不在业务库中执行隐含删除。启动 API 和前端，确认 /health/ready、登录与业务数据后，再由维护者归档本次更新状态。待恢复状态不可在网页强行清除。

## 详细进度与只读观察的首次启用

此能力需要同时部署配套的新 API 前端和更新器。应用升级不会自动重建 updater。首次启用时先确认没有正在执行或待人工恢复的任务 保留既有状态卷 配置与备份 将 `.env` 的 `AIRMUX_UPDATER_IMAGE` 指向配套且已验收的固定镜像摘要 再由维护者重建 updater 与 frontend。不得在备份或迁移期间重建更新器。具体固定摘要以所选同版发行附件为准 不复用旧更新器镜像冒充新功能。

配置仍只有一个权威来源 `updater.url` 决定前端只读代理的目标 不增加宿主端口 不向浏览器发送 updater.token。管理员在线时签发一天有效的任务只读权限 只可访问 `/updates/observe` 不能检查 下载或重启更新。临时权限与最近任务快照只保存在同一标签页的 sessionStorage 退出和账号切换清理 服务不可用时刷新会进入 `/update-progress` 只读视图。权限过期或任务不再保留时 需待服务恢复重新登录查看。

每个事件显示真实时间 阶段与结果 下载量来自 Docker 引擎的结构化进度 下载和解压可能交错 已缓存层不计入本次下载字节 未知总量不显示整体百分比。沿用已挂载的 Docker config.json 与 credential helper 读取仓库凭据 不新增另一套应用认证配置。

最近五次更新的脱敏快照保存在原状态卷 检查更新不覆盖历史 关键日志每次最多二百条 达到上限明确标记 高频字节变化只保存最新值。历史记录保留不改变原数据库备份保留策略。失败处理中仍继续观察直到 API 停止确认结束 需要人工恢复时不能通过只读页面强行清除状态。
