# CF Server Status

**全新版本无需自建管理服务器，用自己的电脑就能管理所有节点。** 监控面板和数据托管在 Cloudflare，部署后即使电脑关机，监控也会继续运行。

打开网页即可查看各台 Linux 主机的在线状态、CPU、内存、磁盘和网络流量。只有被监控的主机需要安装 Agent（采集程序）。

## 1. 在自己的电脑上初始化

支持 macOS、Ubuntu 和 Debian。在终端运行以下命令，脚本会检查依赖并生成配置文件 `.env`。

```bash
mkdir -p ~/sss-manager && cd ~/sss-manager
curl -fsSL https://raw.githubusercontent.com/lidalao/ServerStatus/master/sss.sh -o sss.sh
bash sss.sh init
```

## 2. 部署到 Cloudflare

在 Cloudflare 账号中启用 `workers.dev` 子域名，创建 API Token，授予目标账号的 **Workers Scripts 编辑** 和 **D1 编辑** 权限。

用编辑器打开 `.env`，首次部署只需填写两项，其他设置保留默认值。

```dotenv
CLOUDFLARE_ACCOUNT_ID=你的账号ID
CLOUDFLARE_API_TOKEN=你的API令牌
```

保存后运行以下命令。部署完成后，打开 `.env` 中的 `SSS_WORKER_URL` 即可看到监控面板。

```bash
bash sss.sh deploy
```

## 3. 添加和管理节点

以后只需在自己的电脑上运行以下命令，按菜单提示添加、修改、隐藏或删除节点。

```bash
cd ~/sss-manager
bash sss.sh
```

首次添加时，选择 **2**，填写节点信息。将生成的安装命令复制到被监控的 Linux 主机上执行，再打开监控面板查看数据。主机需要 Python 3 和 systemd，建议使用普通用户安装。

在另一台电脑上管理同一批节点时，完成第 1 步后，只需在新电脑的 `.env` 中填入原来的 `SSS_WORKER_URL` 和 `SSS_MANAGEMENT_TOKEN`，直接运行 `bash sss.sh`，无需重复部署。

> **请保管好 `.env` 和节点安装命令，其中包含凭据。** 面板默认公开，隐藏节点仍可通过公开接口查看，请勿在节点信息中填写敏感内容。

更多命令可运行 `bash sss.sh help` 查看，也可参考[配置示例](.env.sample)。
