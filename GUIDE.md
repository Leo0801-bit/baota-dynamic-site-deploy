# 宝塔面板部署动态网站全流程（视频参考 + 本项目实战）

本文件对应两套材料：

- 视频教程：阿里云 ECS + 宝塔 + Node 项目 + 数据库 + 域名绑定
- 本项目的实际部署：阿里云 ECS + 宝塔 + Node.js + MySQL + Nginx `/api` 反向代理 + SMTP 邮箱验证码

视频示例用的是 Node 16 + MongoDB（数据库名/用户名 `mydb`），前端和后端分目录；本项目实际用 Node 20/22 + MySQL（实际数据库名 `mysq`），单项目根目录。**部署顺序相同，但 Node 版本、数据库类型、目录结构、API 地址和端口以当前项目为准，不要照抄视频。**

---

## 一、视频参考流程（时间点近似）

| 时间 | 视频在做什么 | 要点 |
|---|---|---|
| 0:00–1:00 | 标题和路线图 | 阿里云 ECS、宝塔面板、前端/后端/数据库、域名绑定 |
| 1:00–2:00 | 打开宝塔官网 | 了解宝塔 Linux 面板 |
| 2:00–4:30 | 阿里云 ECS 实例 | 购买/选择实例，进入 ECS 控制台 |
| 4:30–5:15 | 安装宝塔并查看输出 | 通过 ECS“安装/卸载扩展程序”安装 `ACS-Extension-BaotaPanelFree-OneClick`，输出里有 `publicUrl`、`username`、`password` |
| 5:15–7:00 | 登录宝塔、绑定宝塔账号 | 浏览器打开带端口和安全入口的地址；首次登录可能要求绑定手机号 |
| 12:00–13:30 | 上传前端、创建/打开站点 | 宝塔“文件”上传到站点目录；站点“域名管理”添加域名 |
| 13:30–16:00 | 域名解析和访问 | 阿里云“云解析 DNS”添加 A 记录；等待解析后用域名访问 |
| 25:00 | 创建数据库 | 宝塔“数据库 → 添加数据库”；视频示例为 MongoDB `mydb` |
| 29:00–30:30 | 上传后端、创建 `.env` | 后端另放 `/www/wwwroot/nodejs`；文件管理器上传；创建 `.env` |
| 30:30–32:00 | Node 版本管理、添加 Node 项目 | 网站 → Node项目 → 添加Node项目；选择版本、项目目录、启动选项、npm；展开“更多配置”填端口/用户 |
| 32:30 | 宝塔系统防火墙 | 放行 80、443、8888、3000 等 |
| 33:00–34:00 | 阿里云安全组 | 配置入方向端口；视频的“快速添加”有全部端口选项，**不要选全部** |
| 35:00–75:00 | 调试前后端、数据库、留言功能，最后总结 | 通过浏览器/API 和代码修改反复排错 |

---

## 二、安装宝塔并打开面板

### 2.1 阿里云 ECS 一键安装宝塔（视频方式）

1. 登录阿里云控制台 → **云服务器 ECS** → 实例，选中服务器，记下**公网 IP**。
2. 实例页面 → **定时与自动化任务** → **安装/卸载扩展程序**。
3. 点击“安装扩展程序”，搜索 **宝塔面板**，选择：
   ```text
   ACS-Extension-BaotaPanelFree-OneClick
   ```
   （名称可能因阿里云版本略有不同，认准宝塔面板一键安装扩展。）
4. 选择目标实例 → 执行 → 等待成功。
5. 点“查看详情/查看执行结果” → **输出**，重点记下：

```text
publicUrl    https://公网IP:8888/8位随机安全入口
username     宝塔用户名
password     宝塔密码
```

视频里的 publicUrl 形式是 `https://IP:8888/一串安全入口`。不同服务器端口和安全入口可能不同，**以实际输出为准**。

> 如果服务器已通过宝塔官网脚本安装，跳过安装。安装命令以宝塔官网当前版本为准，不要用过期教程里的命令。

### 2.2 放行面板端口

阿里云控制台：

```text
ECS → 网络与安全 → 安全组 → 配置规则 → 入方向 → 手动添加
```

放行：

- 22（SSH，建议限制来源 IP）
- 80（HTTP）
- 443（HTTPS）
- 8888（宝塔面板；以实际端口为准）

宝塔面板内：

```text
安全 → 系统防火墙 → 添加端口规则
```

也要放行相同端口。阿里云安全组和宝塔防火墙是两层，必须都通。

**安全警告**：阿里云“快速添加”里有一个“全部（1/65535）”选项，视频里显示过。不要勾选全部端口，只加需要的。视频为了演示前后端直连还放行了 3000；正式部署建议不要开放 3000，改用 Nginx 反代。

### 2.3 打开宝塔登录

1. 浏览器打开完整 `publicUrl`，例如：
   ```text
   https://你的公网IP:8888/你的安全入口
   ```
2. 面板使用自签名证书时，浏览器会提示不安全；确认是你的服务器后点“高级 → 继续访问”。
3. 输入输出里的用户名和密码。
4. 首次登录若要求绑定宝塔官网账号（视频里绑定了手机号），能跳过就跳过；不能跳过按提示绑定即可，不影响 Node 部署。
5. 如果提示“请使用正确的入口登录面板”，说明少了安全入口，必须用完整地址。

### 2.4 忘记宝塔地址或密码

SSH 连接服务器（提示符应是 `root@...`），执行：

```bash
bt 14
```

会输出完整面板地址、用户名、密码。也可以：

```bash
bt
```

按菜单查看信息、改密码、重启面板；`/etc/init.d/bt default` 也能显示默认入口。不要为了省事关闭安全入口或面板 SSL。

### 2.5 宝塔里要安装的软件

软件商店安装：

- Nginx
- MySQL（视频/本项目实测 5.7.44；8.x 也可）
- Node.js 版本管理器
- PHP 8.1 / phpMyAdmin：仅在需要图形化数据库管理时安装；**Node 项目不需要 PHP**。phpMyAdmin 依赖 PHP 报错时安装 PHP 8.1 即可；不装也能用宝塔数据库行里的“导入”导入 SQL。

Node 版本按项目要求选择：

- 视频示例是 Node 16.9.0
- 本项目要求 Node 20.12+ / 22 / 24，优先 22 LTS

---

## 三、创建数据库

宝塔 → 数据库 → 添加数据库：

- 数据库名：以宝塔实际显示为准（本项目是 `mysq`，不是 `my_db`）
- 用户名：以实际为准（本项目 `mySQ`）
- 密码：强密码
- 访问权限：本地服务器（localhost）
- 字符集：utf8mb4

视频示例使用 MongoDB（`mydb`/`mydb`）；本项目实际使用 MySQL。**先看项目用的数据库类型，再决定安装哪种数据库和 `.env` 变量名**。

初始化方式二选一：

- 项目启动时自动建表/迁移
- 宝塔数据库行 → 导入 → 上传项目的 `schema.sql` / migration SQL

不装 phpMyAdmin 也能导入。应用不要使用 MySQL root。

---

## 四、创建站点和上传文件

### 4.1 创建站点

宝塔 → 网站 → 添加站点（或视频里的 HTML/纯静态项目）：

- 域名：先填公网 IP 或你的域名，例如 `www.example.com`
- 根目录：例如 `/www/wwwroot/www.example.com`（视频里也是按域名在 `/www/wwwroot/` 下生成目录）
- PHP 版本：纯静态选“纯静态”；Node 项目不要用 PHP 接管 API

### 4.2 目录结构

视频是前后端分离（两个目录）：

```text
/www/wwwroot/www.example.com   # 前端 HTML/CSS/JS
/www/wwwroot/nodejs            # Node 后端 server.js/.env/package.json
```

本项目实际是单项目：

```text
/www/wwwroot/www.example.com   # 前端 + server.js + server/ + .env 都在一起
```

两种都可以：

- 前后端分离：站点根目录 → 前端；Node 项目根目录 → 后端；Nginx 代理 `/api`
- 单项目：Node 项目根目录 = 站点根目录；Nginx 代理 `/api`（或 `/`）

代码里的 API 地址也很关键：如果前端写死了 `http://服务器IP:3000`，请改成同源 `/api` 并重新构建；否则换域名/HTTPS 会有 CORS、混合内容，且 3000 必须暴露。

### 4.3 上传

视频方式：宝塔 → 文件 → `/www/wwwroot/站点目录` → **上传/下载 → 上传文件/文件夹** → 把前端文件拖入 → 开始上传。

本项目方式：打包 zip 上传后解压；解压后删除 zip。

不要上传：

```text
node_modules/
.env
本地数据库
.git/
测试缓存
```

上传后确认 `index.html`、`server.js` 等入口在正确目录，不要多套一层文件夹。

---

## 五、`.env` 与依赖安装

在项目/后端目录创建 `.env`：

```bash
NODE_ENV=production
HOST=127.0.0.1
PORT=3000
TRUST_PROXY=true
COOKIE_SECURE=false        # HTTP 测试阶段；HTTPS 后再改 true

DB_HOST=localhost
DB_PORT=3306
DB_NAME=实际库名
DB_USER=实际用户名
DB_PASSWORD=实际密码
```

视频的 Node 项目是从 `package.json` 的 `start` 脚本启动，本项目对应 `npm start`，`server.js` 会自动读取 `.env`。宝塔 Node 项目的“环境变量”可能覆盖 `.env`，两边都检查。

服务器终端（或宝塔 Node 项目）执行：

```bash
cd /www/wwwroot/你的项目目录
npm ci
npm run build    # 如果需要
```

如果 SSH 里 `node -v`/`npm -v` 找不到，不要急，宝塔使用自己的 Node 路径；优先用宝塔 Node 项目管理器。不要盲目 `apt install nodejs`。

---

## 六、添加 Node 项目（视频界面字段）

宝塔：**网站 → Node项目 → 添加Node项目**（不同版本可能在“网站”下的 Node项目标签）。

- 默认项目 / PM2项目 / 传统项目：选 **默认项目**
- 项目目录：后端目录（视频 `/www/wwwroot/nodejs`；单项目为站点根目录）
- 项目名称：任意
- 启动选项：视频是 `start:node server.js`，即读取 package.json 的 start 脚本；也可自定义
- Node版本：选符合项目要求的版本（本项目 20.12+/22，不要用视频的 v16）
- 包管理器：npm
- 不安装 node_modules：**不要勾选**，让宝塔安装依赖
- 展开 **点击查看，更多配置**：
  - 自定义启动命令
  - **项目端口**：3000（或实际端口）
  - **运行用户**：www（推荐）
- 确定后启动，列表显示“运行中”、PID、根目录、端口

内部验证：

```bash
ss -lntp | grep ':3000'
curl -i http://127.0.0.1:3000/api/health
```

如果服务器没有全局 PM2，`pm2 not found` 是正常的；宝塔 Node 项目已管理进程。不要同时用宝塔 Node 项目和全局 PM2 启动同一个项目。

---

## 七、Nginx 反向代理

### 前端静态 + 后端 API

宝塔：网站 → 设置 → **反向代理** → 添加反向代理：

- 名称：`api`
- 目标 URL：`http://127.0.0.1:3000`
- 代理目录：`/api`
- 缓存：关闭

目标 URL **不要加结尾 `/`**。如果生成配置里出现：

```nginx
proxy_pass http://127.0.0.1:3000/;
```

末尾 `/` 会把 `/api/health` 改成 `/health`，出现：

```text
/api/health 404
/api/api/health 200
```

这时把生成配置改成：

```nginx
proxy_pass http://127.0.0.1:3000;
```

视频为了演示曾让前端直接请求 IP:3000；本项目采用 Nginx `/api` 同源代理，更安全。

### 安全拦截

在站点 `server { ... }` 最外层加入（不要放进其他 location）：

```nginx
location = /server.js { return 404; }
location ^~ /server/ { return 404; }
location ^~ /node_modules/ { return 404; }
location = /.env { return 404; }
```

`location` 报错：

```text
"location" directive is not allowed here
```

说明写进了别的 location 或 server 结束 `}` 后面。新手优先用宝塔反向代理界面；配置改坏时用“历史文件”恢复。

---

## 八、域名绑定（视频 13:30–16:00 一段）

域名绑定要做两件事：**DNS 解析** 和 **宝塔站点域名管理**。

### 8.1 域名前提

- 域名已注册并实名
- 国内 ECS 通常要先完成 ICP 备案；备案前先用 IP
- 域名使用阿里云云解析（或其他 DNS 服务商）的 DNS 服务器

### 8.2 阿里云添加 A 记录

阿里云 → 云解析 DNS → 公网 DNS 解析 → 域名 → 解析设置 → 添加记录：

- 记录类型：A
- 主机记录：
  - `www.example.com` → `www`
  - `example.com` → `@`
  - 两个都要就分别添加
- 解析请求来源：默认
- 记录值：ECS 公网 IP
- TTL：10 分钟/600 秒

注意：

- 同一主机记录不能同时有 CNAME 和 A；视频里 `www` 原来有 CNAME 指向 OSS，需要删除/修改冲突记录。
- 视频示例添加的是 `@`；如果你绑定的是 `www`，主机记录必须填 `www`，不能只加 `@`。
- 等待后用 `nslookup www.example.com` 确认解析到 ECS IP。

### 8.3 宝塔站点域名管理

宝塔 → 网站 → 站点 → 设置 → **域名管理** → 添加 `www.example.com`（端口 80）。如果站点原来只有 IP，也要把域名加进去。

保存后访问：

```text
http://www.example.com/
http://www.example.com/api/health
```

域名打不开但 IP 正常时，查：ICP 备案、DNS 记录、宝塔站点域名、Nginx 重载、80/443 端口。

---

## 九、HTTPS 与 Cookie

备案和 DNS 正常后：

1. 宝塔 → 网站 → 站点设置 → SSL → Let's Encrypt → 申请
2. 部署证书 → 开启 HTTPS
3. 测试 `https://www.example.com`
4. 开启“强制 HTTPS”
5. `.env` 改 `COOKIE_SECURE=true`
6. 重启 Node
7. 用 HTTPS 域名重新登录

HTTPS 正常前不要开 `COOKIE_SECURE=true`，否则 HTTP 下登录 Cookie 不保存。从 IP 换域名后，未登录用户的 localStorage 进度不会自动迁移；服务端账号数据仍在 MySQL。

---

## 十、邮箱验证码

`/api/health` 的 `email` 状态：

- `smtp`：配置已加载
- `dev`：开发模式，验证码显示在页面/日志
- `missing`：生产环境没配置 SMTP，发送会失败

QQ 邮箱测试配置：

```bash
SMTP_HOST=smtp.qq.com
SMTP_PORT=465
SMTP_SECURE=true
SMTP_USER=你的QQ邮箱@qq.com
SMTP_PASS=QQ邮箱SMTP授权码
SMTP_FROM="站点名 <你的QQ邮箱@qq.com>"
```

生产环境关闭开发码：

```bash
NODE_ENV=production
ALLOW_DEV_CODES=false
DEV_SHOW_CODE=false
```

真实运营建议阿里云 DirectMail / 腾讯云 SES 等。

---

## 十一、手机验证码

当前项目按阿里云短信 `SendSms` 配置：

```bash
ALIYUN_SMS_ACCESS_KEY_ID=...
ALIYUN_SMS_ACCESS_KEY_SECRET=...
ALIYUN_SMS_SIGN_NAME=已审核签名
ALIYUN_SMS_TEMPLATE_CODE=SMS_...
ALIYUN_SMS_TEMPLATE_PARAM=code
ALIYUN_SMS_REGION_ID=cn-hangzhou
```

需要资质、签名、验证码模板、RAM AccessKey。阿里云现在对个人账号的签名实名报备限制较严；个人账号可能需要升级企业认证，或使用短信认证产品。`phone: aliyun-sms` 只代表配置已加载，仍要看日志确认发送结果。

---

## 十二、视频与本项目实际操作的差异

| 项目 | 视频 | 本项目实际 |
|---|---|---|
| 前端 | HTML 静态站点 | 单页网站由 Node 提供/由 Nginx 托管 |
| 后端 | Node 16 + MongoDB | Node 20/22 + MySQL |
| 数据库名 | `mydb` | `mysq`（以宝塔实际为准） |
| 目录 | 前端站点目录 + `/www/wwwroot/nodejs` | 单项目根目录（也可前后端分离） |
| API | 前端直连 3000（演示） | Nginx `/api` 同源反代，3000 不公网开放 |
| 端口 | 开放 3000/8888 等 | 80/443 + 面板端口；3000 仅本机 |
| 域名 | 宝塔域名管理 + 阿里云 A 记录 | 同样；备案后再 HTTPS |
| 验证码 | 视频未涉及 | SMTP 邮箱 + 阿里云短信（可选） |
| 安全 | 演示为主 | 源码拦截、.env 保护、Cookie Secure、定期备份 |

---

## 十三、上线验收清单

- [ ] 宝塔面板地址（含端口/安全入口）可登录
- [ ] 安全组/宝塔防火墙放行 80/443/面板端口，未开放 3000、未勾选全部端口
- [ ] 宝塔 Node 项目运行中，端口正确
- [ ] 内部 `curl 127.0.0.1:3000/api/health` 200
- [ ] 前端构建产物/入口在正确目录；API 不写死 `http://IP:3000`
- [ ] 公网 `/api/health` 200
- [ ] `/server.js`、`/.env`、`/node_modules/` 404
- [ ] 数据库名/用户名/密码正确；数据写入 MySQL
- [ ] 域名 DNS A 记录正确，宝塔域名管理已添加
- [ ] 域名可访问；备案后 SSL/HTTPS 正常、`COOKIE_SECURE=true`
- [ ] 邮箱/手机验证码发送成功（或明确说明不可用原因）
- [ ] MySQL 定期备份
- [ ] 暴露过的密码/授权码/AccessKey 已轮换

更详细的 Agent 操作规则、故障速查和验收清单见 [SKILL.md](SKILL.md)。
