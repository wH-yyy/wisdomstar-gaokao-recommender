# 智星高考志愿推荐系统

智星高考志愿数据分析平台是一套面向高考学生、家长及教育管理者的全方位志愿填报辅助系统。平台整合了全国高校信息、专业数据、历年录取分数线等核心数据，运用数据分析和机器学习算法，为考生提供科学的志愿填报建议和智能推荐服务。

## 项目概述

本项目采用前后端分离架构，包含三个核心模块：
- **gkzy-backend**: 基于Flask的后端API服务，提供数据管理和智能推荐功能
- **gkzy-frontend**: 基于Vue 3的前端应用，提供用户交互界面和数据可视化
- **gkzy-data-engine**: 数据爬取和ETL处理引擎，负责数据采集和清洗

## 系统架构

```
wisdom-star-gaokao-application-data-analysis-platform/
├── gkzy-backend/          # 后端服务（Flask + MySQL）
├── gkzy-frontend/         # 前端应用（Vue 3 + Vite）
└── gkzy-data-engine/      # 数据爬取引擎（Python + Requests）
```
![系统架构图](architecture.png)

## 技术栈

### 后端技术栈 (gkzy-backend)
- **Web框架**: Flask 3.1.3
- **数据库**: MySQL 5.7+ (SQLAlchemy ORM)
- **缓存**: Flask-Caching (内存缓存)
- **机器学习**: scikit-learn 1.8.0, LightGBM 4.6.0
- **数据处理**: pandas 3.0.2, numpy 2.4.4
- **身份认证**: JWT (PyJWT)
- **数据导入**: openpyxl (Excel处理)
- **跨域支持**: Flask-CORS

### 前端技术栈 (gkzy-frontend)
- **框架**: Vue 3.5.30 + Composition API
- **构建工具**: Vite 8.0.0
- **UI组件库**: Element Plus 2.13.5
- **路由管理**: Vue Router 5.0.3
- **HTTP客户端**: axios 1.13.6
- **数据可视化**: ECharts 6.0.0
- **文件导出**: docx, jspdf, file-saver

### 数据引擎技术栈 (gkzy-data-engine)
- **爬虫框架**: requests
- **数据解析**: BeautifulSoup
- **配置文件**: YAML
- **数据格式**: JSON, CSV, JL (JSON Lines)

## 核心功能模块

### 1. 用户端功能

#### 1.1 学校查询系统
- **高校列表查询**: 支持按省份、城市、院校类型、985/211/双一流等条件筛选
- **学校详情查看**: 展示学校基本信息、历史沿革、师资力量、专业设置等
- **历年分数线**: 查看各专业历年录取分数线和位次
- **热度趋势分析**: 展示学校搜索热度和关注度变化

#### 1.2 专业查询系统
- **专业信息检索**: 按专业名称、代码、学科门类搜索
- **开设院校查询**: 查看专业在全国各高校的开设情况
- **就业数据分析**: 专业就业率、薪资水平、就业方向等信息
- **专业对比分析**: 多专业横向对比分析

#### 1.3 智能推荐系统
- **志愿推荐算法**: 基于机器学习模型的智能推荐
- **录取概率预测**: 根据分数、位次、选科预测录取概率
- **多维度推荐**: 考虑院校偏好、地域偏好、专业偏好等因素
- **推荐结果展示**: 分梯度展示冲刺、稳妥、保底院校

#### 1.4 数据分析功能
- **多维度对比**: 院校间、专业间的多维度对比分析
- **深度搜索**: 高级搜索和筛选功能
- **趋势分析**: 录取分数线、热度变化趋势分析
- **数据可视化**: 图表展示数据分析结果

#### 1.5 用户中心
- **用户注册/登录**: JWT身份认证
- **收藏管理**: 收藏感兴趣的学校和专业
- **个人资料**: 用户信息管理和偏好设置

### 2. 管理端功能

#### 2.1 用户管理
- **用户信息管理**: 查看、编辑、禁用用户账号
- **权限控制**: 管理员和普通用户权限分离
- **密码重置**: 管理员重置用户密码功能

#### 2.2 数据管理
- **批量数据导入**: 支持Excel/CSV格式数据导入
- **数据质量监控**: 数据完整性检查和异常检测
- **数据更新**: 定时更新和手动更新机制

#### 2.3 系统配置
- **参数配置**: 系统运行参数配置管理
- **日志管理**: 操作日志和系统日志记录
- **性能监控**: 系统运行状态监控

## 智能推荐算法

### 推荐模型架构
- **特征工程**: 基于历史录取数据构建特征
- **机器学习模型**: 使用LightGBM进行预测
- **特征编码**: 类别特征编码处理
- **模型训练**: 基于历史数据训练推荐模型

![推荐模型架构图](recommendation_model.png)

### 推荐流程
1. **数据预处理**: 清洗和标准化输入数据
2. **特征提取**: 提取用户特征和院校特征
3. **模型预测**: 使用训练好的模型进行预测
4. **结果排序**: 按录取概率和用户偏好排序
5. **结果展示**: 分梯度展示推荐结果

![推荐过程展示图](recommendation_process.png)

### 核心特征
- **用户特征**: 分数、位次、选科、省份
- **院校特征**: 历年分数线、热度、类型、地域
- **时间特征**: 年份趋势、季节性变化
- **交互特征**: 用户-院校交互历史

## 项目结构详解

### 后端项目结构 (gkzy-backend)
```
app/
├── __init__.py              # 应用工厂和配置
├── config.py                # 配置文件
├── extensions.py            # 扩展实例（数据库、缓存等）
├── middleware/              # 中间件
│   └── cors.py             # 跨域中间件
├── models/                  # 数据模型
│   ├── user.py             # 用户模型
│   ├── admin.py            # 管理员模型
│   ├── school.py           # 学校模型
│   ├── major.py            # 专业模型
│   ├── adm_record.py       # 录取记录模型
│   ├── school_heat.py      # 学校热度模型
│   ├── major_employment.py # 专业就业模型
│   ├── school_major.py     # 学校专业关联模型
│   ├── favorite.py         # 收藏模型
│   └── data_source.py      # 数据源模型
├── routes/                  # API路由
│   ├── auth.py             # 认证路由
│   ├── school.py           # 学校路由
│   ├── major.py            # 专业路由
│   ├── favorite.py         # 收藏路由
│   ├── recommendation.py   # 推荐路由
│   └── overview.py         # 概览路由
├── services/               # 业务逻辑服务
│   ├── admin_auth.py       # 管理员认证服务
│   ├── analysis.py         # 数据分析服务
│   ├── data_import.py      # 数据导入服务
│   ├── school.py           # 学校服务
│   ├── overview.py         # 概览服务
│   └── recommendation.py   # 推荐服务
└── utils/                  # 工具函数
    └── response.py         # 响应封装工具
```

### 前端项目结构 (gkzy-frontend)
```
src/
├── api/                    # API接口调用
│   ├── api.js             # 基础API配置
│   ├── school.js          # 学校相关API
│   ├── major.js           # 专业相关API
│   ├── recommendation.js  # 推荐相关API
│   ├── favorite.js        # 收藏相关API
│   ├── overview.js        # 概览相关API
│   └── heat.js            # 热度相关API
├── assets/                # 静态资源
├── components/            # 公共组件
│   ├── Header.vue         # 头部导航组件
│   └── HelloWorld.vue     # 示例组件
├── router/                # 路由配置
│   └── index.js           # 路由定义
├── store/                 # 状态管理
│   └── store.js           # Pinia状态存储
├── utils/                 # 工具函数
│   ├── request.js         # HTTP请求封装
│   └── chineseFont.js     # 中文字体工具
├── views/                 # 页面组件
│   ├── admin/             # 管理后台页面
│   │   ├── AdminDashboard.vue    # 管理员仪表板
│   │   ├── Login.vue             # 管理员登录
│   │   ├── Register.vue          # 管理员注册
│   │   ├── SystemConfig.vue      # 系统配置
│   │   └── components/           # 管理组件
│   ├── analysis/          # 数据分析页面
│   │   ├── DeepSearch.vue        # 深度搜索
│   │   ├── MultiDimensionAnalysis.vue  # 多维度分析
│   │   └── components/           # 分析组件
│   ├── Dashboard.vue              # 用户仪表板
│   ├── Login.vue                  # 用户登录
│   ├── Register.vue               # 用户注册
│   ├── Profile.vue                # 用户资料
│   ├── SchoolList.vue             # 学校列表
│   ├── SchoolDetail.vue           # 学校详情
│   ├── MajorList.vue              # 专业列表
│   ├── MajorDetail.vue            # 专业详情
│   ├── VolunteerRecommendation.vue # 志愿推荐
│   └── MultiDimensionCompare.vue  # 多维度对比
├── App.vue                # 根组件
├── main.js                # 入口文件
└── style.css              # 全局样式
```

### 数据引擎结构 (gkzy-data-engine)
```
data-engine/
├── spiders/               # 爬虫脚本
│   ├── school_spider.py          # 高校数据爬虫
│   ├── major_spider.py           # 专业数据爬虫
│   ├── school_major_spider.py    # 学校专业关联爬虫
│   ├── adm_record_spider.py      # 录取记录爬虫
│   └── score_segment_spider.py   # 分数段爬虫
├── temp/                  # 数据处理脚本
│   ├── import_school_and_major.py    # 学校专业数据导入
│   ├── import_scores.py              # 录取分数导入
│   ├── import_major_employment.py    # 就业数据导入
│   ├── import_school_heat.py         # 学校热度导入
│   ├── import_school_major.py        # 学校专业关联导入
│   ├── import_score_segment.py       # 分数段导入
│   └── sort_schools.py               # 学校排序
├── data/                  # 数据文件目录
│   ├── school_data.jl              # 学校数据
│   ├── major_data.jl               # 专业数据
│   ├── adm_record_all.json         # 录取记录
│   ├── school_major_data.csv       # 学校专业关联
│   └── specialties_all.json        # 专业详情
└── config.yaml           # 配置文件
```

