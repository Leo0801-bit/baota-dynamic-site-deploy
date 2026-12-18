# baota-dynamic-site-deploy

一个用于 **阿里云 ECS + 宝塔面板** 部署动态网站的技能（Skill）。参考流程是 Node.js + MySQL + Nginx；也包含 Next.js、Express、NestJS、Python、PHP 等项目的适配提示。

适用于 Claude Code 和 DeepSeek Harness（DSH），也可作为人工部署手册。

## 这个 Skill 覆盖什么

- 阿里云 ECS 安全组、宝塔面板安装与登录（含视频里的 ECS 宝塔一键安装扩展）
- 宝塔 Node 项目创建、Node 版本选择、端口和运行用户
- MySQL 建库、导入/迁移、环境变量
- 前端静态站点 + `/api` 反向代理
- 域名绑定：阿里云 DNS A 记录 + 宝塔站点域名管理
- HTTPS、备案、`COOKIE_SECURE` 和登录 Cookie
- SMTP 邮箱验证码（QQ 邮箱测试 / 生产邮件服务）
- 阿里云短信配置及个人账号限制
- 高频故障：Nginx `location` 嵌套、`/api` 前缀被吃掉、源码泄露、`ER_BAD_DB_ERROR`、502/404、Node/PM2 路径问题
- 上线验收清单、给 Claude Code 的部署提示词

## 安装

### Claude Code（用户级）

macOS / Linux：

```bash
git clone https://github.com/Leo0801-bit/baota-dynamic-site-deploy.git ~/.claude/skills/baota-dynamic-site-deploy
```

Windows PowerShell：

```powershell
git clone https://github.com/Leo0801-bit/baota-dynamic-site-deploy.git "$HOME\.claude\skills\baota-dynamic-site-deploy"
```

### DeepSeek Harness（DSH，用户级）

```bash
git clone https://github.com/Leo0801-bit/baota-dynamic-site-deploy.git ~/.dsh/skills/baota-dynamic-site-deploy
```

Windows PowerShell：

```powershell
git clone https://github.com/Leo0801-bit/baota-dynamic-site-deploy.git "$HOME\.dsh\skills\baota-dynamic-site-deploy"
```

### 项目级（随项目提交，团队共享）

```bash
mkdir -p .claude/skills
git clone https://github.com/Leo0801-bit/baota-dynamic-site-deploy.git .claude/skills/baota-dynamic-site-deploy
```

安装后新开一个 Claude Code / DSH 会话，技能名称为 `baota-dynamic-site-deploy`。如果没出现，重启客户端。

## 使用

在 Claude Code 中：

```text
使用 baota-dynamic-site-deploy 技能，把这个项目部署到我的阿里云服务器和宝塔面板。

先检查项目结构、构建命令、启动命令、端口、API 前缀、数据库迁移和环境变量，再按流程部署。
```

或直接让 Agent 排查：

```text
用 baota-dynamic-site-deploy 排查：宝塔 Node 项目已启动，但公网 /api/health 返回 404。
```

Agent 会先确认项目事实（框架、构建/启动命令、端口、API 前缀、数据库），再按“服务器/宝塔 → 数据库 → 上传 → 环境变量 → Node 项目 → Nginx → 域名/HTTPS → 验证码”的顺序处理。

## 内容结构

```text
baota-dynamic-site-deploy/
├── SKILL.md      # 技能正文（Agent 读取）
├── GUIDE.md      # 面向人的完整部署流程与视频对照
├── README.md     # 本文件
├── .gitignore
└── LICENSE       # MIT
```

## 重要说明与限制

- 这是一个 **部署流程技能**，不会替你购买服务器、域名、短信签名，也不会自动获得任何云服务权限。
- 视频教程示例为 Node 16 + MongoDB；本 Skill 的实战参考是 Node 20/22 + MySQL。其他项目请按实际技术栈调整，不要照抄端口、数据库名或启动命令。
- 宝塔面板不同版本的菜单名称可能略有差异；“Node 项目”可能在“网站”标签下，也可能在左侧独立菜单。
- 手机短信：阿里云当前对个人账号的短信签名实名报备有严格限制，可能需要企业认证或改用短信认证产品；请以阿里云控制台最新要求为准。
- 不要将数据库密码、SMTP 授权码、AccessKey 或 `.env` 提交到 Git、发给他人或发到截图里。
- 生产环境务必配置 HTTPS、数据库备份、最小权限账号，并确认 3000 端口没有对公网开放。

## 参考

- 阿里云短信服务文档：https://help.aliyun.com/zh/sms/
- 宝塔面板文档：https://docs.bt.cn/
- 本 Skill 基于实际部署阿里云 ECS + 宝塔 + Node.js + MySQL 网站的过程整理。

## License

MIT，见 [LICENSE](LICENSE)。
