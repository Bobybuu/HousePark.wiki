# 💻 Development Setup Guide

## Prerequisites
- Python 3.8+
- PostgreSQL 12+
- Node.js 16+ (for frontend)
- Git

## Backend Setup
```bash
# Clone repository
git clone https://github.com/Bobybuu/HousePark.git
cd HousePark/server

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Environment configuration
cp .env.example .env
# Edit .env with your settings

# Database setup
python manage.py migrate
python manage.py createsuperuser

# Run development server
python manage.py runserver