# bookish-waddle
oodle
# TG 号池平台

本地运行的 Telegram 多账号管理平台：多号同时在线、频道消息采集、机器人自动签到、Web 界面实时查看。

![界面预览](docs/screenshot.jpg)

## 功能

- **多账号管理**：多个 TG 账号同时在线，独立 session 落盘
- **扫码 / 手机号登录**：两种登录方式，支持 2FA
- **频道消息采集**：自动抓取指定频道的新消息
- **机器人自动签到**：自动点击按钮（签到 / 领取）、自动发指令
- **批量任务**：号池内所有账号执行同一任务，失败自动跳过
- **Web 界面**：仿 Telegram 网页端，实时看到每个账号在做什么
- **多实例**：同一台机器跑多套独立环境

## 快速开始

### 1. 安装依赖

```bash
pip install aiohttp telethon
```

### 2. 配置

复制 `.env.example` 为 `.env`：

```bash
TG_API_ID=你的api_id
TG_API_HASH=你的api_hash
TG_PROXY=127.0.0.1:7888   # 可选
```

api_id / api_hash 在 https://my.telegram.org 申请。

### 3. 启动

```bash
python server.py
```

浏览器打开 http://127.0.0.1:8765/

### 4. 登录账号

界面上点「+ 新建账号」，输入名称后扫码登录。session 会自动保存在 `pool/` 目录，之后免登录。

## 目录说明

| 文件 | 作用 |
|---|---|
| `server.py` | 平台后端（端口 8765） |
| `tg.py` | Telegram 客户端封装 |
| `manage.py` | 多实例管理（list / start / stop） |
| `web/index.html` | Web 界面 |

## 多实例

```bash
python manage.py start main      # 启动一个实例
python manage.py list            # 查看所有实例
python manage.py stop main       # 停止
python manage.py stopall         # 全部停止
```

## 数据目录（不提交）

运行时自动创建，**请勿提交到仓库**：

- `pool/` — 账号 session（等于账号密码，绝对不能泄露）
- `out/` — 日志与抓包
- `config.json` — 全局配置（含手机号）
- `instances.json` — 多实例注册表

## 注意

- 所有凭证、session 都不在仓库里，需要自己登录获取
- 仅供本地个人使用
- Telegram 对频繁操作有限制，号多时注意间隔

## License

MIT


