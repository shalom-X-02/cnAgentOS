# AI智能瞭望与智能问数系统 - 项目架构与开发指南

## 一、项目概述

### 1.1 项目名称
AI智能瞭望与智能问数系统

### 1.2 项目定位
基于 Tornado 框架构建的 B/S 架构 Web 应用系统，采用经典 MVC 三层架构设计。当前已完成用户认证模块（登录/注册/退出）的开发与验证，后续将在此基础上扩展 AI 智能瞭望与智能问数核心业务功能。

### 1.3 技术栈

| 层级 | 技术 | 版本/说明 |
|------|------|-----------|
| 运行环境 | Python | 3.12 |
| Web 框架 | Tornado | 6.5.5 |
| 数据库 | SQLite3 | Python 内置 |
| 前端标记 | HTML5 | 模板引擎：Tornado Template |
| UI 组件库 | **Layui** | **2.13.6（主框架）** |
| 响应式布局 | **Bootstrap** | **5.3.8** |
| 图标库 | **Font Awesome** | **5.15.4** |
| 样式 | CSS3 | 自定义样式 |
| 脚本 | JavaScript | 原生 JS |
| 虚拟环境 | venv | `py -m venv venv` |

> **重要约束：** 所有前端组件必须本地化引用，禁止引用互联网 CDN 资源。

### 1.4 运行方式

```bash
# 激活虚拟环境（Windows PowerShell）
.\venv\Scripts\Activate.ps1

# 启动服务
python app.py
```

服务默认监听端口：**10086**，访问地址：`http://localhost:10086`

---

## 二、项目目录结构

```
cnAgentOS/
│
├── app.py                          # 主程序入口（服务器容器 + 应用本体）
├── test.py                         # 单元测试脚本（临时测试用例）
│
├── app/                            # 主业务包（MVC 代码）
│   ├── __init__.py                 # 包标识文件
│   │
│   ├── controllers/                # 【C】控制层 - 请求处理与路由分发
│   │   ├── __init__.py             # 包标识（空文件）
│   │   ├── base.py                 # 公共基类 BaseHandler（统一登录态认证）
│   │   ├── auth.py                 # 认证控制器（登录/注册/退出）
│   │   └── home.py                 # 后台首页控制器
│   │
│   ├── models/                     # 【M】模型层 - 数据库访问与业务逻辑
│   │   ├── __init__.py             # 包标识（空文件）
│   │   ├── db.py                   # SQLite 数据库连接与初始化
│   │   └── user.py                 # 用户模型（UserRepository）
│   │
│   ├── templates/                  # 【V】视图层 - HTML 模板
│   │   ├── base.html               # 基础布局模板（所有页面继承）
│   │   ├── login.html              # 登录页模板
│   │   ├── index.html              # 后台首页模板
│   │   └── register.html           # 注册页模板（已创建，待实现）
│   │
│   └── static/                     # 静态资源
│       ├── css/
│       │   └── base.css            # 全局公共样式
│       ├── js/
│       │   └── base.js             # 全局公共脚本
│       └── dist/                   # 第三方前端组件（本地化）
│           ├── layui-v2.13.6/      # Layui UI 组件库
│           │   └── layui/          #   css/ + layui.js + font/
│           ├── bootstrap-5.3.8-dist/ # Bootstrap 响应式框架
│           │   └── css/ + js/
│           └── fontawesome-free-5.15.4-web/ # Font Awesome 图标库
│               └── css/ + js/ + webfonts/
│
├── database/                       # 数据库文件目录
│   └── app.db                      # SQLite 数据库文件（启动时自动创建）
│
└── venv/                           # Python 虚拟环境（不纳入版本管理）
```

---

## 三、架构设计详解

### 3.1 整体架构：MVC 三层模式

```
┌─────────────────────────────────────────────────────────┐
│                    app.py (入口)                         │
│  ┌───────────────────────────────────────────────────┐  │
│  │  Tornado HTTPServer + IOLoop (端口 10086)          │  │
│  │  ┌─────────────────────────────────────────────┐  │  │
│  │  │  tornado.web.Application (路由表 + 配置)      │  │  │
│  │  │  ┌───────────────────────────────────────┐  │  │  │
│  │  │  │  Controllers (控制层)                   │  │  │  │
│  │  │  │  BaseHandler → LoginHandler            │  │  │  │
│  │  │  │              → LogoutHandler           │  │  │  │
│  │  │  │              → IndexHandler            │  │  │  │
│  │  │  └───────────────┬───────────────────────┘  │  │  │
│  │  │                  │ 调用                      │  │  │
│  │  │  ┌───────────────▼───────────────────────┐  │  │  │
│  │  │  │  Models (模型层)                        │  │  │  │
│  │  │  │  db.py → get_connection() / init_db()  │  │  │  │
│  │  │  │  user.py → UserRepository              │  │  │  │
│  │  │  └───────────────┬───────────────────────┘  │  │  │
│  │  │                  │ 返回数据                  │  │  │
│  │  │  ┌───────────────▼───────────────────────┐  │  │  │
│  │  │  │  Templates (视图层)                     │  │  │  │
│  │  │  │  base.html → login.html / index.html   │  │  │  │
│  │  │  └───────────────────────────────────────┘  │  │  │
│  │  └─────────────────────────────────────────────┘  │  │
│  └───────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
```

### 3.2 请求处理流程

```
用户请求 → Tornado 路由匹配 → 对应 Handler.get()/post()
    → 调用 Model 层（数据库操作）
    → 获取数据后 render() 渲染模板 或 redirect() 跳转
    → 返回 HTML 响应给浏览器
```

### 3.3 路由表（URL 映射）

| URL 路径 | Handler 类 | 方法 | 说明 | 是否需要登录 |
|----------|-----------|------|------|-------------|
| `/` | `IndexHandler` | GET | 后台首页 | ✅ 是 |
| `/auth/login` | `LoginHandler` | GET | 渲染登录页 | ❌ 否 |
| `/auth/login` | `LoginHandler` | POST | 提交登录验证 | ❌ 否 |
| `/auth/logout` | `LogoutHandler` | POST | 退出登录 | ✅ 是 |

### 3.4 应用配置（`make_app()` 函数）

```python
settings = dict(
    template_path = os.path.join(base_url, "app", "templates"),  # 模板目录
    static_path   = os.path.join(base_url, "app", "static"),     # 静态资源目录
    cookie_secret = "demo-cookie-secret-change-me",              # Cookie 加密密钥
    login_url     = "/auth/login",                               # 未登录跳转地址
    xsrf_cookies  = True,                                        # 开启 XSRF 防护
    debug         = True,                                        # 调试模式
    autoreload    = True                                         # 代码变更自动重启
)
```

---

## 四、各模块详细说明

### 4.1 入口文件 `app.py`

**职责：**
- 创建并配置 Tornado `Application` 实例
- 定义全局路由表
- 初始化数据库（调用 `init_db()`）
- 启动 HTTP 服务器（绑定端口 10086，多进程模式）

**关键代码逻辑：**
1. `make_app()` — 构建 Application，注入路由表和配置
2. `if __name__ == "__main__":` — 程序入口
   - 调用 `init_db()` 确保数据库表存在
   - 创建 `HTTPServer` 并绑定端口
   - `server.start()` 自动按 CPU 核心数启动多进程
   - `IOLoop.current().start()` 启动事件循环

**注意事项：**
- `cookie_secret` 当前为演示值，生产环境必须更换为强随机字符串
- `debug=True` 和 `autoreload=True` 仅用于开发阶段，生产环境应关闭

---

### 4.2 控制层（Controllers）

#### 4.2.1 `base.py` — 公共基类 `BaseHandler`

**继承关系：** `BaseHandler` → `tornado.web.RequestHandler`

**核心功能：**
- `get_current_user()` — 用户态认证方法
  - 从 `secure_cookie` 中读取 `username`
  - 返回解码后的用户名字符串，未登录返回 `None`
  - 配合 `@tornado.web.authenticated` 装饰器使用，未登录时自动跳转到 `login_url`（`/auth/login`）

**设计意图：**
所有业务 Handler 继承 `BaseHandler`，自动获得统一的登录态校验能力，避免重复代码。

#### 4.2.2 `auth.py` — 认证控制器

**`LoginHandler`（登录处理）**

| 方法 | 路径 | 功能 |
|------|------|------|
| `GET` | `/auth/login` | 渲染 `login.html` 登录页面 |
| `POST` | `/auth/login` | 接收表单 → 校验输入 → 调用 `UserRepository.verify_user()` → 写入 secure_cookie → 跳转到 `/` |

**POST 处理流程：**
```
1. 获取 username 和 password（strip 去空格）
2. 空值校验 → 400 状态码 + 错误提示
3. 调用 UserRepository.verify_user() 验证密码
4. 验证失败 → 401 状态码 + 错误提示
5. 验证成功 → set_secure_cookie("username", username) → redirect("/")
```

**`LogoutHandler`（退出处理）**

| 方法 | 路径 | 功能 |
|------|------|------|
| `POST` | `/auth/logout` | 清除 `username` cookie → 跳转到 `/auth/login` |

#### 4.2.3 `home.py` — 后台首页控制器

**`IndexHandler`**

| 方法 | 路径 | 功能 |
|------|------|------|
| `GET` | `/` | 渲染 `index.html`，传递 `username` 变量 |

**安全机制：**
- 使用 `@tornado.web.authenticated` 装饰器
- 未登录用户访问 `/` 会自动跳转到 `/auth/login`

---

### 4.3 模型层（Models）

#### 4.3.1 `db.py` — 数据库访问层

**核心函数：**

| 函数 | 返回值 | 说明 |
|------|--------|------|
| `_project_root()` | `str` | 获取项目根目录绝对路径 |
| `get_connection()` | `sqlite3.Connection` | 创建数据库连接，设置 `row_factory = sqlite3.Row`（支持字典式字段访问） |
| `init_db()` | `None` | 初始化数据库，创建 `users` 表（IF NOT EXISTS） |

**数据库路径：**
```
{项目根目录}/database/app.db
```
启动时自动创建目录和数据库文件。

**`users` 表结构：**

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| `id` | INTEGER | PRIMARY KEY AUTOINCREMENT | 自增主键 |
| `username` | TEXT | NOT NULL UNIQUE | 用户名（唯一） |
| `password_hash` | TEXT | NOT NULL | PBKDF2-SHA256 哈希值 |
| `salt` | TEXT | NOT NULL | 随机盐值（hex 编码） |
| `create_at` | TEXT | DEFAULT datetime('now') | 创建时间 |

**扩展说明：**
`db.py` 中预留了后续兼容 MySQL/PostgreSQL 等数据库的扩展空间。

#### 4.3.2 `user.py` — 用户模型 `UserRepository`

**密码加密方案：**
- 算法：`PBKDF2-HMAC-SHA256`
- 迭代次数：100,000 次
- 盐值：16 字节随机值（`secrets.token_bytes(16)`）
- 输出：hex 编码字符串

**核心方法：**

| 方法 | 参数 | 返回值 | 说明 |
|------|------|--------|------|
| `create_user()` | `username: str, password: str` | `bool` | 创建用户，用户名冲突返回 `False` |
| `get_user_by_username()` | `username: str` | `sqlite3.Row` / `None` | 根据用户名查询用户记录 |
| `verify_user()` | `username: str, password: str` | `bool` | 验证用户名和密码是否匹配 |

---

### 4.4 视图层（Templates）

#### 4.4.1 模板引擎：Tornado Template

**语法要点：**
- `{{ variable }}` — 输出变量
- `{% block body %}{% end %}` — 模板块占位
- `{% extends "base.html" %}` — 继承父模板
- `{% if condition %}...{% end %}` — 条件判断
- `{% module xsrf_form_html() %}` — 渲染 XSRF Token 隐藏字段

#### 4.4.2 `base.html` — 基础模板

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>{{ title }}</title>
    <link rel="stylesheet" href="{{ static_url('css/base.css') }}">
    <script src="{{ static_url('js/base.js') }}"></script>
</head>
<body>
    <div class="container">
        {% block body %}{% end %}
    </div>
</body>
</html>
```

**设计模式：** 所有子页面通过 `{% extends "base.html" %}` 继承此模板，在 `{% block body %}` 中填充各自内容。

#### 4.4.3 `login.html` — 登录页

- 继承 `base.html`
- 显示错误信息（`{% if error %}`）
- POST 表单提交到 `/auth/login`
- 包含 XSRF Token 防护

#### 4.4.4 `index.html` — 后台首页

- 继承 `base.html`
- 显示当前登录用户名
- 提供退出按钮（POST 到 `/auth/logout`）

#### 4.4.5 `register.html` — 注册页

- 文件已创建，内容为空
- 待后续实现注册功能时使用

---

### 4.5 静态资源（Static）

#### 4.5.1 `css/base.css` — 全局样式

```css
* { margin: 0; padding: 0; }
html, body { height: 100%; width: 100%; }
.error { color: red; }
```

#### 4.5.2 `js/base.js` — 全局脚本

```javascript
console.log("加载了JS")
```

#### 4.5.3 `dist/` — 第三方前端组件（本地化）

> **重要：** 所有第三方组件已本地化部署，禁止引用互联网 CDN。

**Layui 2.13.6**（主 UI 框架）
- 路径：`app/static/dist/layui-v2.13.6/layui/`
- 核心文件：`css/layui.css`、`layui.js`、`font/`
- 引用方式：
  ```html
  <link rel="stylesheet" href="{{ static_url('dist/layui-v2.13.6/layui/css/layui.css') }}">
  <script src="{{ static_url('dist/layui-v2.13.6/layui/layui.js') }}"></script>
  ```
- 官方文档：https://layui.dev/

**Bootstrap 5.3.8**（响应式布局）
- 路径：`app/static/dist/bootstrap-5.3.8-dist/`
- 核心文件：`css/bootstrap.min.css`、`js/bootstrap.bundle.min.js`
- 引用方式：
  ```html
  <link rel="stylesheet" href="{{ static_url('dist/bootstrap-5.3.8-dist/css/bootstrap.min.css') }}">
  <script src="{{ static_url('dist/bootstrap-5.3.8-dist/js/bootstrap.bundle.min.js') }}"></script>
  ```

**Font Awesome 5.15.4**（图标库）
- 路径：`app/static/dist/fontawesome-free-5.15.4-web/`
- 核心文件：`css/all.min.css`、`webfonts/`
- 引用方式：
  ```html
  <link rel="stylesheet" href="{{ static_url('dist/fontawesome-free-5.15.4-web/css/all.min.css') }}">
  ```

**访问方式：** 通过 Tornado 的 `static_url()` 函数生成带版本号的静态资源 URL，例如：
```
/static/css/base.css?v=abc123
```

---

## 五、安全机制

### 5.1 XSRF 防护
- 配置：`xsrf_cookies = True`
- 所有 POST 表单必须包含 `{% module xsrf_form_html() %}`
- Tornado 自动校验 XSRF Token

### 5.2 Cookie 安全
- 使用 `set_secure_cookie()` 加密存储用户名
- Cookie 内容经过签名，防止篡改
- `cookie_secret` 为签名密钥（当前为演示值）

### 5.3 密码安全
- 不使用明文存储密码
- 采用 PBKDF2-HMAC-SHA256 + 随机盐值
- 100,000 次迭代，抵御暴力破解

### 5.4 登录态认证
- `BaseHandler.get_current_user()` 统一认证入口
- `@tornado.web.authenticated` 装饰器自动拦截未登录请求
- 未登录自动跳转到 `/auth/login`

---

## 六、数据库设计

### 6.1 当前表结构

**`users` 表** — 用户信息表

```sql
CREATE TABLE IF NOT EXISTS users (
    id            INTEGER PRIMARY KEY AUTOINCREMENT,
    username      TEXT    NOT NULL UNIQUE,
    password_hash TEXT    NOT NULL,
    salt          TEXT    NOT NULL,
    create_at     TEXT    NOT NULL DEFAULT (datetime('now'))
);
```

### 6.2 后续扩展建议

根据 AI 智能瞭望与智能问数系统的业务需求，可能需要新增以下表：

| 表名 | 用途 | 关键字段 |
|------|------|----------|
| `ai_tasks` | AI 任务记录 | task_id, user_id, task_type, status, result, created_at |
| `data_sources` | 数据源配置 | source_id, name, type, config, created_at |
| `query_logs` | 问数查询日志 | log_id, user_id, query_text, result, created_at |
| `dashboard_configs` | 仪表盘配置 | config_id, user_id, layout, widgets, updated_at |
| `chat_sessions` | 对话会话 | session_id, user_id, messages, created_at |

---

## 七、开发规范与约定

### 7.1 命名规范

| 类型 | 规范 | 示例 |
|------|------|------|
| Python 文件 | 小写下划线 | `user_repository.py` |
| Handler 类 | 大驼峰 + Handler 后缀 | `LoginHandler`, `DataQueryHandler` |
| Model 类 | 大驼峰 + Repository 后缀 | `UserRepository`, `TaskRepository` |
| 模板文件 | 小写下划线 + .html | `login.html`, `data_query.html` |
| 静态资源 | 小写下划线 | `base.css`, `data_query.js` |
| URL 路径 | 小写 + 斜杠分隔 | `/auth/login`, `/api/data/query` |

### 7.2 代码组织原则

1. **Controller 层**：只处理 HTTP 请求/响应逻辑，不包含业务逻辑
2. **Model 层**：封装数据库操作和业务规则
3. **View 层**：只负责数据展示，不包含业务逻辑
4. **新增功能**：按 `Model → Controller → View` 顺序开发

### 7.3 新增页面开发流程

```
1. 在 models/ 下创建或扩展 Model（数据库操作）
2. 在 controllers/ 下创建 Handler（请求处理）
3. 在 app.py 的 make_app() 中注册路由
4. 在 templates/ 下创建 HTML 模板
5. 在 static/ 下添加对应的 CSS/JS（如需要）
6. 在 test.py 中编写测试用例验证
```

---

## 八、测试说明

### 8.1 `test.py` 用途

- 临时测试脚本，用于模块/方法级测试
- 当前包含用户创建和登录验证的测试用例

### 8.2 当前测试内容

```python
from app.models.db import init_db
from app.models.user import UserRepository

init_db()
# 创建用户（已注释）
# UserRepository.create_user("admin", "123456")

# 查询用户
UserRepository.get_user_by_username("admin")

# 登录验证
UserRepository.verify_user("admin", "123456")
```

### 8.3 运行测试

```bash
python test.py
```

---

## 九、已实现功能清单

| 功能模块 | 状态 | 说明 |
|----------|------|------|
| 项目框架搭建 | ✅ 完成 | Tornado MVC 三层架构 |
| 数据库初始化 | ✅ 完成 | SQLite 自动建表 |
| 用户注册（Model） | ✅ 完成 | `UserRepository.create_user()` |
| 用户登录 | ✅ 完成 | 表单提交 → 密码验证 → Cookie 写入 → 跳转 |
| 登录态保持 | ✅ 完成 | Secure Cookie + BaseHandler 认证 |
| 退出登录 | ✅ 完成 | 清除 Cookie → 跳转登录页 |
| XSRF 防护 | ✅ 完成 | 全局开启 |
| 后台首页 | ✅ 完成 | 需登录访问，显示用户名 |
| 注册页面（View） | ⏳ 待实现 | 模板文件已创建，逻辑未实现 |
| 注册功能（Controller） | ⏳ 待实现 | 路由和 Handler 未实现 |

---

## 十、待开发功能规划（AI 智能瞭望与智能问数系统）

### 10.1 核心业务模块（待规划）

> 以下模块需根据具体需求文档进一步细化：

1. **智能瞭望模块**
   - 数据监控与预警
   - 实时数据看板
   - 异常检测与通知

2. **智能问数模块**
   - 自然语言查询（NL2SQL）
   - 数据可视化展示
   - 对话式数据分析

3. **数据管理模块**
   - 数据源接入与配置
   - 数据表管理
   - 数据字典维护

4. **用户与权限模块**
   - 角色权限管理
   - 操作日志审计
   - 用户信息管理

### 10.2 技术扩展方向

- 数据库兼容层（MySQL/PostgreSQL）
- RESTful API 接口设计
- 前端框架：Layui（主）+ Bootstrap（辅助布局）+ Font Awesome（图标）
- AI 模型集成（LLM API 调用）
- 异步任务处理（Celery/Tornado 异步）
- 向量数据库集成（语义检索）

---

## 十一、常见问题与注意事项

### 11.1 端口占用
如果启动时提示端口 10086 被占用，可在 `app.py` 中修改 `server.bind(端口号)`。

### 11.2 Cookie Secret
生产环境必须更换 `cookie_secret` 为强随机字符串：
```python
import secrets
cookie_secret = secrets.token_urlsafe(64)
```

### 11.3 调试模式
生产环境应设置 `debug=False` 和 `autoreload=False`。

### 11.4 数据库迁移
当前使用 SQLite，如需迁移到其他数据库，需修改 `db.py` 中的连接逻辑和 SQL 方言。

### 11.5 虚拟环境
所有依赖安装和开发工作必须在 `venv` 虚拟环境中进行：
```bash
# Windows PowerShell
.\venv\Scripts\Activate.ps1

# 验证
python -c "import tornado; print(tornado.version)"
```

---

## 十二、快速参考

### 12.1 关键文件速查

| 文件 | 作用 | 修改频率 |
|------|------|----------|
| `app.py` | 入口、路由注册、配置 | 新增路由时修改 |
| `app/controllers/base.py` | 公共基类 | 较少修改 |
| `app/controllers/auth.py` | 认证逻辑 | 较少修改 |
| `app/controllers/home.py` | 后台首页 | 按需扩展 |
| `app/models/db.py` | 数据库连接 | 较少修改 |
| `app/models/user.py` | 用户模型 | 按需扩展 |
| `app/templates/base.html` | 基础模板 | 全局样式调整时修改 |

### 12.2 常用命令

```bash
# 启动服务
python app.py

# 运行测试
python test.py

# 激活虚拟环境
.\venv\Scripts\Activate.ps1

# 安装依赖（如需新增）
pip install <package_name>
```

---

> **文档版本：** v1.1  
> **更新日期：** 2026-05-23  
> **更新说明：** 新增 Layui 2.13.6 / Bootstrap 5.3.8 / Font Awesome 5.15.4 本地化部署，更新技术栈与目录结构  
> **说明：** 本文档为项目架构学习总结，用于指导后续 AI 智能瞭望与智能问数系统的开发工作。
