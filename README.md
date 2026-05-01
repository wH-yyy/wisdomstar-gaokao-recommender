

# 智星高考志愿数据分析平台

智星高考志愿数据分析平台是一套面向高考学生、家长及教育管理者的全方位志愿填报辅助系统。平台整合了高校信息、专业数据、历年录取分数线等核心数据，运用数据分析与智能推荐算法，为考生提供科学的志愿填报建议。

## 项目架构

```
wisdom-star-gaokao-application-data-analysis-platform/
├── gkzy-backend/          # 后端服务（Flask）
├── gkzy-frontend/         # 前端应用（Vue 3 + Vite）
└── gkzy-data-engine/      # 数据爬取引擎
```

![输入图片说明](architecture.png)

## 技术栈

### 后端

- **Web 框架**：Flask
- **数据库**：MySQL
- **缓存**：Flask-Caching
- **机器学习**：scikit-learn（志愿推荐模型）
- **数据处理**：pandas

### 前端

- **框架**：Vue 3
- **构建工具**：Vite
- **HTTP 客户端**：axios
- **路由管理**：Vue Router
- **状态管理**：Pinia

### 数据引擎

- **爬虫框架**：requests
- **数据格式**：JSON、CSV

## 功能模块

### 用户端

| 模块 | 功能描述 |
|------|----------|
| 学校查询 | 按省份、类型、层次筛选学校，查看学校详情及历年分数线 |
| 专业查询 | 搜索专业信息，查看专业开设院校及就业数据 |
| 智能推荐 | 基于考生成绩、省份、选科，智能推荐志愿方案 |
| 收藏管理 | 收藏感兴趣的学校和专业 |
| 数据分析 | 多维度对比、热搜趋势、深度搜索 |

### 管理端

| 模块 | 功能描述 |
|------|----------|
| 用户管理 | 查看、新增、编辑、重置密码普通用户 |
| 数据导入 | 上传 Excel/CSV 文件批量导入学校、专业、录取数据 |
| 系统配置 | 修改系统参数配置，记录配置变更日志 |

## 快速开始

### 环境要求

- Python 3.8+
- Node.js 16+
- MySQL 5.7+

### 后端部署

```bash
cd gkzy-backend

# 安装依赖
pip install -r requirements.txt

# 配置环境变量
cp .env.example .env
# 编辑 .env 填写数据库连接信息

# 初始化数据库
flask db init
flask db migrate
flask db upgrade

# 启动服务
python run.py
```

### 前端部署

```bash
cd gkzy-frontend

# 安装依赖
npm install

# 开发模式
npm run dev

# 生产构建
npm run build
```

### 数据引擎使用

```bash
cd gkzy-data-engine

# 安装依赖（如需要）
pip install requests pyyaml

# 运行爬虫
python spiders/school_spider.py
python spiders/major_spider.py
```

## 项目结构

### 后端结构（gkzy-backend/app）

```
app/
├── __init__.py           # 应用工厂
├── config.py             # 配置类
├── extensions.py         # 扩展实例
├── models/              # 数据模型
│   ├── user.py
│   ├── admin.py
│   ├── school.py
│   ├── major.py
│   ├── adm_record.py     # 录取记录
│   ├── school_heat.py    # 学校热度
│   └── mock_volunteer.py # 模拟志愿
├── routes/               # 路由蓝图
│   ├── auth.py          # 用户认证
│   ├── school.py        # 学校接口
│   ├── major.py         # 专业接口
│   ├── favorite.py      # 收藏接口
│   ├── recommendation.py # 推荐接口
│   └── overview.py      # 概览统计
├── services/            # 业务逻辑
│   ├── admin_auth.py    # 管理员认证
│   ├── analysis.py      # 数据分析
│   ├── data_import.py   # 数据导入
│   ├── school.py        # 学校服务
│   ├── overview.py      # 概览服务
│   └── recommendation.py  # 推荐服务
└── utils/               # 工具函数
    └── response.py      # 响应封装
```

### 前端结构（gkzy-frontend/src）

```
src/
├── api/                  # API 调用
├── components/           # 公共组件
├── router/              # 路由配置
├── store/               # 状态管理
├── utils/               # 工具函数
└── views/               # 页面组件
    ├── analysis/        # 数据分析页面
    └── admin/           # 管理后台页面
```

## API 接口

### 用户认证

| 接口 | 方法 | 描述 |
|------|------|------|
| `/api/auth/register` | POST | 用户注册 |
| `/api/auth/login` | POST | 用户登录 |
| `/api/auth/logout` | POST | 用户登出 |
| `/api/auth/profile` | GET/PUT | 获取/更新用户资料 |

### 学校信息

| 接口 | 方法 | 描述 |
|------|------|------|
| `/api/school/list` | GET | 学校列表（分页筛选） |
| `/api/school/detail