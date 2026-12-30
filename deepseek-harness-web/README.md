# deepseek-harness-web

把 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)（`dsh`）的 Web 版装进 Docker：镜像里已烤入常用插件，启动后浏览器直接访问，模型路由、登录鉴权、IM 接入、Jenkins / ArgoCD 运维面板开箱可用。

| 项目 | 值 |
|------|-----|
| 镜像 | `registry.cn-hangzhou.aliyuncs.com/bohai_repo/deepseek-harness-web:1.0.1` |
| 基础镜像 | `ubuntu:24.04`（build / runtime 两阶段） |
| Node.js | `26.13.1`（官方二进制，支持 amd64 / arm64） |
| DeepSeek Harness | `@deepseek-ai/dsh@0.2.3-alpha.4` |
| 插件 | 6 个，构建期写入镜像，见[内置插件](#内置插件) |
| 默认端口 | `3080`（容器内监听） |

> 版本以 [`Dockerfile`](Dockerfile) 中的 `DSH_VERSION` / `NODE_VERSION` 与 [`dsh/plugins.txt`](dsh/plugins.txt) 为准；本文件按 2026-12-14 的仓库内容整理。

## 功能概览

- **多阶段构建**：build 阶段装 Node / pnpm / dsh，按 `plugins.txt` 执行 `dsh plugin --profile web add …` 烤出 profile；runtime 只保留 Node、dsh、烤好的 profile 和少量运维工具，不带 pnpm。
- **profile 与卷分离**：首次启动（`$DSH_HOME/profiles/web` 不存在）从镜像拷入烤好的 profile；之后 Web UI 里的改动留在卷上。会话、凭据、设置也都在 `./home`。
- **模型路由**：默认走 DeepSeek 官方；设置 `BASE_URL` + `MODEL` 后改用任意 OpenAI 兼容网关（由 `sync-provider.sh` 写入 `settings.yaml` 托管块）。
- **登录鉴权**：内置 `dsh-login`，提供登录页、多账号、普通用户会话隔离，管理员可在 GUI 内管理用户。
- **运维与协作插件**：DS Bot 多智能体团队、Jenkins 面板、ArgoCD 工具、Skill / MCP 管理、IM（微信/飞书/企微/钉钉/QQ/Telegram/Slack/Discord 等）接入。
- **进程守护**：entrypoint 作为 PID 1 循环拉起 dsh，插件安装等导致 dsh 退出不会拖垮容器；`dsh-restart` 可在容器内热重启。
- **安全默认**：`umask 077`，启动时把凭据文件收紧到 `0600`，关闭遥测（`DSH_TELEMETRY_DISABLED=1`）。

## 快速开始

```bash
export home_url=''        # 访问地址：IP 访问填「主机IP:3080」，域名访问直接填域名
export ds_api_key=''      # DeepSeek 官方 API Key（或用 API_KEY 环境变量）

docker rm -f dsh-web
docker pull registry.cn-hangzhou.aliyuncs.com/bohai_repo/deepseek-harness-web:1.0.1
docker run -itd --name dsh-web \
  --restart unless-stopped \
  -p 3080:3080 \
  -e DEEPSEEK_API_KEY=${ds_api_key} \
  -e TRUSTED_HOST=${home_url} \
  -v ~/.ssh/:/root/.ssh \
  -v /app/dsh-web/home:/root \
  -v /app/dsh-web/skills/:/root/.dsh/skills/ \
  registry.cn-hangzhou.aliyuncs.com/bohai_repo/deepseek-harness-web:1.0.1
```

启动日志里会出现类似内容，说明 webserver 已经起来：

```text
dsh web: listening on 172.17.0.2 over plain HTTP; restrict this port to a trusted proxy or network
```

用 `home_url` 访问。首次访问会由 `dsh-login` 引导创建管理员账号，之后可在「设置 → 用户管理」里添加普通用户。

### docker compose（可选）

```yaml
services:
  dsh-web:
    image: registry.cn-hangzhou.aliyuncs.com/bohai_repo/deepseek-harness-web:1.0.1
    container_name: dsh-web
    restart: unless-stopped
    ports:
      - "3080:3080"
    environment:
      DEEPSEEK_API_KEY: ${API_KEY}
      TRUSTED_HOST: ${TRUSTED_HOST}
      # BASE_URL: https://gateway.example/v1
      # MODEL: model-a,model-b
    volumes:
      - ./home:/root
      - ./skills:/root/.dsh/skills
      - ${HOME}/.ssh:/root/.ssh
```

## 环境变量

| 变量 | 必填 | 说明 |
|------|------|------|
| `DEEPSEEK_API_KEY` | 二选一 | DeepSeek 官方密钥。直连官方时用这个最直观 |
| `API_KEY` | 二选一 | 通用密钥：未设 `BASE_URL` 时会被转成 `DEEPSEEK_API_KEY`；设了 `BASE_URL` 时作为自定义网关密钥（`settings.yaml` 里以 `apiKeyEnv: API_KEY` 引用） |
| `BASE_URL` | 否 | OpenAI 兼容网关根地址。设置后必须同时提供 `MODEL` 与 `API_KEY`（通常在 baseURL 中带 `/v1`） |
| `MODEL` | 否 | 模型 id，多个用逗号分隔，第一个作为默认模型 |
| `DSH_WEB_HOST` | 否 | 容器内 webserver 绑定的**具体** IPv4 / IPv6 地址；不设则取 `hostname -i` 的第一个地址。**不要写 `0.0.0.0`**，dsh 0.2+ 会拒绝通配地址 |
| `TRUSTED_HOST` | 否 | 额外信任的 Host（`host` 或 `host:port`，逗号分隔，可多个）。域名或反向代理访问时必须配置，否则 `/api` 会被 Host 校验拒绝 |
| `WORKSPACE_DIR` | 否 | 首次启动预建的默认工作目录名，默认 `default`（即 `/root/default`）；写绝对路径则按绝对路径创建 |
| `LOG_LEVEL` | 否 | 日志级别，如 `debug` |
| `DSH_HOME` | 否 | dsh 配置根，镜像内固定为 `/root/.dsh`，一般不要改 |

- `API_KEY` / `BASE_URL` / `MODEL` 由 `scripts/sync-provider.sh` 处理：只维护 `settings.yaml` 中 `# >>> dsh-web-managed` 标记的块，并清掉手写的 `llm-pi-ai` / `agent-default-model` 顶层段，避免重复 YAML 键导致 dsh 拒绝启动。
- 设置 `BASE_URL` 后，`MODEL` 里的每个 id 都会声明七档思考强度（`off` ~ `max`）并启用「可选思考强度」UI；不想要可在 Web UI 或 `settings.yaml` 里再调。

## 数据与持久化

| 容器路径 | 是否必须挂载 | 内容 |
|----------|--------------|------|
| `/root` | **必须** | `.dsh/`（`settings.yaml`、`.credentials.yaml`、`profiles/`、`sessions/`、`skills/`）、默认工作区 `/root/default` 等 |
| `/root/.dsh/skills` | 可选 | 用户级技能目录，单独挂出来方便在宿主机维护 / 多容器共享 |
| `/root/.ssh` | 可选 | git / ssh 凭据，Jenkins、ArgoCD、私有插件等场景需要 |

> `/root` 不挂卷时，容器重建后会话、凭据、模型配置全部丢失。`.dsh/profiles` 决定实际加载的插件，升级镜像时尤其要注意（见[升级与回滚](#升级与回滚)）。

## 目录结构

```text
deepseek-harness-web/
├── Dockerfile                 # 多阶段构建：build 装环境 + 烤插件，runtime 只保留运行所需
├── .env.example               # 环境变量模板（docker compose 用）
├── dsh/
│   ├── plugins.txt            # 构建期烤入的插件列表（每行一个源）
│   └── cordis.patch.yml       # webserver 监听补丁：host 占位符 + 端口/压缩参数
└── scripts/
    ├── bake-profile-web.sh    # 构建期：seed profile + 逐个 dsh plugin add，产物拷到 /opt/dsh-web/profile-web
    ├── entrypoint.sh          # 运行期：铺 cordis 补丁、seed profile、同步 provider、守护并循环拉起 dsh
    ├── sync-provider.sh       # 按 BASE_URL / MODEL / API_KEY 维护 settings.yaml 托管块
    └── dsh-restart            # 容器内重启 dsh 的辅助命令（无需重启容器）
```

### 启动流程

```text
build 阶段
  Node + pnpm + dsh  ──►  bake-profile-web.sh  ──►  /opt/dsh-web/profile-web（模板）

runtime 阶段（每次容器启动）
  1. 拷贝 /opt/dsh-web/cordis.patch.yml → $DSH_HOME/cordis.patch.yml，替换 __BIND_HOST__
  2. 若 $DSH_HOME/profiles/web 不存在：cp -a /opt/dsh-web/profile-web → $DSH_HOME/profiles/web
  3. API_KEY → DEEPSEEK_API_KEY（仅未用 BASE_URL 时）
  4. sync-provider.sh 生成 / 清理 settings.yaml 托管块
  5. 预建 WORKSPACE_DIR
  6. 循环执行 dsh --profile web --no-open --host <BIND_HOST> [--trusted-host …] [CMD 参数]
```

## 构建镜像

```bash
# 单架构
docker build -t registry.cn-hangzhou.aliyuncs.com/bohai_repo/deepseek-harness-web:1.0.1 .
docker push registry.cn-hangzhou.aliyuncs.com/bohai_repo/deepseek-harness-web:1.0.1

# 多架构（amd64 + arm64）
docker buildx build --platform linux/amd64,linux/arm64 \
  -t registry.cn-hangzhou.aliyuncs.com/bohai_repo/deepseek-harness-web:1.0.1 --push .
```

- 想换 dsh / Node 版本用 build arg，不改文件：`--build-arg DSH_VERSION=… --build-arg NODE_VERSION=…`。
- 构建机需要能访问 npm 与 GitHub：`plugins.txt` 里的 `github:` 源会在 build 阶段拉取，`dsh-argocd` 是私有仓库，需要构建环境已有可用的 git 凭据。
- 插件在 build 阶段安装；bake 脚本会强制 `patchReload: startup`，并禁用 `koffi` / `node-pty` / `protobufjs` 等原生依赖的构建脚本（`pnpm-workspace.yaml` 的 `allowBuilds`）。
- runtime 阶段删除 pnpm，因此**运行中的容器内不能直接 `dsh plugin add`**；增删插件请走 `plugins.txt` 重建镜像。
- `.dockerignore` 排除了 `*.md`、`.env*`、`.git` 等，README 不会进镜像。

## 内置插件

插件源写在 [`dsh/plugins.txt`](dsh/plugins.txt)，由 `scripts/bake-profile-web.sh` 在构建期逐个安装。当前列表（版本为 2026-12-14 查询到的上游最新解析结果）：

| 插件 | plugins.txt 中的源 | 版本 | 作用 |
|------|--------------------|------|------|
| [DS Bot](https://www.npmjs.com/package/ds-bot) | `ds-bot@^0.4.9` | `^0.4.9`，构建时解析到 0.4.x 最新（0.4.12） | 长驻 Bot 团队：Main Bot、Bot 互发消息、群聊、独立工作目录与权限预设、记忆与用量统计。仓库：[Fei-Craft/DS-Bot](https://github.com/Fei-Craft/DS-Bot) |
| [Jenkins 面板](https://www.npmjs.com/package/dsh-jenkins-panel) | `dsh-jenkins-panel` | 未锁定，取 npm `latest`（0.2.0-rc.1） | `jenkins_*` 工具集（触发构建、状态 / 日志 / 历史 / 产物、任务操作）+ 官方右侧栏面板（触发总览、任务树、日志与产物）；支持多连接与 Token（走 dsh 凭据） |
| [Skill / MCP 面板](https://github.com/Fishquito7/dsh-skill-mcp-panel) | `github:fishquito7/dsh-skill-mcp-panel` | 跟随 `main`（最新 release v2.4.2） | 在侧边栏管理技能与 MCP 服务器（Stdio / HTTP、按需加载、OAuth、热加载），附带统一命令 `dsh-panel` |
| [ArgoCD](https://github.com/yaobohai/dsh-argocd) | `github:yaobohai/dsh-argocd` | 跟随仓库默认分支（私有仓库） | 多站点 Argo CD 连接，Application / Pod 运维工具 |
| [IM 接入](https://www.npmjs.com/package/@xmanrui/dsh-im) | `@xmanrui/dsh-im` | 未锁定，取 npm `latest`（5.14.0） | 把微信、飞书、企业微信、钉钉、QQ、Telegram、WhatsApp、Slack、Discord、Matrix 等 IM 接到 DSH。仓库：[xmanrui/dsh-im](https://github.com/xmanrui/dsh-im) |
| [登录鉴权](https://www.npmjs.com/package/@islibaodong/dsh-login) | `@islibaodong/dsh-login@0.3.24` | 固定 `0.3.24` | 登录页、多账号、按角色整站 UI 门禁、普通用户会话隔离、管理员用户管理。仓库：[islibaodong/dsh-login](https://github.com/islibaodong/dsh-login) |

### 版本策略与兼容性

- **固定版本**：`@islibaodong/dsh-login@0.3.24` 对应镜像内的 `dsh 0.2.3-alpha.4`；`0.3.25+` 面向 `dsh 0.3.0-alpha.1`，升级 dsh 时需要一并升级 `dsh-login`，反之亦然。
- **范围版本**：`ds-bot@^0.4.9` 允许 `0.4.x`，每次构建会取当时最新的 0.4 小版本。
- **未写版本**：npm 包取 `latest`；`github:` 源跟随仓库默认分支（`dsh-skill-mcp-panel`、`dsh-argocd` 都是 `main`），需要可复现构建时请补 `#<tag|commit>`。
- 已知需关注的点：原生模块（`koffi`、`node-pty`、`protobufjs`、`@deepseek-ai/dsh-subprocess-local`）的 install 脚本被显式禁用；如果新插件依赖原生构建，需要同时调整 bake 脚本里的 `allowBuilds`。

## 插件管理

### 构建期增删（推荐）

1. 编辑 [`dsh/plugins.txt`](dsh/plugins.txt)，每行一个源，例如：

   ```text
   ds-bot@^0.4.12
   dsh-jenkins-panel
   github:owner/repo#v1.2.3
   ```

   `#` 开头是注释，空行忽略；源可以是 npm 包名、带版本范围的 npm 包，或 `github:owner/repo#ref`。
2. 重新构建镜像。
3. 让容器用上新 profile：卷上的 `profiles/web` 已存在时不会自动更新，见下一节。

### 运行期重启 / 重建 profile

`dsh-restart`（容器内已软链到 `/usr/local/bin/dsh-restart`）：

| 命令 | 行为 |
|------|------|
| `docker exec -it dsh-web dsh-restart` | 向 dsh 发 `SIGTERM`，entrypoint 的守护循环约 2 秒后重新拉起；**不清数据** |
| `docker exec -it dsh-web dsh-restart --clean` | 先 `rm -rf $DSH_HOME/profiles` 再重启 dsh。注意：entrypoint 只在**容器启动时** seed 镜像 profile，因此清空后 dsh 会按默认模板重建，镜像烤入的插件不会自动回来 |

如果目标是「回到镜像自带的 profile」，正确做法是删掉卷上的 profile 后**重启容器**（entrypoint 会在 dsh 启动前重新 seed）：

```bash
docker exec -it dsh-web rm -rf /root/.dsh/profiles
docker restart dsh-web
```

> 该操作会丢弃卷上通过面板添加的插件 / MCP 配置，先备份 `/app/dsh-web/home`。

## 升级与回滚

```bash
# 1) 备份卷（会话、凭据、模型配置、profile 全在 home 里）
tar -C /app/dsh-web -czf dsh-web-home-$(date +%Y%m%d).tgz home

# 2) 拉新镜像并重建容器（参数与首次启动一致）
docker rm -f dsh-web
docker run -itd --name dsh-web ...（见「快速开始」）

# 3) 回滚：换回旧 tag 重建容器，必要时还原备份
```

关于 profile 的处理：

- **保留卷上的 profile（默认）**：直接启动即可。会话与面板里的改动都还在，但镜像新烤入的插件不会自动出现。
- **使用新镜像的 profile**：先备份，再执行上一节的「删 profile + 重启容器」。这会丢弃运行期改过的 `profiles/web`。
- `cordis.patch.yml` 由 entrypoint 每次启动覆盖，无需手工维护；升级后端口 / 压缩等参数自动生效。
- 升级 dsh 大版本（例如 0.2.x → 0.3.x）时，注意同步 `dsh-login` 等对 dsh 版本敏感的插件，并为 `profiles` 做备份后再清空。

## 反向代理、HTTPS 与路径前缀

dsh 默认只提供明文 HTTP，直接暴露公网前建议加一层反向代理：

- **推荐**：Nginx / Caddy 终止 TLS，WebSocket 需要 `Upgrade` / `Connection` 透传；同时把外部域名加入 `TRUSTED_HOST`。
- **dsh 原生 TLS**：容器支持追加参数（CMD 参数会被 entrypoint 原样透传），例如：

  ```bash
  docker run ... \
    -v /etc/letsencrypt/live/dsh.example.com:/certs:ro \
    registry.cn-hangzhou.aliyuncs.com/bohai_repo/deepseek-harness-web:1.0.1 \
    --port 3080 --public-url https://dsh.example.com \
    --tls-cert /certs/fullchain.pem --tls-key /certs/privkey.pem
  ```

- **路径前缀**（如 `https://example.com/dsh/`）用 `--public-url` 声明对外地址，但它**不授予信任**，仍需把 `example.com` 写进 `TRUSTED_HOST`。
- 用域名访问务必设置 `TRUSTED_HOST`；只用 `IP:3080` 访问时，把该「IP:3080」写进去。

## 安全说明

- dsh 本身是单用户、面向 localhost 的设计。镜像内置 `dsh-login` 提供登录与多用户隔离，但**仍不要把 3080 裸奔到公网**：限定安全组 / 内网，或前置统一认证的反向代理。
- 容器以 root 运行（工作区与卷都在 `/root`）。`umask 077` 保证 dsh 生成的密钥、`.credentials.yaml` 为 `0600`；entrypoint 启动时也会 `chmod 600` 已有凭据。
- 卷里包含 API Key、SSH 凭据、会话记录：备份文件与卷目录按敏感数据处理。
- 遥测默认关闭（`DSH_TELEMETRY_DISABLED=1`）。

## 常见问题

**访问 `/api` 返回 403 / `host is not trusted`**
`TRUSTED_HOST` 没覆盖浏览器的 Host。补上域名（或 `IP:3080`），重建容器让 entrypoint 传入 `--trusted-host`。

**启动报 `bind host must be a concrete address` / 拒绝 `0.0.0.0`**
`DSH_WEB_HOST` 必须是一个具体地址。留空让它自动取容器 eth IP，或显式设为该 IP；不要写通配地址。

**端口不通 / 页面打不开**
先看 `docker logs -f dsh-web` 是否有 `listening on …`；容器内自查 `docker exec -it dsh-web curl -I http://127.0.0.1:3080`；再确认 `-p` 映射与安全组。

**改了 `plugins.txt` 重建镜像后没变化**
卷上的 `$DSH_HOME/profiles/web` 优先。按「运行期重启 / 重建 profile」删掉后重启容器。

**插件装坏、dsh 起不来**
`docker exec -it dsh-web dsh-restart --clean` 先让 dsh 用默认 profile 起来（此时插件是默认集），再修改 `plugins.txt` 重建镜像 + 删 profile + 重启容器恢复。

**自定义网关报 `MODEL is required when BASE_URL is set`**
`BASE_URL`、`MODEL`、`API_KEY` 三个要一起给；`MODEL` 里的 id 必须是网关真实支持的模型名。

**登录后普通用户看不到会话**
这是 `dsh-login` 的预期行为：普通用户只能看到自己的会话与工作区，管理员不受隔离限制。

**时间 / 时区不对**
容器默认 UTC。需要本地时间时挂载时区：`-v /etc/localtime:/etc/localtime:ro -e TZ=Asia/Shanghai`。

## 相关链接

- DeepSeek Harness：<https://github.com/deepseek-ai/deepseek-harness>
- 插件列表：[`dsh/plugins.txt`](dsh/plugins.txt)
- DS Bot：<https://github.com/Fei-Craft/DS-Bot>
- dsh-jenkins-panel：<https://www.npmjs.com/package/dsh-jenkins-panel>
- dsh-skill-mcp-panel：<https://github.com/Fishquito7/dsh-skill-mcp-panel>
- dsh-argocd：<https://github.com/yaobohai/dsh-argocd>
- dsh-im：<https://github.com/xmanrui/dsh-im>
- dsh-login：<https://github.com/islibaodong/dsh-login>

---

本文档对应 Dockerfile 中的 `NODE_VERSION=26.13.1`、`DSH_VERSION=0.2.3-alpha.4` 与 `plugins.txt` 的当前插件列表；调整这些文件后请同步更新本页。
