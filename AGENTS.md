# 宠物零食售卖 — 全栈项目

## 项目简介
宠物零食在线售卖平台，包含用户端（商品浏览、购物车、下单）和管理端（商品管理、订单管理）。

## 技术栈

| 层级 | 技术 |
|------|------|
| 前端 | Vue 3 + Vite + TypeScript + Element Plus + Pinia + Vue Router 4 |
| 后端 | Django + Django REST Framework + SimpleJWT |
| 数据库 | MySQL 8 |
| HTTP 请求 | Axios |
| 容器化 | Docker Compose（MySQL + Django） |

## 项目目录结构

```
pet-treats/
├── frontend/                  # Vue 3 前端
│   ├── src/
│   │   ├── views/             # 页面组件
│   │   ├── components/        # 复用组件
│   │   ├── stores/            # Pinia stores
│   │   ├── router/            # 路由配置
│   │   ├── api/               # Axios API 封装
│   │   └── utils/             # 工具函数
│   ├── vite.config.ts
│   └── package.json
│
├── backend/                   # Django 后端
│   ├── config/                # Django 项目配置（settings/urls）
│   ├── apps/
│   │   ├── users/             # 用户模块
│   │   ├── products/          # 商品模块
│   │   ├── cart/              # 购物车
│   │   ├── orders/            # 订单模块
│   │   └── admin_dashboard/   # 管理后台 API
│   ├── media/                 # 上传图片目录
│   ├── requirements.txt
│   └── manage.py
│
├── docker-compose.yml         # MySQL + Django 本地环境
└── docs/
```

## 数据库核心模型

```
User         → 继承 AbstractUser，加 role（普通/管理员）
Category     → name, slug, sort_order
Product      → name, desc, price, stock, category(FK), is_active, images
ProductImage → product(FK), image, sort_order
Cart         → user(FK), product(FK), quantity
Order        → user(FK), status, total_amount, address, created_at
OrderItem    → order(FK), product(FK), product_snapshot(JSON), quantity, price
Address      → user(FK), name, phone, region, detail, is_default
Review       → user(FK), product(FK), rating, content, created_at
```

## API 返回格式规范

所有 API 返回格式统一为：
```json
{
  "code": 200,
  "message": "success",
  "data": { ... }
}
```
## 代码规范

### 通用
- 变量/函数命名使用 camelCase（JS/TS）或 snake_case（Python）
- Django model 字段注释用中文
- Vue 组件统一使用 `<script setup>` + TypeScript
- 后端 Python 包使用 pip + requirements.txt 管理

### 前端
- 页面文件放在 `views/`，按模块分文件夹
- 复用组件放在 `components/`，按功能分文件夹
- API 调用统一放在 `api/` 目录，按模块拆分文件
- Pinia store 按功能模块拆分

### 后端
- 每个 Django app 独立模块，包含 models / serializers / views / urls
- 视图集优先使用 ViewSet，统一路由注册
- 权限控制使用 DRF 权限类 + JWT
- 敏感配置（SECRET_KEY、数据库密码）使用环境变量

## 关键决策

- 前后端分离开发：前端 localhost:5173，后端 localhost:8000
- 跨域使用 django-cors-headers
- 生产环境用 Nginx 反向代理统一域名
- 支付初期先做模拟支付（后台手动标记已支付），后续再对接支付宝/微信支付
- 图片上传初期用 Django MEDIA_ROOT 本地存储

## 启动方式

### 开发环境
```bash
# 启动 MySQL
docker-compose up -d

# 启动后端
cd backend
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver

# 启动前端
cd frontend
npm install
npm run dev
```
