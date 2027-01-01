# ServerStatus

用一个网页查看多台 Linux 服务器的在线状态、CPU、内存、磁盘、负载、网络速率和月流量。Linux Agent 主动连接 Cloudflare，浏览器通过 WebSocket 接收更新。节点上下线时，可通过 Telegram 发送通知。

**第一次使用**，在管理机上部署一次 Cloudflare 服务，再到每台 VPS 安装 Agent。已有服务可以直接跳到[节点管理](#节点管理)、[更新与迁移](#更新与迁移)或[换机恢复](#换机恢复)。想先看效果，可运行[本地演示](#本地演示)。

> **公开范围**　默认网页和状态接口均可公开访问。隐藏节点只改变网页显示，公开数据仍包含该节点的名称、用户名、主机标识、位置和指标。请使用可公开的标识，避免填入真实内网地址或其他私密信息。

## 部署前准备

| 位置 | 需要准备 | 用途 |
| --- | --- | --- |
| Cloudflare 账号 | 启用 workers.dev 子域名，准备 Account ID 和目标账号的 API Token，授予 Workers Scripts 编辑、D1 编辑权限 | 运行 Worker、静态网页、Durable Object、每分钟定时任务及两个 D1 数据库 |
| 管理机 | macOS、Ubuntu 或 Debian，Bash 和 Git。部署需要 curl、jq、Node.js 22+ 和 npm | 发布服务、管理节点。日常节点管理只需 Bash、curl 和 jq |
| 被监控的 VPS | Linux，建议 Ubuntu 或 Debian，需有 Python 3、systemd 用户服务和 curl，能访问 GitHub 与 Worker | 安装标准库 Python Agent，主动建立出站 WSS 连接，无需开放入站监控端口 |

当前版本仅支持 Cloudflare 后端。原来自托管服务的 TCP Agent 无法连接新版 Worker。迁移这类节点时，请保留原环境，先在新服务注册并验证节点，再停用旧服务。

## 首次部署

### 1. 在管理机获取代码

```bash
git clone --branch master https://github.com/lidalao/ServerStatus.git
cd ServerStatus
bash ./sss.sh init
```

`init` 会检查依赖并生成权限为 `600` 的 `.env`。缺少 curl 或 jq 时，macOS 需要预装 Homebrew，Ubuntu/Debian 使用 apt-get，可能需要 sudo。缺少合适的 Node.js 或 npm 时，脚本下载并校验 Node.js 22，安装到 `~/.local/share/sss/node`，无需替换系统版本。

### 2. 填入账号信息并发布

用编辑器打开脚本旁的 `.env`，首次部署只需填写以下两项。请将占位文字替换为自己的值，其他字段保留模板默认值。

```dotenv
CLOUDFLARE_ACCOUNT_ID=你的账号ID
CLOUDFLARE_API_TOKEN=你的部署令牌
```

```bash
bash ./sss.sh deploy --plan
bash ./sss.sh deploy
```

第一条命令只预览步骤，不联网或写入配置。第二条会安装锁定版本的依赖、检查构建、查找或创建业务 D1、应用迁移、发布网页与 Worker、配置 Secrets、验证管理接口并保存恢复快照。无需执行 `wrangler login` 或修改 `wrangler.toml`。

部署成功后，脚本把数据库 ID、Worker 地址和管理令牌写回 `.env`。用浏览器打开其中的 `SSS_WORKER_URL`，首次看到空列表是正常的。访问该地址下的 `/api/health` 应返回 `{"ok":true}`。如果部署中断，保留已写回的配置，解决报错后重试 `deploy`。

### 3. 注册并安装第一个节点

1. 在管理机执行 `bash ./sss.sh`，选择 **2**，按提示填写名称、位置和类型。
2. 等待远端保存成功。把 CLI 输出的完整安装命令复制到目标 VPS，使用准备长期运行 Agent 的普通用户执行。命令含该节点的密码，请避免共享终端记录、截图或公开日志。
3. 在 VPS 上检查服务和注销后运行设置。

```bash
systemctl --user is-active sss-agent
loginctl show-user "$(id -un)" -p Linger
```

预期分别得到 `active` 和 `Linger=yes`。打开网页确认节点出现、指标持续刷新。安装器会检查用户服务并启用 linger，主机策略可能要求 sudo。以 root 安装或更新需要每次明确输入 `y`，确认后 Agent 将以 root 运行。

## 节点管理

在管理机运行 `bash ./sss.sh`。如果只管理已有节点，另一台机器只需下载 [sss.sh](https://raw.githubusercontent.com/lidalao/ServerStatus/master/sss.sh)，在同目录创建权限为 `600` 的 `.env`，填写 `SSS_WORKER_URL` 和 `SSS_MANAGEMENT_TOKEN`。无需提供 Cloudflare 部署凭据。

| 菜单 | 操作 | 结果 |
| --- | --- | --- |
| 1 | 查看节点 | 可重新获取含节点凭据的安装命令 |
| 2 | 添加节点 | 生成节点凭据，保存成功后输出安装命令 |
| 3 | 删除节点 | 撤销上报权限并清理指标，VPS 服务需另行卸载 |
| 4 | 修改节点 | 编辑名称、位置、类型和月流量起始日（1–31） |
| 5 | 隐藏或显示 | 只影响网页列表，上报和通知继续 |
| 0 | 退出 | 结束本次管理会话 |

CLI 启动时读取一次配置，查看不会写入。每次修改完成后立即提交，不需要再次部署。多人同时编辑时，服务端会检查版本号，拒绝覆盖较新的配置。提交失败后 CLI 会重新读取远端状态，请核对后再修改。

## 配置参考

完整模板见 [.env.sample](.env.sample)。每行写一个 `KEY=VALUE`，可以使用成对引号。脚本不会执行命令或展开变量，请将注释放在独立行。非空环境变量优先。多套部署可用 `SSS_ENV_FILE="$HOME/.config/sss/prod.env" bash ./sss.sh` 指定配置文件。

| 字段 | 何时设置 |
| --- | --- |
| `CLOUDFLARE_ACCOUNT_ID`、`CLOUDFLARE_API_TOKEN` | 部署、更新、恢复和同步使用，留在管理机 |
| `SSS_WORKER_NAME`、`SSS_D1_NAME` | 均默认使用 `sss-server-status`。同账号部署多套独立服务时分别指定不同的名称 |
| `SSS_D1_ID` | 业务库 ID，首次部署自动写入。后续更新保留 |
| `SSS_WORKER_URL` | 对外 HTTPS 地址，默认自动写入 workers.dev 地址，也可使用已配置的自定义域名 |
| `SSS_MANAGEMENT_TOKEN` | 首次部署自动生成，可读取和修改全部节点配置，需妥善保管 |
| `TG_BOT_TOKEN`、`TG_CHAT_ID` | 同时填写开启 Telegram 上下线通知，同时留空关闭 |
| `SSS_REALTIME_INTERVAL` | 有网页订阅时的上报间隔，整数 1–60 秒，默认 2 秒 |
| `GITHUB_RAW_URL` | 单文件 CLI 下载部署源码和安装器下载 Agent 的来源，默认指向本仓库 master，可固定到可信标签 |
| `SSS_SETTINGS_BASELINE` | 自动保存的字段摘要，用于检测多台管理机上的修改，请勿手改 |

修改通知或采样间隔后执行 `bash ./sss.sh update`。当前 Agent 会自动接收新间隔。没有可见网页订阅时固定每 60 秒上报。浏览器标签页转入后台会断开订阅，回到前台后重新连接。

超过 180 秒未收到心跳视为离线。定时任务每分钟检查一次，首次检查只记录初始状态，之后在状态变化时通知。月流量按 UTC 日期分周期，起始日超出当月天数时取月末。重启或发布可能丢失最近一分钟未保存的增量，请勿将监控值用于精确计费。

## 更新与迁移

GitHub 源码、Cloudflare 服务和 VPS 上的 Agent 分别更新。**已有安装切换到 master 时，只调整下载源，保留原令牌、地址与数据库 ID。** 若已指定其他可信分支或标签并希望继续使用，可保留现有来源。

### 管理机与 Cloudflare

源码安装在工作区干净时执行以下命令。单文件安装则重新下载 [最新版 sss.sh](https://raw.githubusercontent.com/lidalao/ServerStatus/master/sss.sh) 到原目录，保留相邻的 `.env`。

```bash
git switch master
git pull --ff-only origin master
```

检查管理机 `.env` 中的下载源。旧配置不会随 Git 更新自动改变，换机恢复也会带回原先保存的值。

```dotenv
GITHUB_RAW_URL=https://raw.githubusercontent.com/lidalao/ServerStatus/master
```

```bash
bash ./sss.sh update --plan
bash ./sss.sh update
```

源码目录中的 `update` 发布当前本地文件。单文件 CLI 使用 curl 和 tar 从指定来源获取源码。更新要求已有的 D1 ID、Worker 地址和管理令牌齐全。最早的 WSS Agent 只接受 1、3、60 秒，升级期间请先保持原兼容间隔，全部节点升级后再切换到其他值。

### VPS 上更新或卸载 Agent

以原安装用户在独立临时目录执行下列命令。显式传入下载源会覆盖安装器保存的旧来源。选择 **1** 更新并沿用节点凭据，选择 **2** 停止并卸载当前用户的服务。

```bash
(
  cd "$(mktemp -d)" || exit 1
  export GITHUB_RAW_URL=https://raw.githubusercontent.com/lidalao/ServerStatus/master
  curl -fsSL "$GITHUB_RAW_URL/agent/sss-agent.sh" -o sss-agent.sh &&
    bash ./sss-agent.sh
)
```

安装器退出时会删除自身，包括取消和失败的情况。请勿直接运行仓库内的安装器。程序与来源配置位于 `~/.local/share/sss/agent/`，用户服务位于 `~/.config/systemd/user/sss-agent.service`。服务文件和进程参数含节点凭据，请勿公开粘贴。

## 换机恢复

1. 在原管理机用完整配置成功执行一次新版 `bash ./sss.sh update`，确认已保存恢复快照。首次建立备份时只使用一台管理机。
2. 在新机器获取代码并执行 `bash ./sss.sh init`。填入同账号的两项 Cloudflare 凭据。使用自定义 Worker 名称时，同时填写 `SSS_WORKER_NAME`。
3. 再次运行 `bash ./sss.sh init`。缺少管理或数据库配置时，脚本只读查询远端备份并回写本机配置。已有完整配置会保留。运行 `bash ./sss.sh` 核对节点列表。

**同步前先保存本地修改。** `bash ./sss.sh sync` 会用远端快照覆盖未发布的本地部署设置，保留本机 Cloudflare 凭据。正常 `update` 会自动合并不同字段的修改。同一字段发生冲突时，先记录期望值，再同步、重新编辑并发布。

恢复快照位于独立的 `sss-recovery-<Worker 名称摘要>` D1 数据库，包含管理令牌和 Telegram 配置，不含 Cloudflare 账号 ID 和 API Token。该库未绑定到公开 Worker，拥有 D1 读取权限的人仍能读取内容。快照用于恢复部署设置，业务库中的节点和指标需单独备份。

## 故障排查

| 现象 | 检查与处理 |
| --- | --- |
| 网页可用但节点一直离线 | 在 VPS 运行 `journalctl --user -u sss-agent -n 50 --no-pager`，核对地址和节点是否已删除，确认边缘访问规则允许 Agent 连接 `/api/agent/ws` |
| SSH 注销后离线 | 用安装用户检查 `Linger=yes`，必要时执行 `sudo loginctl enable-linger "$(id -un)"` |
| 提示 Failed to connect to bus | 使用原用户重新登录，检查 systemd 用户管理器、libpam-systemd 和 dbus-user-session，避免手工修改运行目录权限 |
| 管理接口拒绝访问 | 核对 Worker 地址和管理令牌是否属于同一部署，排查环境变量覆盖 |
| 找不到恢复快照 | 旧部署需先用原完整配置更新。若发布成功但备份失败，保留该配置修复后重试 |
| 提示部署锁占用 | 检查另一台机器是否正在发布。异常中断后锁最多保留 15 分钟 |
| Telegram 没有消息 | 确认两项配置已一起发布，并等待首次状态记录后的下一次上线或下线 |

## 本地演示

在没有生产配置的独立工作目录中使用 Node.js 22+ 和 npm 即可启动演示，无需 Cloudflare 账号。

```bash
npm ci
npm run smoke:local
```

访问 <http://127.0.0.1:8788>。首次启动会生成四个模拟节点，网页只展示其中两个。另开终端运行以下命令，可测试显示隐藏、修改和删除。

```bash
SSS_WORKER_URL=http://127.0.0.1:8788 SSS_MANAGEMENT_TOKEN=local-test-token bash ./sss.sh
```

本地令牌仅用于回环地址测试。按 Ctrl+C 停止，数据保存在 `.wrangler/manual-state`。端口被占用时可用 `SSS_SMOKE_PORT=8789 npm run smoke:local` 并同步调整管理地址。

## 开发与验证

```bash
npm ci
npm run test:local
# 如需启动独立开发环境，在完成迁移后启动 8787 端口
npm run db:migrate:local
npm run dev:local
```

完整测试还需 Bash、curl、jq、Python 3 和本地回环网络。测试使用本地 Worker、D1 和模拟的 Cloudflare 发布接口，不会发布到生产账号。提交前请检查暂存内容，排除私有配置、运行数据、日志和含凭据的命令。

- [架构、接口与验证范围](cloudflare/DESIGN_AUDIT.md)
- [Worker 实现](cloudflare/worker.js) · [数据库迁移](cloudflare/migrations/) · [网页](service/web/)
- [管理 CLI](sss.sh) · [部署脚本](scripts/deploy-cloudflare.mjs) · [Linux Agent](agent/client-linux.py)
- [MIT 许可证](LICENSE)
