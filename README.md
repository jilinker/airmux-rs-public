# Airmux RS

**简体中文** · [English](README.en.md)

管理多订阅源与手动节点，通过一个基础配置和多个功能配置组合方案，生成 Mihomo YAML 或 Loon 原生配置。个人资源按用户隔离，支持配置共享与独立导入、邀请登录、远程规则、访问链接缓存和 Docker Compose 系统更新。

**Rust API · Vue 3 · PostgreSQL 17 · Docker / linux/amd64**

[发行下载](https://github.com/jilinker/airmux-rs-public/releases/latest) · [Docker Hub](https://hub.docker.com/r/jaelinker/airmux) · [部署指南](docs/DEPLOYMENT.zh-CN.md)

此仓库只分发安装示例、版本清单和发行说明。源码在私有仓库维护。

## 安装

下载同版本的 compose.yaml、config.yaml 与 .env 到独立目录，例如 /srv/airmux。示例由本仓库提供，必改数据库密码、管理员密码、稳定加密主密钥、更新凭据、公开访问地址及部署绝对路径。

```sh
cd /srv/airmux
chmod 600 config.yaml .env
docker compose config --quiet
docker compose up -d --wait
docker compose ps
```

默认镜像为 `docker.io/jaelinker/airmux:v0.5.35`，默认端口为 8080。首次管理员登录需修改密码。已有 PostgreSQL 使用 compose.external.yaml，具体配置和恢复方式见 [中文部署指南](docs/DEPLOYMENT.zh-CN.md)。程序参数归 config.yaml，Docker 发布参数归 Compose 和 .env，管理页动态设置归数据库。

`0.5.0` 是全新数据库模型，旧 `0.4.x` 不支持直接升级。使用独立空库安装并保管原库与原密钥；新基线后续版本使用增量 SQL。

**从 0.5.9 之前升级到当前版本会执行 0.5.9 迁移并清空旧公共方案、客户端方案、相关归档及全部访问链接，不迁移旧方案。** 账号、来源、节点、管理员基础资料及系统配置保留。升级前备份数据库并保管原加密主密钥，升级后重新创建配置、方案和链接。

管理员通过品牌旁版本徽标准备更新并选择生效时间。纯网页更新保持 API 运行，程序按本地摘要选择差分或完整组件，运行环境或迁移变化时使用完整镜像。程序升级仍会停机备份。旧版首次启用需要更新应用、更新器及共享卷挂载，详见[旧版升级步骤](docs/DEPLOYMENT.zh-CN.md#旧版首次启用组件更新)。

本轮暂不验证 Loon；真实邮件投递和 SSH 实服连接需在部署环境验证。具体已验收范围见对应版本发行说明。
