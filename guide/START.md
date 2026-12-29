# Escritorio Átomo 0.24.5 · 从一台新电脑开始

Escritorio Átomo 把消息、邮件、项目资料和 Agent 放在一个工作台里。首次打开是空工作区。邮件目前支持 Gmail。钉钉和飞书可以单独连接，也可以同时使用。无需预先配置 AI。

## 安装与升级

1. 使用本人的 Windows x64 账号。下载 **Escritorio-Atomo-0.24.5-Windows-x64.zip**，与发布页的 SHA-256 核对。在 PowerShell 运行 `Get-FileHash -Algorithm SHA256 -LiteralPath .\Escritorio-Atomo-0.24.5-Windows-x64.zip`。
2. 选择较短的本地路径并完整解压，例如有足够空间的磁盘根目录下的 Atomo 文件夹。打开 `Windows\Escritorio Átomo.exe`。不要只移动 EXE。机器需允许程序运行。遇到组织限制请交由管理员核验。
3. 选择「连接我的账号」并填写称呼。可以跳过暂时用不到的服务，之后在「设置 → 个人连接」补充。所有服务使用本人凭据。启动时不会借用发布者的账号或密钥。
4. 同一台电脑升级请先退出旧版工作台并备份工作库，解压到全新目录。保持原 Windows 用户和配置目录，已配置的连接会继续保留。旧版未绑定地址的密钥需重新配置。

## 邮件

| 选项 | 连接方法 | 验证 |
|---|---|---|
| Gmail，默认 | 填写完整地址及 [Google 应用专用密码](https://support.google.com/accounts/answer/185833?hl=zh-Hans)。若使用该方式，需要启用两步验证并允许签发应用专用密码。切勿填日常登录密码 | 核对收件箱与发件权限。收件为 imap.gmail.com 993，发件为 smtp.gmail.com 465，均使用 TLS |
| Gmail，Google 授权 | 点击「使用 Google 授权」，在 [Google Cloud](https://console.cloud.google.com/auth/clients) 准备允许该用户登录的桌面应用，填写其客户端 ID 和客户端密钥，在系统浏览器授权 | [桌面 OAuth 流程](https://developers.google.com/identity/protocols/oauth2/native-app) 使用临时回环地址。邮件作用域为 `https://mail.google.com/`，需允许离线访问 |
| Outlook.com 与 Hotmail | 在 Outlook 页选择个人邮箱，填写本人邮箱与 [Microsoft Entra](https://entra.microsoft.com/) 中支持个人账号的应用 ID，平台选「移动和桌面应用」，重定向设为 `http://localhost` | 由本人在系统浏览器授权。收件 outlook.office365.com 993，发件 smtp-mail.outlook.com 587，先 STARTTLS 再认证 |
| Microsoft 365 | 在 Outlook 页切换工作或学校账号。使用组织允许的桌面应用 ID，同样注册回环地址 | 发件使用 smtp.office365.com 587。确认管理员允许 IMAP 与 SMTP AUTH。授权需 [Exchange 委派权限](https://learn.microsoft.com/en-us/exchange/client-developer/legacy-protocols/how-to-authenticate-an-imap-pop-smtp-application-by-using-oauth) IMAP.AccessAsUser.All、SMTP.Send 和 offline_access |
| 其他邮箱 | 输入完整地址、客户端授权码或服务商允许的密码。核对收发服务器域名、端口和登录用户名。自动建议的域名需与服务商文件比对 | 仅支持已启用 IMAP 和 SMTP 的邮箱。要求有效证书，993 和 465 直接使用 TLS，143、587、25 须支持 STARTTLS |

每个工作区仅绑定一个邮箱地址。连接后分别核对收件和发信验证结果。可手动写信、回复、转发、加附件、抄送和密送。若发信结果不明，先检查已发送文件夹和目标，避免重复提交。退出邮箱会清除本机连接，已经保存的摘录仍会保留。

## 消息

### 钉钉

使用所在组织允许的钉钉 CLI（dws.exe）。在「消息 → 钉钉」点「检测并连接钉钉」，按提示在本机完成官方授权，核对本人身份和组织，再选择消息、日历、待办等同步范围。开启已读联动会在前台读到最新消息后回写。可在同步中心检查进度和缺口。未开启的范围不会被默认选中。知识库另行勾选。

### 飞书

只想查看和处理飞书消息时，可使用「消息 → 飞书 → 登录飞书网页版」。网页登录独立保存，通过工具栏退出。网页本身的可用性由飞书和组织登录策略决定，Átomo 不会从该页面提取会话交给 AI。

如需在 Átomo 的会话里搜索、引用、转待办或使用 Agent，请按以下步骤操作。

1. 在 [飞书开发者后台](https://open.feishu.cn/app) 准备本人有权使用的企业自建应用，在安全设置中登记重定向地址 `http://127.0.0.1:39543/feishu`。应用须已发布到本人可用范围，并允许用户身份访问。组织若不允许将应用密钥用于个人电脑，请使用网页版。
2. 申请用户权限 `offline_access`、`im:chat:read`、`im:message.group_msg:get_as_user`、`im:message.p2p_msg:get_as_user`，并允许获取本人的身份信息。可按需申请 `contact:user.base:readonly` 以识别姓名，`search:message` 以查找聊天记录。需要本人发送时另外启用 `im:message.send_as_user` 和 `im:message`。权限名称和可开范围以租户实际后台及[飞书文档](https://open.feishu.cn/document/uAjLw4CM/ukTMukTMukTM/reference/im-v1/message/list)为准。
3. 在「接入 Átomo 消息与 AI」中填写自己的 App ID 与 App Secret。按实际权限勾选选项并前往系统浏览器授权。确认 Átomo 显示的身份和权限。默认不会代人发送。新工作区首次绑定后需使用相同应用和身份重新连接。
4. 打开单聊或群聊。搜索框可按当前列表过滤，已授权搜索时按 Enter 查记录。Enter 发送，Shift + Enter 换行。引用和建议回复可先编辑。转交 Agent 时可先删改片段，返回时可将回复填回原会话，自己核对后发送。
5. 在「管理」调整权限或断开连接。断开应用会清空临时会话和草稿，独立网页登录需另行退出。若希望服务端也失效，请在服务商处撤销授权。

飞书应用连接在前台定时刷新当前会话，可向上翻页和手动刷新。图片、文件及复杂互动卡片可在飞书查看。飞书不继承钉钉的历史补齐、已读联动、会议和托管能力。

## AI 和个人资料

在「个人连接 → AI 与隐私」或设置的 AI 连接区填入自己信任的 HTTPS Responses 完整地址、个人密钥及该服务可用的模型名。地址需以 `/v1/responses` 结束。保存后先测试，短请求可能产生费用。按需授权工作内容和后台建议。模型、工具和连续对话的支持情况取决于服务商与个人额度。

只向组织允许的服务提交工作信息。使用建议、翻译、Agent 或后台处理时，相关消息、邮件和资料片段可能发给所选 AI 服务。飞书应用的翻译与建议需主动点击。建议和自动发送分别控制。知识库只选择自己有权限的目录。浏览器书签请使用不带口令和访问令牌的地址。

## 看宽报表

打开网页默认适宽，正常排版保持原比例。固定宽度的报表会随阅读区缩小。想同时看全短报表，可点「整页」。需要看清数字时，用加减按钮、百分比选择器、Ctrl 加滚轮或 Ctrl 加减键调整。Ctrl + 0 回到 100%，点「适宽」恢复自动调整。横向滑杆可快速移动到最右侧。展开阅读后按 Esc 返回。

手动比例可在 25% 至 500% 之间调整，按网站保存。长页面在适宽下仍可向下滚动。内嵌表格如果有单独的滚动条，需要在表格内移动。网页未加载或自行隐藏的内容不会通过缩放补出。

## 使用和迁移

- 在 Agent 回复里点复选框可以记录完成状态。关联实际待办前请核对对象，未关联清单只改变当前会话里的勾选。点击文件可预览或导出，表格可按现有控件操作。
- 钉钉消息和日历按所选范围补齐。同步中心可暂停、继续或选择更早日期。日期范围仅适用于可访问且仍保留的记录。会话未读和置顶状态的覆盖与历史正文分开计算。
- 本机工作区按 Windows 用户隔离，升级沿用旧公开版的配置目录。同一 Windows 账号不要交给多人共用。换账号请使用独立 Windows 用户。换电脑请使用同步中心的对话备份或工作库导出功能，单独保管口令，并在新机重新连接服务。整库恢复前先备份当前内容。
- 软件包可分发，运行后的工作目录、个人备份和测试输出请自己保管。不要转发授权码、真实资料或密钥。
