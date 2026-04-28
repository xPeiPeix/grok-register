# Grok Register

面向 `x.ai` 注册批处理的一体化项目，提供控制台、注册执行器、WARP 网络出口、`grok2api` token 落池和运行时环境。

## 功能

- 命令行直接跑注册
- 在 Web 控制台里创建批量任务
- 给每个任务独立配置出口、邮箱参数和 sink
- 实时查看每个任务的轮次、成功数、失败数和日志
- 注册成功后自动把 `sso` 推入 `grok2api` 兼容接口

## 在外部项目中调用 grok2api API

注册成功的 sso token 会自动写入内置 grok2api，任何项目都可通过 OpenAI 兼容接口消费。

### 服务端点

| 项 | 值 |
|---|---|
| API Endpoint（域名，推荐） | `https://<你的子域>`（需 CF Access path bypass，见下文） |
| API Endpoint（IP 直连，备用） | `http://<你的服务器IP>:18000` |
| Admin 面板 | `http://<你的服务器IP>:18000/admin` |
| 鉴权方式 | OpenAI 兼容 `Authorization: Bearer <API_KEY>` |
| API Key 字段 | `.env` 中的 `GROK2API_API_KEY`（用于 v1 接口） |
| Admin Key 字段 | `.env` 中的 `GROK2API_APP_KEY`（用于 admin 面板/接口） |

> ⚠️ **API_KEY 与 APP_KEY 是两个不同的 key**：前者给应用调 `/v1/*`，后者给管理员登录 `/admin` 与 `/v1/admin/*`。生产部署时**两个都必须在 `.env` 中设置非空强随机值**。如果 `GROK2API_API_KEY` 为空且端口对外暴露，等同于公网无鉴权——任何人都能消费你的 token 池。

### 可用模型

通过 `GET /v1/models` 拉最新列表；当前包含：

- `grok-auto`
- `grok-3` / `grok-3-mini` / `grok-3-thinking`
- `grok-4` / `grok-4-thinking`

### curl 示例

```bash
# 域名调用（需 CF Access /v1/* 配 Bypass policy；或者你压根没启用 CF Access）
export GROK_API_BASE="https://<你的子域>"
# 或 IP 直连（绕过任何 edge 拦截，最简单）
# export GROK_API_BASE="http://<你的服务器IP>:18000"
export GROK_API_KEY="<填你 .env 里的 GROK2API_API_KEY>"

curl "$GROK_API_BASE/v1/chat/completions" \
  -H "Authorization: Bearer $GROK_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "grok-3",
    "messages": [{"role":"user","content":"你好"}],
    "stream": false
  }'
```

### Python (OpenAI SDK 兼容)

```bash
pip install openai
```

```python
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.environ["GROK_API_KEY"],
    base_url=f"{os.environ['GROK_API_BASE']}/v1",
)

resp = client.chat.completions.create(
    model="grok-3",
    messages=[{"role": "user", "content": "你好"}],
)
print(resp.choices[0].message.content)
```

### Cloudflare Access 注意事项

如果用 CF Access 保护了整域（如通配 `*.<你的域名>`），浏览器访问会被重定向到登录页，纯程序化调用会失败。三种解法任选其一：

- **path bypass**（推荐，浏览器 OTP 保护与 API 程序化调用并存）：在 Zero Trust 新建一个 self-hosted application，hostname 选 `<你的子域>`、path 填 `v1/*`，policy 设 `Bypass + Everyone`。CF Access 按 path 具体程度匹配，`/v1/*` 走 Bypass、其他 path 继续走原通配 application 的 OTP。**应用层 `GROK2API_API_KEY` 必须设置非空强随机值兜底**，否则 = 公网无鉴权。
- **直连 IP+端口**（最简单）：用 `http://<服务器IP>:18000`，完全绕过 CF Access；缺点是 IP 暴露、无 HTTPS、IP 换了要改外部项目。
- **CF Access service token**（最严）：在 Zero Trust 创建 service token，请求每次带 `CF-Access-Client-Id` + `CF-Access-Client-Secret` 头，机器认证 + API_KEY 双层；缺点是每个客户端都要存这两个值。

### 安全建议

- API Key 通过环境变量或 secret manager 注入，**禁止硬编码进任何源代码**
- 公开仓库的所有示例一律用 `<YOUR_API_KEY>` 占位符
- 真实 key 只放部署机器的 `.env`（已被 `.gitignore`）
- 端口 `18000` 一旦对外暴露，必须确保 `GROK2API_API_KEY` 已设置非空强随机值

## 先决条件

这个项目要跑通，至少要有下面 3 个外部条件：

- 可用的网络出口
- 可被 `x.ai` 接受的临时邮箱域名
- 可接收 token 的下游 sink，例如 `grok2api`

现在仓库已经内置：

- `warp`：默认网络出口
- `grok2api`：默认 token sink

所以新部署时，你不需要再额外去拉其它仓库拼接。你还需要自己准备的，主要是临时邮箱 API 和对应域名。

## 最快启动方式

推荐第一次使用直接走 Docker。

```bash
git clone https://github.com/509992828/grok-register.git
cd grok-register
cp .env.example .env
docker compose up -d --build
```

如果需要改外网端口或 `grok2api` 后台口令，先编辑 `.env`。

启动后访问：

- `http://<你的服务器IP>:18600`
- `http://<你的服务器IP>:8000/admin`

然后在控制台里填写：

- `temp_mail_api_base`
- `temp_mail_admin_password`
- `temp_mail_domain`

其中 DuckMail 的推荐填法是：

- `temp_mail_api_base`: `https://api.duckmail.sbs`
- `temp_mail_admin_password`: 可留空；如果你要用 DuckMail 私有域名，再填 API Key
- `temp_mail_domain`: 可留空；留空时执行器会自动挑一个 DuckMail 公开可用域名

默认情况下：

- `browser_proxy` 和 `proxy` 已经预设为容器内的 `warp`
- `api.endpoint` 和 `api.token` 已经预设为容器内的 `grok2api`

所以第一次部署时，你通常只需要补全临时邮箱这一组参数。

## 改默认 admin/api key 的正确步骤

`grok2api` 把配置持久化到 `runtime/grok2api/data/config.toml`，环境变量 `GROK2API_APP_KEY` / `GROK2API_API_KEY` **仅在首次启动且 config.toml 不存在时**作为初始值。之后再改 `.env` **不会覆盖** config.toml，必须同步两处再重启：

```bash
# 仓库根目录下
NEW_APP_KEY="<新的强随机密码>"
NEW_API_KEY="<新的强随机密码>"

# 改 .env
sed -i "s|^GROK2API_APP_KEY=.*|GROK2API_APP_KEY=$NEW_APP_KEY|" .env
sed -i "s|^GROK2API_API_KEY=.*|GROK2API_API_KEY=$NEW_API_KEY|" .env
sed -i "s|^GROK_REGISTER_DEFAULT_API_TOKEN=.*|GROK_REGISTER_DEFAULT_API_TOKEN=$NEW_APP_KEY|" .env

# 同步改 config.toml
sed -i "s|^app_key = .*|app_key = \"$NEW_APP_KEY\"|" runtime/grok2api/data/config.toml
sed -i "s|^api_key = .*|api_key = \"$NEW_API_KEY\"|" runtime/grok2api/data/config.toml

docker compose restart grok2api
```

如果 `runtime/grok2api/data/` 目录还没生成（即从未启动过 grok2api），只改 `.env` 即可，env 会在首次启动时被写入 config.toml。

> ⚠️ 忽略这一步的后果：console 调用 grok2api admin 全部 401，注册成功的 token 永远不会进 grok2api token 池，调 `/v1/chat/completions` 永远返回 `No available tokens`。

## 宿主机启动方式

```bash
cp config.example.json config.json
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
sudo apt-get update
sudo DEBIAN_FRONTEND=noninteractive apt-get install -y xvfb chromium-browser
./deploy/start-console.sh
```

默认监听 `0.0.0.0:18600`。

宿主机模式最容易漏的就是浏览器依赖，至少补齐这 3 项：

- `pip install -r requirements.txt`，这里已经包含 `pyvirtualdisplay`
- `apt install xvfb`
- `apt install chromium-browser` 或自行安装 `google-chrome-stable`

如果你只想先把内置网络和 sink 起起来，也可以执行：

```bash
cp .env.example .env
docker compose up -d warp grok2api
```

## 命令行验证

在真正跑批之前，建议先用一次单轮验证检查链路：

```bash
cp config.example.json config.json
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
sudo apt-get update
sudo DEBIAN_FRONTEND=noninteractive apt-get install -y xvfb chromium-browser
python DrissionPage_example.py --count 1
```

## 当前配置模板

```json
{
  "run": {
    "count": 50
  },
  "temp_mail_api_base": "https://mail-api.example.com",
  "temp_mail_admin_password": "<your_admin_password>",
  "temp_mail_domain": "mail.example.com",
  "temp_mail_site_password": "",
  "proxy": "",
  "browser_proxy": "",
  "api": {
    "endpoint": "http://127.0.0.1:8000/v1/admin/tokens",
    "token": "",
    "append": true
  }
}
```

配置模板说明：

- 仓库里提供的是可公开分享的示例配置，不包含任何真实邮箱接口、真实域名、密码或 token
- 实际运行时，请把你自己的参数写进本机 `config.json` 或控制台系统配置里，不要把生产凭据提交回仓库
- 代码兼容旧版 `duckmail_*` 字段；现在也原生支持把 DuckMail 直接接到 `temp_mail_*` 这一套字段上

## 文档入口

- 新手快速上手：[docs/quickstart.md](docs/quickstart.md)
- 完整业务链路：[docs/business-flow.md](docs/business-flow.md)
- 配置字段说明：[docs/options.md](docs/options.md)
- 临时邮箱接口要求：[docs/temp-mail-api.md](docs/temp-mail-api.md)
- 模块边界和架构：[docs/architecture.md](docs/architecture.md)

## 项目结构

- [apps/console](apps/console)：控制台
- [apps/network-gateway](apps/network-gateway)：前置网络出口约定
- [apps/register-runner](apps/register-runner)：执行器模块说明
- [apps/token-sink](apps/token-sink)：结果落池说明
- [apps/worker-runtime](apps/worker-runtime)：运行时环境定义
- [deploy](deploy)：启动脚本和部署骨架
- [.env.example](.env.example)：一体化部署环境变量模板
- [docs](docs)：架构、流程、快速开始、配置说明
- [DrissionPage_example.py](DrissionPage_example.py)：当前主执行脚本
- [email_register.py](email_register.py)：临时邮箱适配层

## 兼容性说明

- 根目录命令行脚本继续保留，可直接使用
- 新增控制台和模块目录不会接管你现有生产目录
- 控制台任务全部运行在 `apps/console/runtime/tasks/` 下的独立目录里

## 致谢

- 感谢 [ReinerBRO](https://github.com/ReinerBRO) 对仓库整理、部署验证和整合方向的推动。
- 感谢 [XeanYu](https://github.com/XeanYu) 和 [chenyme](https://github.com/chenyme) 的开源项目与思路，这个仓库是在他们相关工作的基础上继续整理、集成和工程化。
- [kevinr229/grok-maintainer](https://github.com/kevinr229/grok-maintainer)
- [DrissionPage](https://github.com/g1879/DrissionPage)
- [grok2api](https://github.com/chenyme/grok2api)
