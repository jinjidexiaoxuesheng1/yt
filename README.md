# Python 接单工作室 — 个人接单网站

基于 Flask 的个人接单网站，前台展示服务 + 客户下单，后台管理订单。

## 项目结构

```
d:\myself\
├── main.py              # Flask 入口 & 路由
├── config.py            # 配置（数据库、密钥、管理员账号）
├── models.py            # 数据库模型（Admin、Order）
├── requirements.txt     # Python 依赖
├── static/
│   ├── css/style.css    # 全站样式（深色主题，响应式）
│   └── js/script.js     # 前台动画脚本
├── templates/
│   ├── index.html       # 首页（服务展示）
│   ├── order.html       # 提交需求页
│   └── admin/
│       ├── login.html   # 管理员登录
│       ├── dashboard.html # 订单列表（筛选+分页）
│       └── detail.html  # 订单详情（更新状态/备注）
└── instance/
    └── orders.db        # SQLite 数据库（自动创建）
```

## 功能

### 前台

- 4 梯队服务展示：热门爆款 / 进阶 / 专业项目 / 学生专区
- 每项服务标注单价，带下单按钮
- 客户提交需求表单（姓名、联系方式、服务类型、预算、描述）
- 数据存入 SQLite，可在后台查看
- 滚动动画、手机端自适应

### 后台

- 管理员登录
- 订单统计（总数 / 待处理 / 进行中 / 已完成）
- 按状态筛选订单
- 订单详情页：查看客户信息、需求描述
- 更新订单状态（待处理 → 进行中 → 已完成 / 已拒绝）
- 添加管理员备注（报价、沟通记录等）
- 分页浏览、删除订单

## 服务项目一览

| 梯队 | 服务 | 单价 |
|------|------|------|
| 🔥 热门爆款 | 自动化脚本 | ¥50～300 |
| 🔥 热门爆款 | 数据处理 / 分析作业 | ¥80～400 |
| 🔥 热门爆款 | 小工具打包 exe | +¥30～150 |
| ⚡ 进阶 | 爬虫项目 | ¥300～1500+ |
| ⚡ 进阶 | 办公自动化进阶 | ¥200～800 |
| ⚡ 进阶 | 简单 Web 小网站 | ¥800～3000 |
| ⚡ 进阶 | 数据分析可视化 | ¥500～2000 |
| 🚀 专业 | 数据挖掘 / 机器学习 | ¥1500～8000+ |
| 🚀 专业 | 量化交易策略 | ¥1000～上万 |
| 🚀 专业 | 人工智能小项目 | ¥2000～10000 |
| 🎓 学生 | 课程作业 / 期末大作业 | ¥50～300 |
| 🎓 学生 | 毕业设计 | ¥500～3000 |

## 快速启动

### 1. 安装依赖

```bash
pip install -r requirements.txt
```

### 2. 启动网站

```bash
python main.py
```

### 3. 访问页面

| 页面 | 地址 |
|------|------|
| 前台首页 | http://localhost:5000 |
| 提交需求 | http://localhost:5000/order |
| 后台管理 | http://localhost:5000/admin |

### 4. 默认管理员账号

- 用户名：`admin`
- 密码：`admin123`

> ⚠️ 部署到服务器前，务必修改密码！见下方配置说明。

## 配置说明

`config.py` 中的关键配置项：

| 配置项 | 说明 | 默认值 |
|--------|------|--------|
| `SECRET_KEY` | Flask 会话加密密钥 | `dev-secret-key-change-in-production` |
| `ADMIN_USERNAME` | 管理员用户名 | `admin` |
| `ADMIN_PASSWORD` | 管理员密码 | `admin123` |

生产环境建议通过环境变量设置：

```bash
export SECRET_KEY="你的随机密钥"
export ADMIN_USERNAME="你的用户名"
export ADMIN_PASSWORD="你的强密码"
```

Windows PowerShell：

```powershell
$env:SECRET_KEY = "你的随机密钥"
$env:ADMIN_USERNAME = "你的用户名"
$env:ADMIN_PASSWORD = "你的强密码"
```

## 生产部署

### 方案一：Gunicorn + Nginx（推荐）

```bash
pip install gunicorn
gunicorn -w 4 -b 0.0.0.0:8000 main:app
```

Nginx 配置示例：

```nginx
server {
    listen 80;
    server_name yourdomain.com;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    location /static/ {
        alias /path/to/myself/static/;
    }
}
```

### 方案二：宝塔面板

1. 宝塔安装 Python 项目管理器
2. 添加项目，启动文件选 `main.py`
3. 配置域名反向代理

### HTTPS 配置

1. 申请 SSL 证书（Let's Encrypt 免费）
2. Nginx 配置 443 端口
3. HTTP 自动跳转 HTTPS

## 技术栈

- **后端**：Python 3 + Flask
- **数据库**：SQLite（轻量，无需额外安装）
- **ORM**：Flask-SQLAlchemy
- **认证**：Flask-Login
- **前端**：HTML / CSS / JavaScript
- **样式**：深色主题，CSS 变量，响应式布局

## 自定义修改

### 修改服务内容

编辑 `templates/index.html`，找到 `service-card` 区域，修改：
- `service-icon`（图标 emoji）
- `h3`（服务名称）
- `p`（服务描述）
- `price-tag`（价格）

### 修改服务类型选项

编辑 `templates/order.html`，找到 `<select id="service_type">`，增删 `<option>`。

### 修改个人信息

编辑 `templates/index.html` 的 `about` 区域和 `hero` 区域。

### 修改样式

编辑 `static/css/style.css`，CSS 变量在文件顶部 `:root` 中集中定义。

## 常见问题

**Q：数据库在哪？**
A：首次运行自动创建 `instance/orders.db`，SQLite 文件数据库，无需额外安装。

**Q：如何重置管理员密码？**
A：删除 `instance/orders.db` 重新启动，或直接改 `config.py` 中的 `ADMIN_PASSWORD` 后重启。

**Q：如何清空所有订单？**
A：删除 `instance/orders.db` 重新启动即可。

**Q：手机端能正常使用吗？**
A：全站响应式适配，手机端导航自动折叠为汉堡菜单。

## License

MIT
