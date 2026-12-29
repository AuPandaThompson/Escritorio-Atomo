# Luma Team · Gmail 版

**把一条工作消息接着做下去。** 在 Luma 里，可以把一段聊天交给 Agent，核对相关资料，整理成待办，再把答复带回原来的会话。邮件、日历、项目和知识库都在同一个 Windows 桌面工作台里。

[下载 Windows x64 · 0.24.4](https://github.com/AuPandaThompson/Luma/releases/download/v0.24.4/Luma-Team-0.24.4-Windows-x64.zip)　·　[安装与连接指南](guide/START.md)　·　[版本发布页](https://github.com/AuPandaThompson/Luma/releases/tag/v0.24.4)　·　[SHA-256](SHA256SUMS.txt)

## 第一次使用

1. 在 **Releases** 下载 **Luma-Team-0.24.4-Windows-x64.zip**。GitHub 自动生成的 Source code 只包含此发布仓库的说明文件。
2. 核对下载文件，完整解压到较短的本地路径。双击 `Windows\Luma-Team.exe`，保留它旁边的全部文件。当前 Windows 版为便携 ZIP，未做 Luma 发布者代码签名。
3. 填写显示名称。按需连接自己的账号。可以只接邮箱，也可以让钉钉、飞书和邮箱一起工作。AI 默认为未配置。

```powershell
Get-FileHash -LiteralPath .\Luma-Team-0.24.4-Windows-x64.zip -Algorithm SHA256
```

预期 SHA-256 为 `cebd7255a36a7701fbae987c06d244cc0658a08dac73e39dc4f105959812f1e5`。

## 连接什么，自己决定

| 入口 | 这版可以做什么 | 需要准备 |
|---|---|---|
| 邮件 | 默认 Gmail，支持手写、回复、转发、收件人、抄送、密送和附件。可切换 Outlook.com、Microsoft 365 或手动配置其他 IMAP 和 SMTP 邮箱 | Gmail 应用专用密码或自己的 Google 桌面应用。微软账户使用本人或组织的 Entra 桌面应用。每个工作区绑定一个邮箱地址 |
| 消息 → 钉钉 | 单聊和群聊、查找历史、范围同步。日历和待办可分开连接 | 本机钉钉 CLI 授权，确认组织和范围 |
| 消息 → 飞书 | 在独立网页登录，或接入原生会话。授权后可查看单聊与群聊、翻页、查消息、引用回复、转待办和交给 Agent | 原生接入需自建应用的用户权限。发送另行授权。网页版单独登录，不会自动把网页记录导给 Agent |
| Agent 中心 | 基于选定的工作资料查找、起草、追问，处理清单和交付文件。飞书回复可填回当前登录期间的原会话，核对后发送 | 本人提供兼容 Responses 的服务地址、模型与密钥，单独决定是否允许处理工作内容 |
| 工作空间 | 看板、知识库、工作仓库、浏览器、产品反馈和研发发布记录 | 自己创建项目，选择可访问的资料来源 |

飞书应用会话在前台定时刷新。复杂附件和互动卡片请用飞书查看。钉钉的历史补齐、日历、已读联动和托管回复没有扩展到飞书。服务端保留范围、管理员策略、接口额度和个人授权会影响实际可用功能。

## 数据和升级

- 首次安装是空工作区。发布文件不含可用的个人密钥、账号、组织通讯录、邮箱存档、知识库、聊天备份或模型额度。连接服务时只在对应的配置页输入凭据。
- 工作库留在当前 Windows 用户下。启用 AI 后，相关内容可能发往所选服务，使用前请确认有权限。对外发送前核对目标和内容。
- 升级前先备份并退出旧版，解压到新目录。换电脑可使用加密工作库备份或对话备份，单独保管口令，在新设备重新授权。不要把运行后的数据目录或备份上传到此仓库。
- [连接排查](guide/LUMA_SETUP.md)　·　[离线图文指南](https://github.com/AuPandaThompson/Luma/releases/download/v0.24.4/Luma-Team-0.24.4-Guide.html)

本仓库用于发布 Windows 应用和使用说明。第三方许可证随包保留，见 Windows 目录的 LICENSE、LICENSES.chromium.html、resources/licenses 和 resources/harness。
