# LanguageTool for TerraMaster TOS

LanguageTool  是面向 TerraMaster TOS 的应用说明与部署文档。

## 应用简介

LanguageTool 是一个可在自有 NAS 上运行的容器应用。

- 上游项目：https://languagetool.org/
- Docker 镜像：erikvl87/languagetool:6.8
- 项目仓库：https://github.com/waskevin/tnas-app-languagetool

## 双架构支持

本项目按双架构准备，目标平台为：

- linux/amd64（x86_64）
- linux/arm64（aarch64）

镜像版本固定为 6.8，不使用 latest。发布前应分别在 amd64 与 arm64 节点完成镜像拉取和启动检查。

## Docker 运行示例

```bash
docker compose up -d
```

官方镜像默认监听容器端口 8010；本 TOS 包映射宿主机 10052，并通过 `Java_Xms`、`Java_Xmx` 和预热参数控制资源。默认服务为无状态 API，不需要额外数据卷；可选 n-gram 数据按官方文档单独挂载。

## 配置与数据

- 配置项以官方镜像文档为准。
- 不在仓库、镜像或 compose 文件中写入密码、令牌和私钥。
- 数据卷使用持久化目录，卸载时按用户选择保留或删除。

## 合规与维护

- 来源：上游项目和 Docker Hub 镜像。
- 版本：固定版本标签，变更时更新说明。
- 权限：默认不使用 privileged 和 host network。
- 许可证：以 LanguageTool 上游项目许可证为准。

## 相关链接

- 上游：https://languagetool.org/
- 镜像：https://hub.docker.com/r/erikvl87/languagetool


## 仓库文件

- README.md：项目说明与双架构部署说明。
- pp-metadata.json：镜像、版本和架构元数据。
- docker-compose.yml：基础容器启动示例。

## 仓库文件说明

`README.md` 为用户说明，`docker-compose.yml` 为部署配置，`app-metadata.json` 为应用元数据；其余文件按应用实际目录提供。
