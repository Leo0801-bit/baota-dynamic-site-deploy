---
name: baota-dynamic-site-deploy
description: 在阿里云 ECS + 宝塔面板部署或排查动态网站（Node.js + MySQL 参考流程，也适用于 Next.js/Express/NestJS 等）。用于上传项目、安装 Node 项目、配置 MySQL、Nginx 反向代理、修复 /api 404/502、ER_BAD_DB_ERROR、Nginx location 报错、源码泄露、SMTP 邮箱验证码、阿里云短信和 HTTPS。Use when deploying a full-stack app built with Claude Code or another AI to Alibaba Cloud / 宝塔.
---

# 宝塔面板部署动态网站（Node.js + MySQL 参考流程）

这是一套已经实际跑通的部署 playbook。参考案例：阿里云 ECS + 宝塔 + Node.js 后端（端口 3000）+ MySQL + Nginx + 宝塔 Node 项目 + 邮箱/短信验证码。其他技术栈可以复用整体顺序，但要先识别框架和启动方式，不要照抄 Node 命令。

## 0. 给执行 Agent 的硬性规则

- 先确认命令是在**用户本机 Windows**还是**阿里云服务器**执行。`C:\Users\...>` 是本地；`root@iZ...:~#` 才是服务器。不要把 Linux 命令敲在 Windows CMD。
- 不要把 Nginx 配置写进 `server.js`、`index.html` 或任何 `.js`/`.html` 文件。`location`、`proxy_pass` 只属于 Nginx。
- Nginx 的 `location` 不能嵌套在另一个 `location` 里。用宝塔“反向代理”界面生成代理，比让新手手贴配置安全。
- 不要为了修项目去执行 `apt install nodejs`、`apt install npm`，也不要下载 Windows 版 PHP 上传到 Linux 服务器。宝塔有自己的 Node/PHP 路径。
- 不要同时用“宝塔 Node 项目”和全局 PM2 启动同一个应用，否则会争抢端口。
- 不要把数据库密码、SMTP 授权码、AccessKey、`.env` 内容发到回复或截图里。用户暴露过就提醒轮换。
- 任何生产配置改动前先备份；Nginx 改坏了用宝塔“历史文件”恢复。
- 默认让 Node 只监听 `127.0.0.1`，公网只开 80/443，**不要开放 3000 端口**。
- 阿里云安全组和宝塔“安全 → 系统防火墙”是两层防火墙，80/443/面板端口要两层都放行；不要使用“全部端口/1-65535”一键放行。教程里开放 3000 是为了演示直连后端，生产不建议照抄，改用 Nginx 同源 `/api` 反代。
- 视频参考教程（Node 项目、数据库安装、域名绑定）只是流程参考：视频示例用 Node 16 + MongoDB，本项目实际用 Node 20/22 + MySQL；**Node 版本、数据库类型、目录结构、端口和 API 前缀都以当前项目为准**。
- 宝塔面板的登录地址、端口和安全入口必须以安装结果或 `bt 14` 为准，不要凭“IP:8888”猜测；面板账号密码也不要写进回复。
- 先内部验证，再公网验证，再注册验证，最后才配 SMTP/SMS/HTTPS。

## 1. 先向用户/项目确认这些信息

| 项目 | 要确认什么 |
|---|---|
| 技术栈 | Node/Express/Nest/Next？Python/FastAPI/Django？PHP？ |
| 安装命令 | `npm ci`、`npm install`、`pnpm install`？ |
| 构建命令 | 是否有 `npm run build`，前端产物在 `dist/`、`.next/` 还是由后端直接托管 |
| 启动命令 | `npm start`、`node server.js`、`pm2` 还是框架自带 |
| 监听端口 | 本案例是 3000；以项目为准 |
| 健康检查 | 是否有 `/api/health`；没有就先让开发 Agent 加一个 |
| API 前缀 | 前端请求 `/api`、`/api/v1` 还是其他；Nginx 必须保持这个前缀 |
| 数据库 | MySQL/PostgreSQL/SQLite？数据库名、用户名、密码、迁移命令 |
| 文件存储 | 是否有用户上传；上传目录是否要持久化/挂载 |
| 环境变量 | `.env.example` 有哪些，哪些是生产必填 |
| 域名 | 是否已备案、是否配置 DNS、是否已有 SSL |
| 第三方服务 | SMTP、短信、OAuth 回调地址等 |

让 Claude Code 先准备项目，再部署：

- 提供 `/api/health`（返回 JSON）
- 提供 `.env.example`，不提交真实 `.env`
- 提供 build/start 脚本和 Node 版本要求
- 数据库迁移脚本（或明确启动时自动迁移）
- 监听地址用 `HOST`/`PORT`
- 反代后正确处理 `trust proxy`、Cookie、OAuth 回调地址
- 不在源码里硬编码密码、密钥、域名

## 1.1 视频参考教程的流程（对照用，时间点近似）

视频标题是“一个视频学会，一行代码不写，用AI实现，从前端网站到后台服务器全流程开发部署”，是阿里云 ECS + 宝塔 + Node 项目的演示。它的主要顺序：

1. **约 0:00–7:00：服务器和宝塔**
   - 阿里云控制台购买/打开 ECS，进入“云服务器 ECS → 实例”。
   - 在实例的“定时与自动化任务 → 安装/卸载扩展程序”中安装 `ACS-Extension-BaotaPanelFree-OneClick`（宝塔面板一键安装扩展）。
   - 打开执行结果 → 输出，复制 `publicUrl`、`username`、`password`。
   - 浏览器打开 `publicUrl`（形如 `https://公网IP:8888/随机安全入口`），登录宝塔；首次登录可能要求绑定宝塔官网账号，视频里绑定了手机号，部署本身可以不依赖这个绑定。
2. **约 12:00–16:00：上传前端、建站、绑定域名**
   - 宝塔“文件”进入 `/www/wwwroot/站点目录`，用“上传/下载 → 上传文件/文件夹”把前端文件拖进去。
   - 宝塔“网站”里站点根目录例如 `/www/wwwroot/www.example.com`，使用 HTML 项目/纯静态站点。
   - 站点“设置 → 域名管理”添加 `www.example.com`。
   - 阿里云“云解析 DNS → 域名 → 添加记录”，添加 A 记录指向 ECS 公网 IP。
   - 等待解析生效后，用域名访问站点。
3. **约 25:00：数据库**
   - 宝塔“数据库 → 添加数据库”，视频示例用 MongoDB（库名/用户名 `mydb`）；本项目实际用 MySQL（实际库名以宝塔为准）。
4. **约 29:00–32:00：上传后端、配置 Node 项目**
   - 后端单独放在 `/www/wwwroot/nodejs`（视频示例），与前端目录分开。
   - 在宝塔“文件”中创建/上传 `.env`，写入数据库连接、JWT 密钥等。
   - “网站 → Node项目 → 添加Node项目”：默认项目，填项目目录、项目名称、启动选项、Node 版本、包管理器；展开“点击查看，更多配置”填端口、运行用户等。
5. **约 32:30–34:00：端口和安全组**
   - 宝塔“安全 → 系统防火墙”添加端口（视频里能看到 3000、80、443、8888 等）。
   - 阿里云 ECS 安全组“配置规则/快速添加”放行端口；视频的快速添加界面里有“全部 (1/65535)”选项，**不要勾选全部端口**，只加需要的。
   - 视频为了演示，前端可能直接请求 `http://服务器:3000`；正式部署建议改为同源 `/api` 反代，不要公网开放 3000。
6. **之后**：回到本地修改前端/后端代码、重新上传、刷新页面、排查 API 404/500；最后总结参数。

需要特别区分：

- 视频示例 Node 版本是较旧的 v16，数据库是 MongoDB；本 skill 的参考实战是 Node 20/22 + MySQL。
- 视频示例前端和后端是两个目录（站点目录 + `nodejs` 目录）；本 skill 也支持单项目/单端口或前后端分离，部署前必须先看清楚项目结构。
- 域名绑定分两件事：**域名解析（DNS A 记录）** 和 **宝塔站点域名管理**，两步都要做。

## 2. 服务器与宝塔准备

### 2.1 阿里云 ECS、端口和域名准备

1. 阿里云控制台 → 云服务器 ECS → 实例，确认实例运行中，记下**公网 IP**。
2. ECS → 网络与安全 → 安全组 → 配置规则 → 入方向：
   - 放行 22（SSH，最好限制来源为自己的 IP）、80、443。
   - 放行宝塔面板端口（视频是 8888；以你的面板实际端口为准）。
   - **不要放行应用端口 3000**；视频为了让前端直连后端演示过开放 3000，正式部署改用 Nginx 反代 `/api`，保持 3000 只给本机。
   - 快速添加界面里不要勾“全部端口/1-65535”，只逐条加需要的端口。
3. 域名准备：国内 ECS 绑定域名通常需要 ICP 备案；备案前先用 `http://公网IP` 测试。域名本身还要完成实名认证。

### 2.2 安装宝塔面板（视频里的阿里云一键安装方式）

视频用的是阿里云 ECS 的宝塔扩展，不用手敲安装脚本：

1. 阿里云控制台 → 云服务器 ECS → 实例 → 点开你的实例。
2. 实例页 → **定时与自动化任务** → **安装/卸载扩展程序**。
3. 安装扩展程序 → 搜索 **宝塔面板** / **宝塔 Linux 面板**，选择 `ACS-Extension-BaotaPanelFree-OneClick` 这一类一键安装扩展。
4. 选择目标实例 → 执行。等待任务成功。
5. 查看执行结果 → **输出** 标签，里面会有：

```text
publicUrl   https://公网IP:8888/8位随机安全入口
privateUrl  https://内网IP:8888/8位随机安全入口
username    宝塔面板用户名
password    宝塔面板密码
```

6. 记住/复制 `publicUrl`、`username`、`password`。`publicUrl` 的端口和随机路径都可能是定制的，**不要只输入 IP 或 IP:8888**。

如果服务器已经通过宝塔官网安装脚本装过面板，就跳过安装，直接看下一节获取登录信息。安装脚本以宝塔官网当前文档为准，不要用网上过期的命令。

### 2.3 打开并登录宝塔面板

1. 在浏览器打开 `publicUrl`（例如 `https://公网IP:8888/xxxxxxxx`）。
2. 面板通常使用自签名 HTTPS 证书，浏览器提示“不安全/证书无效”时，点“高级 → 继续访问”（只在确认域名/IP是你的服务器时这样做）。
3. 输入输出里的 `username`、`password` 登录。
4. 首次登录可能弹出绑定宝塔官网账号/手机号（视频里绑定了）；能跳过就先跳过，不能跳过再按页面提示绑定。绑定宝塔账号不是运行 Node 应用的技术前提。
5. 如果提示“请使用正确的入口登录面板”，说明安全入口不完整：必须用完整 `publicUrl`，不能去掉末尾随机路径。
6. 打不开面板时按顺序检查：
   - ECS 是否运行；
   - 阿里云安全组是否放行面板端口（视频 8888）；
   - 宝塔“安全 → 系统防火墙”是否放行同一端口；
   - 是否用 `https://`；
   - 面板服务是否在运行。

### 2.4 忘记面板地址/用户名/密码

SSH 登录服务器（提示符是 `root@...`），执行：

```bash
bt 14
```

会显示面板地址（含安全入口）、用户名、密码等信息。也可以执行：

```bash
bt
```

进入交互菜单，按编号查看面板信息、修改密码、重启面板。`/etc/init.d/bt default` 也能显示默认入口。不要通过关闭安全入口/关闭面板 SSL 来“解决”登录问题，除非你明确知道风险并限制来源 IP。

### 2.5 安装运行环境

登录宝塔后，在“软件商店”安装：

- Nginx
- MySQL（本案例 5.7.44 可正常工作，8.x 也可以）
- Node.js 版本管理器（用于安装项目要求的 Node）
- PHP/phpMyAdmin 仅当需要在网页里管理 MySQL 时安装；**Node 项目本身不需要 PHP**。phpMyAdmin 提示依赖 PHP 时，安装宝塔提示支持的 PHP 8.1；不要下载 Windows 版 PHP 上传。宝塔数据库行的“导入”可以直接导入 SQL，不装 phpMyAdmin 也行。

Node 版本按项目的 `engines`/`package.json`/README 选：

- 视频示例用的是 Node 16.9.0，不要照抄。
- 本案例 Node 20.12+ / 22 / 24 可用，优先 22 LTS。

宝塔常用入口：

```text
软件商店      安装 Nginx / MySQL / Node.js / PHP / phpMyAdmin
数据库        创建数据库、用户、导入 SQL、备份
文件          上传项目、编辑 .env、查看目录
网站          创建站点、设置、反向代理、SSL、配置文件
Node项目      启动后端、安装依赖、查看日志、设置端口和环境变量（不同版本可能在“网站 → Node项目”）
安全          系统防火墙端口
终端          在服务器上执行命令（提示符应为 root@...）
```

### 2.6 宝塔防火墙

宝塔 → 安全 → 系统防火墙 → 添加端口规则：

- 80（HTTP）
- 443（HTTPS）
- 面板端口（视频 8888）
- 22（SSH，如需要）
- 视频里还放了 3000 供直接测试；**正式交付不要长期开放 3000**。

阿里云安全组和宝塔防火墙必须同时放行，缺一层都不通。改完端口后，用浏览器或 `curl` 验证。

## 3. 创建 MySQL 数据库

视频示例的后端使用 MongoDB（数据库名/用户名 `mydb`），而本 skill 参考的实战项目使用 MySQL（实际库名 `mysq`）。部署新项目时先确认项目驱动：

- MySQL：宝塔 → 数据库 → 添加数据库；`.env` 使用 `DB_HOST/DB_PORT/DB_NAME/DB_USER/DB_PASSWORD`。
- MongoDB：宝塔软件商店安装 MongoDB，宝塔数据库里添加 MongoDB 数据库和用户；`.env` 通常使用 `MONGODB_URI`/`DB_URI`，不要把 MySQL 的变量名硬套过去。
- PostgreSQL：安装 PostgreSQL，使用项目对应的连接串。

宝塔 → 数据库 → 添加数据库：

- 数据库名：**以宝塔实际创建的名称为准**，不要凭视频或模板猜
- 用户名：以实际为准
- 密码：用强密码
- 访问权限：本地服务器（localhost）
- 字符集：utf8mb4

记下真实值。本案例曾经把真实库名 `mysq` 错写成 `my_db`，导致：

```text
ER_BAD_DB_ERROR: 数据库名不存在 / Unknown database
```

这不是密码错误。

数据库准备方式二选一：

- 项目启动时自动建表/迁移；确保数据库用户有 CREATE/ALTER 权限
- 宝塔数据库行 → 导入，导入项目的 `schema.sql` / migration SQL

宝塔数据库行还有“备份”和“导入”，**不装 phpMyAdmin 也能导入 SQL**。

注意事项：

- 应用不要用 MySQL root，只授权业务数据库。
- 如果本地连接报 `ER_ACCESS_DENIED_ERROR`，确认用户名/密码/host；宝塔用户通常是 `localhost`，Node 常见配置是 `DB_HOST=localhost`。仍失败时试着用 socket（如 `DB_SOCKET=/tmp/mysql.sock`，实际路径以服务器为准），或者检查用户 host 权限。
- 生产库必须备份。宝塔数据库 → 备份；定期恢复演练。

## 4. 创建站点与上传项目

### 4.1 在宝塔创建网站

宝塔 → 网站 → 添加站点（或视频里的 HTML 项目/纯静态项目）：

- 域名：先填服务器公网 IP 或你的域名（例如 `www.example.com`）；备案前用 IP 也能访问。
- 根目录：例如 `/www/wwwroot/www.example.com`（视频里也是按域名生成 `/www/wwwroot/域名` 的目录）。
- PHP 版本：纯静态/不需要 PHP 时选“纯静态”；Node 项目不要选 PHP 托管 API。
- 数据库：可以先不在这里同时创建；到“数据库”单独创建（见第 3 节）。

站点创建后，宝塔会在 `/www/wwwroot/...` 生成目录。视频里的站点是前端 HTML 项目，后端 Node 放在另一个目录；新项目按下节选目录结构。

### 4.2 选择目录结构

**A. 视频式前后端分离（两个目录）**

```text
/www/wwwroot/www.example.com   # 前端构建产物 index.html/assets
/www/wwwroot/nodejs            # Node 后端 server.js/.env/package.json
```

- 宝塔站点根目录指向前端目录。
- 宝塔 Node 项目根目录指向 `/www/wwwroot/nodejs`，端口 3000。
- Nginx 必须配置 `/api` 反向代理到 Node；否则前端无法访问同源 API。
- 如果视频式前端把 API 地址写死为 `http://服务器IP:3000`，要改成同源 `/api` 并重新构建；否则换域名/HTTPS 后会被浏览器拦截或暴露后端端口。

**B. 单项目（本案例实战）**

```text
/www/wwwroot/www.example.com   # index.html/assets/server.js/server/.env 都在这里
```

- 一个 Node 项目同时提供页面和 API；站点根目录就是项目根目录。
- 配 `/api` 反向代理，或让 Node 提供页面并配置 `/` 反代。
- 这种方式需要把后端源码也放在站点根目录，因此第 7.3 节的源码拦截规则必须做。

### 4.3 上传方式

视频方式：宝塔文件 → `/www/wwwroot/站点目录` → “上传/下载” → “上传文件/文件夹” → 把前端文件/文件夹拖入 → 开始上传。

本案例方式：把项目打成 zip，上传到目标目录后右键解压。zip 中不要包含 `node_modules`、`.env`、本地数据库、日志、测试缓存；解压后删除压缩包。

可以上传到网站根目录，例如：

```text
/www/wwwroot/your-domain
```

只上传运行必需文件。不要上传：

```text
node_modules/
.env
本地数据库文件
.git/
测试缓存
```

解压后确认入口文件直接位于站点根目录，不要多套一层文件夹。解压后删除 zip。若使用前后端分离结构，后端入口文件应直接位于后端项目目录（如 `/www/wwwroot/nodejs/server.js`）。

用宝塔文件管理器：

- 查看隐藏文件，确认 `.env` 已创建
- 目录权限给运行用户（通常 `www`）
- 不要把数据库文件/备份文件放在网站根目录

Windows 打包上传 Linux 时，用 Python/Node/.NET 创建 zip 时确认条目分隔符是 `/`，不要是 `\`；否则 Linux 解压可能异常。

## 5. 配置环境变量

在项目根目录创建 `.env`（可以从 `.env.example` 复制）：

```bash
NODE_ENV=production
HOST=127.0.0.1
PORT=3000
TRUST_PROXY=true
COOKIE_SECURE=false        # HTTP 测试阶段；HTTPS 后改 true

DB_HOST=localhost
DB_PORT=3306
DB_NAME=使用实际数据库名
DB_USER=使用实际用户名
DB_PASSWORD=使用实际密码

VERIFICATION_SECRET=固定随机长字符串
SMTP_HOST=...
SMTP_PORT=465
SMTP_SECURE=true
SMTP_USER=...
SMTP_PASS=...
SMTP_FROM="站点名 <no-reply@example.com>"
```

要点：

- 宝塔 Node 项目的环境变量可能覆盖 `.env`；两边都要检查。
- `NODE_ENV=production` 时关闭开发验证码：`ALLOW_DEV_CODES=false`、`DEV_SHOW_CODE=false`。
- `COOKIE_SECURE=false` 仅用于 HTTP + IP 测试；HTTPS 正常后再改 `true`，否则浏览器不保存登录 Cookie，表现为“登录后刷新又退出”。
- 反代后 `TRUST_PROXY=true`。
- `.env` 不要提交 Git、不要发群、不要截图。

## 6. 安装依赖、构建与启动

可以用宝塔终端（先确认提示符是 `root@...`），也可以用宝塔 Node 项目界面。若项目没有全局 pm2、SSH 里 `node`/`npm` 找不到，优先用宝塔 Node 项目，它有自己的 Node 路径。

### 6.1 安装 Node 版本

视频路径：网站 → Node项目 → **Node版本管理器** → 选择版本 → 安装。视频装的是 v16.9.0，只适合它的示例；本项目按 `engines` 选，本案例选 Node 20.12+/22 LTS。

### 6.2 添加 Node 项目（视频界面字段）

宝塔：网站 → Node项目 → **添加Node项目**。视频里的对话框：

- 默认项目 / PM2项目 / 传统项目：选 **默认项目**
- 项目目录：`/www/wwwroot/nodejs`（视频中的后端目录；本案例是站点根目录）
- 项目名称：`nodejs`（或项目名）
- 启动选项：视频里是 `start:node server.js`，即读取 `package.json` 的 `start` 脚本；也可以自定义启动命令
- Node版本：选已安装的项目版本，**不要照抄视频的 v16**
- 包管理器：`npm`
- 不安装 `node_modules`：**不要勾选**（让宝塔执行依赖安装）*
- 点击“点击查看，更多配置”展开：
  - 自定义启动命令（如有需要）
  - **项目端口**：`3000`（或项目实际端口；不在默认界面里，点开更多配置才能看到）
  - **运行用户**：默认 `www`，推荐保持
- 点“确定”启动

> * 实际字段名以宝塔版本为准，中文界面里通常会写“不安装 node_modules”或类似选项。

添加成功后列表会出现项目，状态“运行中”，有 PID、根目录、端口。点项目的“设置/日志”可查看：

- 启动命令、端口、运行用户
- 环境变量（会覆盖根目录 `.env`，两边都要检查）
- 依赖安装 / 重启 / 日志

如果服务器没有全局 PM2，这不需要你手动安装；宝塔 Node 项目已能管理进程。视频顶部还有“PM2监控”，只是面板功能，不代表要 SSH 手动执行 pm2。

### 6.3 安装依赖与构建

- 项目目录：网站根目录
- 启动文件：`server.js`（或项目实际入口）
- 端口：`3000`（或项目实际端口）
- 运行用户：`www`
- 安装依赖/构建：按项目要求执行

终端示例（在服务器上）：

```bash
cd /www/wwwroot/your-domain
npm ci
npm run build    # 如果项目需要
```

如果前后端分离，在各自目录分别安装/构建；后端的 `.env` 放在后端目录，宝塔 Node 项目的项目目录指向后端目录。

如果使用 SSH + PM2（仅在服务器确实安装了 PM2、且没有同时使用宝塔 Node 项目时）：

```bash
npm install -g pm2
pm2 start server.js --name my-app
pm2 save
pm2 logs my-app --lines 50
```

先内部验证：

```bash
ss -lntp | grep ':3000'
curl -i http://127.0.0.1:3000/api/health
```

`/api/health` 不存在时，先让开发 Agent 加；不要用“网站首页 200”代替 API 健康检查。

如果视频或前端代码把 API 写成了 `http://服务器IP:3000`，需要用 Nginx 把它改成同源 `/api` 并重新构建前端；否则换域名/HTTPS 后会出现混合内容、CORS 或端口暴露问题。

## 7. 配置 Nginx

### 7.1 前端静态 + 后端 API

若前端是 Vite/React/Vue 等构建产物，并且后端 API 前缀是 `/api`：

1. 宝塔网站根目录指向前端静态目录（或把构建产物放到站点根目录）。
2. 网站 → 设置 → 反向代理 → 添加反向代理：
   - 名称：`api`
   - 目标 URL：`http://127.0.0.1:3000`
   - 代理目录：`/api`
   - 缓存：关闭
3. 目标 URL **不要加结尾斜杠**。

反代后检查生成的代理配置：如果出现：

```nginx
proxy_pass http://127.0.0.1:3000/;
```

末尾的 `/` 可能把 `/api/health` 改写成 `/health`，导致 404。改成：

```nginx
proxy_pass http://127.0.0.1:3000;
```

如果还需要 `location ^~ /api/ { ... }` 手工配置，必须保证它直接在 `server { ... }` 里，不能写进另一个 `location`：

```nginx
server {
    listen 80;
    server_name your-domain;

    location ~ .*\.(js|css)?$ { ... }

    location ^~ /api/ {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache off;
    }
}
```

### 7.2 后端同时托管前端

若 Node 应用自己提供页面（例如 Express 托管 `index.html`，或 Next.js 自定义服务）：

- 可以只配一个 `location /` 代理到后端；但宝塔站点原有的静态 `location` 可能仍然生效，需要确认。
- 保护后端源码的规则仍然建议保留。
- 如果只代理 `/api`，则前端仍由 Nginx 静态托管，Node 只提供 API。

### 7.3 源码与敏感文件保护

部署完成后必须检查，以下路径不能公网下载：

```text
/server.js
/server/db.js
/package.json
/.env
/node_modules/...
```

在站点 `server { ... }` 的最外层（不是某个 location 内部，也不是 server 结束后）加入：

```nginx
location = /server.js { return 404; }
location ^~ /server/ { return 404; }
location ^~ /node_modules/ { return 404; }
location = /.env { return 404; }
location = /package.json { return 404; }
```

保存后验证：

```bash
curl -I http://YOUR_IP/server.js
curl -I http://YOUR_IP/.env
```

都应为 404。

### 7.4 常见 Nginx 错误

| 报错/现象 | 原因 | 解决 |
|---|---|---|
| `"location" directive is not allowed here` | `location` 写进了另一个 location，或写到了 server 结束的 `}` 后面 | 移到 `server { ... }` 内部、与其他 location 同级；新手优先用宝塔反代界面 |
| `/api/health` 404，但 `/api/api/health` 200 | `proxy_pass` 末尾有 `/`，前缀被剥掉 | 去掉结尾 `/`；或检查 rewrite |
| 公网 `/api/health` 404，内部 `127.0.0.1:3000` 200 | Nginx 没有代理、代理加错站点、未重载 | 确认当前站点、检查反向代理、重载 Nginx |
| 公网 502 | Nginx 已转发，Node 没启动/端口错 | 查宝塔 Node 项目日志、`ss -lntp`、端口 |
| `/server.js` 200 | 静态 Nginx 把后端源码当静态文件 | 加 location 拦截；或把后端移出静态目录 |
| 保存时 `location directive...` 后整站未生效 | 配置校验失败，Nginx 没有重载 | 不保存/历史文件恢复；修正后再保存 |

不要在服务器终端直接输入网址，那会报：

```text
-bash: http://...: No such file or directory
```

要用 `curl -i` 或浏览器。

## 8. 邮箱验证码（SMTP）

邮箱验证码通常通过 SMTP，不必改用 PocketBase；PocketBase 是独立后端（自带 SQLite），不是 MySQL 的邮件插件。

SMTP 环境变量：

```bash
SMTP_HOST=smtp.qq.com
SMTP_PORT=465
SMTP_SECURE=true
SMTP_USER=your@qq.com
SMTP_PASS=QQ邮箱SMTP授权码
SMTP_FROM="站点名 <your@qq.com>"
```

QQ 邮箱仅适合测试；公开运营建议阿里云邮件推送 DirectMail、腾讯云 SES、SendGrid、Resend 等，需要验证域名并配置 SPF/DKIM。阿里云 ECS 通常封禁 25 端口，用 465/587。

验证：

```bash
curl -i http://YOUR_IP/api/health
```

返回：

```json
"delivery": { "email": "smtp" }
```

表示配置已加载，**不等于邮件一定能发送**。要用新邮箱完整注册，检查收件箱/垃圾箱和 Node 日志：

- `email: smtp` + 发送成功：完成
- `535 Login Fail`：QQ SMTP 授权码错/服务未开
- `ECONNREFUSED` / timeout：服务器到 SMTP 端口网络不通
- 生产环境 `email: missing`：`NODE_ENV=production` 但没 SMTP，发送会失败

生产设置：

```bash
NODE_ENV=production
ALLOW_DEV_CODES=false
DEV_SHOW_CODE=false
```

如果暂时不配 SMTP，开发测试可设 `ALLOW_DEV_CODES=true`、`DEV_SHOW_CODE=true`，验证码会显示在页面；**不要带进正式生产**。

## 9. 手机验证码（阿里云短信）

当前参考实现使用阿里云 `SendSms`，环境变量：

```bash
ALIYUN_SMS_ACCESS_KEY_ID=...
ALIYUN_SMS_ACCESS_KEY_SECRET=...
ALIYUN_SMS_SIGN_NAME=已审核通过的签名
ALIYUN_SMS_TEMPLATE_CODE=SMS_...
ALIYUN_SMS_TEMPLATE_PARAM=code
ALIYUN_SMS_REGION_ID=cn-hangzhou
```

步骤：

1. 阿里云短信服务控制台 → 国内消息。
2. 完成**资质**申请。
3. 申请**短信签名**（需审核，并通过运营商实名报备）。
4. 申请**验证码模板**，变量名与 `ALIYUN_SMS_TEMPLATE_PARAM` 一致（默认 `code`）。
5. 创建 RAM 用户和 AccessKey；给最小必要权限（如 `dysms:SendSms` 或 `AliyunDysmsFullAccess`），不要用主账号 AK。
6. 写入 `.env`，重启 Node，检查：

```json
"delivery": { "phone": "aliyun-sms" }
```

重要政策（以阿里云当前文档为准）：

- 个人认证账号的“自用资质”目前无法通过短信签名实名报备；需要升级企业认证，或使用阿里云的短信认证产品（通常需要改代码适配新 API）。
- 审核和运营商报备周期可能长达 7-10 个工作日，未报备前可能发送失败（如 `PORT_NOT_REGISTERED`）。
- 不要为了测试而使用未审核的签名/模板。
- 手机号 `+86` 和 11 位格式由后端处理；国际短信当前代码未适配。

## 10. 域名绑定、备案、HTTPS 与 Cookie

域名绑定是三步：**域名解析 A 记录 → 宝塔站点域名管理 → 访问验证**；如果上 HTTPS，再做证书和 Cookie。

### 10.1 前提

- 域名已注册并完成实名认证。
- 国内（中国大陆）ECS 上的域名通常必须先完成 ICP 备案，否则域名访问可能被阻断；备案期间继续用 IP。境外服务器规则不同。
- 知道 ECS 公网 IP。
- 如果域名托管在阿里云，使用“云解析 DNS”；托管在其他服务商，就到对应服务商添加 A 记录。域名必须使用该服务商的 DNS 服务器，记录才会生效。

### 10.2 添加 DNS A 记录（视频 13:30–16:00 一段）

阿里云控制台 → 产品与服务 → **云解析 DNS** → 公网 DNS 解析 → 域名 → 解析设置 → **添加记录**：

- 记录类型：`A`（将域名指向一个 IPv4 地址）
- 主机记录：
  - 绑定 `www.example.com`：填 `www`
  - 绑定根域名 `example.com`：填 `@`
  - 两个都要：分别添加 `www` 和 `@`
- 解析请求来源：默认
- 记录值：ECS 公网 IP
- TTL：10 分钟/600 秒（按页面推荐）
- 点确定

注意：

- 视频截图里已有 `www` 的 CNAME 记录指向 OSS；同一个主机记录不能同时存在 CNAME 和 A 记录，要删除/修改冲突的旧记录。换到 ECS 时要把 `www` 指向 ECS，不要保留旧 CNAME。
- 视频的 DNS 示例里添加的是 `@`（根域名）；如果你的正式地址是 `www`，则主机记录填 `www`，不要只加 `@`。
- 等待生效后验证：

```bash
nslookup www.example.com
ping www.example.com
```

结果应解析到你的 ECS 公网 IP。DNS 生效可能需要几分钟到几十分钟。

### 10.3 宝塔站点域名管理

宝塔 → 网站 → 找到站点 → 设置 → **域名管理** → 添加：

```text
www.example.com
```

端口保持 80（HTTPS 由站点 SSL 配置处理）。如果站点最初只绑定了公网 IP，现在把域名也加进去。视频里站点上同时有 IP 和 `www.example.com`。

- 前端静态站点：域名指向站点根目录（前端构建产物）。
- Node 全栈项目：域名指向项目站点，并配置 `/api` 或 `/` 的反向代理。
- 如果用了 CDN/OSS 做前端，ECS 只提供 API，则要分清 DNS 最终指向哪里，不要把 API 域名和静态站点域名混在一起。

保存后确认访问：

```text
http://www.example.com/
http://www.example.com/api/health
```

如果域名打不开但 IP 正常，按以下顺序查：ICP 备案、DNS 是否指向正确 IP、宝塔站点是否添加该域名、Nginx 是否重载、服务器 80/443 是否放行。

### 10.4 配置 HTTPS

备案和 DNS 生效后：

1. 宝塔 → 网站 → 站点设置 → **SSL** → Let's Encrypt → 选择域名 → 申请（需要 80/443 可访问）。
2. 部署证书，开启 HTTPS。
3. 测试 `https://www.example.com` 正常。
4. 再开启“强制 HTTPS”。
5. `.env` 设置 `COOKIE_SECURE=true`。
6. 在宝塔 Node 项目中重启 Node。
7. 用 `https://` 域名重新登录测试。

备案未通过前：

```text
http://SERVER_IP
COOKIE_SECURE=false
```

注意：

- HTTPS 正常之前不要设 `COOKIE_SECURE=true`，否则 HTTP 下浏览器不保存登录 Cookie。
- 从 IP 切到域名后，未登录用户的 localStorage 进度不会自动迁移；登录账号后的服务端数据仍在 MySQL。
- 生产建议把 HTTP 强制跳转到 HTTPS。

## 11. 排查顺序（重要）

1. **确认在服务器上**

```bash
pwd
ss -lntp | grep ':3000'
curl -i http://127.0.0.1:3000/api/health
```

2. **确认数据库**

```bash
grep '^DB_NAME=' .env
grep '^DB_USER=' .env
grep '^DB_HOST=' .env
```

不要在输出中显示 `DB_PASSWORD`。

3. **确认 Node 日志**：宝塔 Node 项目 → 日志；看 `ER_BAD_DB_ERROR`、`ER_ACCESS_DENIED_ERROR`、缺失模块等。

4. **确认 Nginx**：内部 200 → 公网 404 就是代理问题；公网 502 是 Node 问题。

5. **确认前端**：公网 `/api/health` 200 后，浏览器 `Ctrl+F5`；页面仍显示本地模式时看 Network 里 `/api/...` 是否 200。

6. **确认安全**：`/server.js`、`/.env`、`/server/db.js` 应该 404。

## 12. 常见错误速查

| 现象 | 结论 |
|---|---|
| 宝塔面板打不开 | 检查 ECS 公网 IP、安全组和宝塔防火墙是否放行面板端口（视频 8888）、是否用完整 `https://IP:端口/安全入口`；SSH 执行 `bt 14` 查真实地址 |
| 提示“请使用正确的入口登录面板” | 只输入了 IP 或去掉了随机安全入口；使用完整 `publicUrl` |
| 忘记面板用户名/密码 | SSH 执行 `bt 14`，或 `bt` 菜单查看/修改 |
| 域名打不开但 IP 正常 | 查 ICP 备案、DNS A 记录、宝塔站点“域名管理”、Nginx 重载、80/443 安全组 |
| `www` 域名打不开，根域名正常 | DNS 主机记录应为 `www`（不是只加 `@`）；检查是否保留旧的 `www` CNAME |
| 添加 A 记录提示冲突 | 同一主机记录不能同时有 CNAME 和 A；删除旧 CNAME/OSS 记录 |
| 域名解析到了旧 IP/OSS | DNS 缓存或记录未改；`nslookup` 检查，等待 TTL，删除冲突记录 |
| 宝塔“添加Node项目”看不到端口 | 点“点击查看，更多配置”展开；填项目端口和运行用户 |
| 宝塔 Node 项目已启动但 3000 拒绝连接 | 端口/启动命令不对，或绑定了 127.0.0.1 只允许本机；用内部 `curl` 验证，不要开放 3000 |
| 视频式前端 API 写死 `http://IP:3000` | 改成同源 `/api` 并重新构建前端，再配 Nginx 反代；避免 CORS/混合内容和端口暴露 |
| Let's Encrypt 申请失败 | 域名未解析到本机、ICP 未完成、80 端口不通；先修 DNS/备案/安全组 |
| 页面显示“本地静态版本/后端未连接” | 前端请求 `/api` 未到达 Node；先查 Nginx 代理，不是前端问题 |
| 页面请求 `/api/health` 返回 Nginx 404 | 反向代理未配置或目标路径/站点不对 |
| 内部 200、公网 404 | Nginx 代理问题 |
| 内部 200、公网 502 | Node 进程挂了或端口不一致 |
| `/api/health` 404，`/api/api/health` 200 | `proxy_pass` 结尾 `/` 吃掉前缀 |
| `ER_BAD_DB_ERROR` | `DB_NAME` 与实际数据库名不一致（本案例实际是 `mysq`，不是 `my_db`） |
| `ER_ACCESS_DENIED_ERROR` | MySQL 用户/密码/host 不匹配，或需要 socket |
| `node`/`npm` command not found | 当前 SSH 没有宝塔 Node PATH；用宝塔 Node 项目；不要盲目 apt 安装 |
| `pm2` command not found | 服务器没有全局 PM2；用宝塔 Node 项目，或 `npm install -g pm2`（先确认 Node/npm 存在） |
| `location directive is not allowed here` | Nginx 配置嵌套或放在 server 外；移动到 server 内 |
| 保存 Nginx 后站点异常 | 配置校验失败；用宝塔历史文件恢复 |
| `/server.js` 200 | 后端源码暴露；在 server 内加 deny location |
| 终端 `http://... No such file` | 把网址当命令了；用 `curl` 或浏览器 |
| phpMyAdmin 提示依赖 PHP | 只是管理界面缺 PHP；Node 项目不受影响；安装 PHP 8.1 或直接用宝塔“导入” |
| 登录后刷新又退出 | HTTP 下误设 `COOKIE_SECURE=true`，或反代 Cookie/trust proxy 配置有问题 |
| SMTP 535 | QQ 授权码错误/过期/未开启 SMTP |
| SMTP 连接超时 | 服务器到 SMTP 端口不通；465/587 检查 |
| `email: smtp` 但收不到 | 配置加载成功不等于发送成功；看 Node 日志、垃圾箱、SPF/DKIM |
| `phone: missing` | 短信未配置；查阿里云短信 env、资质/签名/模板 |
| 短信 `PORT_NOT_REGISTERED` | 签名实名报备未完成，不是代码 bug |
| 原 `.env` 暴露 | 立刻改 MySQL 密码、QQ SMTP 授权码、验证码密钥；更新 `.env` 并重启 |

## 13. 非 Node/MySQL 项目的适配

- 前端框架（Vite/React/Vue）：`npm run build`，把 `dist` 内容放网站目录，API 反向代理到后端端口。
- Next.js：确认 `next start` 的端口；如使用 standalone/自定义 server，确认静态资源路径；Nginx 可代理 `/` 到 Next，或只代理 `/api` 并按项目文档托管 `.next/static`。
- Python/FastAPI/Django：用宝塔 Python 项目管理器、gunicorn/uvicorn 或 supervisor，仍用 Nginx 反代端口；不要把 `node`/`npm` 命令照搬过来。
- PHP/Laravel：站点根目录指向 `public`，PHP 版本按项目要求，数据库迁移用 `php artisan migrate`。
- Go/Java：编译二进制或 jar，用 systemd/supervisor/宝塔进程管理运行，Nginx 反代端口。
- 无论什么栈：端口只监听 `127.0.0.1`、环境变量不要提交、数据库独立账号、健康检查、Nginx 反代、HTTPS、备份。

## 14. 上线验收清单

- [ ] 服务器和宝塔的 Node/PHP 版本满足项目要求
- [ ] 宝塔面板可通过正确地址（含端口/安全入口）登录；主机与密码已安全保存
- [ ] 阿里云安全组和宝塔系统防火墙都已放行 80/443/面板端口，且未放行 3000/未勾选全部端口
- [ ] MySQL 数据库、用户、密码、库名已确认；应用能连接
- [ ] `.env` 已配置且未提交、未公开下载
- [ ] `npm ci`/`npm install` 与构建成功
- [ ] 宝塔 Node 项目运行中，端口正确
- [ ] 前端构建产物/入口在正确站点根目录；前后端分离时 API 地址不是写死的 `http://IP:3000`
- [ ] 服务器内部 `/api/health` 200 JSON
- [ ] 公网 `http://IP/api/health` 200 JSON
- [ ] `/server.js`、`/.env`、`/node_modules/` 返回 404
- [ ] 域名已添加 DNS A 记录（`www`/`@` 按需），且没有同主机 CNAME 冲突
- [ ] 宝塔站点“域名管理”已添加域名
- [ ] 注册、邮箱验证码、登录、刷新登录状态正常
- [ ] 退出再登录正常；学习/业务数据写进 MySQL
- [ ] Node 重启后数据仍存在
- [ ] 邮箱真实验证码已发送成功
- [ ] 手机验证码已配置（或明确标注不可用原因）
- [ ] 域名 ICP 备案与 HTTPS 已配置；`COOKIE_SECURE=true`
- [ ] 强制 HTTPS 已开启；`https://域名` 和 `https://域名/api/health` 可访问
- [ ] MySQL 已设置定期备份
- [ ] 暴露过的密码/AccessKey/授权码已轮换
- [ ] 阿里云安全组未开放应用端口 3000

## 15. 交付给用户的说明模板

```text
部署完成。当前状态：
- 宝塔面板：https://公网IP:面板端口/安全入口（账号密码另行安全交付）
- 后端端口：3000（仅 127.0.0.1）
- 数据库：MySQL（库名以实际为准）
- 公网 API：http://IP/api/health → 200 JSON
- 安全：/server.js、/.env → 404
- 域名：DNS A 记录已指向 ECS，宝塔站点域名管理已添加；未备案前用 IP + HTTP，备案后启用 HTTPS 并把 COOKIE_SECURE=true

后续步骤：
1. 修改曾暴露的 MySQL 密码和 SMTP 授权码
2. 在宝塔配置 MySQL 定期备份
3. 完成域名备案后配置 SSL、强制 HTTPS，验证登录 Cookie
4. 手机验证码需要阿里云短信资质/签名/模板；个人账号可能不满足签名实名要求
```
