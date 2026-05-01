# Wisdom Star Gaokao Application Data Analysis Platform

The Wisdom Star Gaokao Application Data Analysis Platform is a comprehensive auxiliary system designed for Gaokao students, parents, and education administrators. The platform integrates core data such as university information, major-specific data, and historical admission score lines, and employs data analysis and intelligent recommendation algorithms to provide scientific application recommendations for candidates.

## Project Architecture

```
wisdom-star-gaokao-application-data-analysis-platform/
├── gkzy-backend/          # Backend service (Flask)
├── gkzy-frontend/         # Frontend application (Vue 3 + Vite)
└── gkzy-data-engine/      # Data crawling engine
```

## Technology Stack

### Backend

- **Web Framework**: Flask
- **Database**: MySQL
- **Caching**: Flask-Caching
- **Machine Learning**: scikit-learn (application recommendation model)
- **Data Processing**: pandas

### Frontend

- **Framework**: Vue 3
- **Build Tool**: Vite
- **HTTP Client**: axios
- **Routing**: Vue Router
- **State Management**: Pinia

### Data Engine

- **Crawling Framework**: requests
- **Data Formats**: JSON, CSV

## Functional Modules

### User Side

| Module | Description |
|--------|-------------|
| School Search | Filter schools by province, type, and tier; view detailed school information and historical admission scores |
| Major Search | Search for major information and view universities offering the major and employment data |
| Intelligent Recommendation | Generate personalized application recommendations based on candidate’s score, province, and subject choices |
| Favorites Management | Save preferred schools and majors |
| Data Analysis | Multi-dimensional comparison, trending searches, and deep search capabilities |

### Admin Side

| Module | Description |
|--------|-------------|
| User Management | View, add, edit, and reset passwords for regular users |
| Data Import | Bulk import school, major, and admission data via Excel/CSV files |
| System Configuration | Modify system parameters and log configuration changes |

## Quick Start

### Environment Requirements

- Python 3.8+
- Node.js 16+
- MySQL 5.7+

### Backend Deployment

```bash
cd gkzy-backend

# Install dependencies
pip install -r requirements.txt

# Configure environment variables
cp .env.example .env
# Edit .env to fill in database connection details

# Initialize database
flask db init
flask db migrate
flask db upgrade

# Start the server
python run.py
```

### Frontend Deployment

```bash
cd gkzy-frontend

# Install dependencies
npm install

# Development mode
npm run dev

# Production build
npm run build
```

### Data Engine Usage

```bash
cd gkzy-data-engine

# Install dependencies (if needed)
pip install requests pyyaml

# Run crawlers
python spiders/school_spider.py
python spiders/major_spider.py
```

## Project Structure

### Backend Structure (gkzy-backend/app)

```
app/
├── __init__.py           # Application factory
├── config.py             # Configuration class
├── extensions.py         # Extension instances
├── models/              # Data models
│   ├── user.py
│   ├── admin.py
│   ├── school.py
│   ├── major.py
│   ├── adm_record.py     # Admission records
│   ├── school_heat.py    # School popularity
│   └── mock_volunteer.py # Mock applications
├── routes/               # Route blueprints
│   ├── auth.py          # User authentication
│   ├── school.py        # School endpoints
│   ├── major.py         # Major endpoints
│   ├── favorite.py      # Favorites endpoints
│   ├── recommendation.py # Recommendation endpoints
│   └── overview.py      # Overview statistics
├── services/            # Business logic
│   ├── admin_auth.py    # Admin authentication
│   ├── analysis.py      # Data analysis
│   ├── data_import.py   # Data import
│   ├── school.py        # School service
│   ├── overview.py      # Overview service
│   └── recommendation.py # Recommendation service
└── utils/               # Utility functions
    └── response.py      # Response wrapper
```

### Frontend Structure (gkzy-frontend/src)

```
src/
├── api/                  # API calls
├── components/           # Shared components
├── router/              # Routing configuration
├── store/               # State management
├── utils/               # Utility functions
└── views/               # Page components
    ├── analysis/        # Data analysis page
    └── admin/           # Admin dashboard page
```

## API Endpoints

### User Authentication

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/auth/register` | POST | User registration |
| `/api/auth/login` | POST | User login |
| `/api/auth/logout` | POST | User logout |
| `/api/auth/profile` | GET/PUT | Get/update user profile |

### School Information

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/school/list` | GET | School list (paginated and filtered) |
| `/api/school/detail` | GET | Detailed school information |