API Documentation Page
Title: API-Documentation

markdown
# 🔌 API Documentation

## Base URL
http://127.0.0.1:8000/api/

text

## Authentication Endpoints

### Register User
```http
POST /api/auth/register/
Content-Type: application/json

{
  "username": "johndoe",
  "email": "john@example.com",
  "password": "securepassword",
  "password2": "securepassword",
  "user_type": "buyer",
  "first_name": "John",
  "last_name": "Doe",
  "phone_number": "+254712345678"
}
Login User
http
POST /api/auth/login/
Content-Type: application/json

{
  "username": "johndoe",
  "password": "securepassword"
}
Response Format
json
{
  "message": "Login successful",
  "user": {
    "id": 1,
    "username": "johndoe",
    "email": "john@example.com",
    "user_type": "buyer"
  },
  "tokens": {
    "refresh": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9...",
    "access": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9..."
  }
}
Property Endpoints (Coming Soon)
http
GET /api/properties/
GET /api/properties/{id}/
POST /api/properties/
PUT /api/properties/{id}/
DELETE /api/properties/{id}/
Testing API with Swagger
Visit: http://127.0.0.1:8000/ for interactive API documentation.

Authentication
Use JWT tokens in request headers:

http
Authorization: Bearer your_access_token_here
text

### **2. Deployment Guide Page**
**Title:** `Deployment-Guide`

```markdown
# 🚀 Deployment Guide

## Production Checklist
- [ ] Set DEBUG=False
- [ ] Configure production database
- [ ] Set up static files serving
- [ ] Configure email backend
- [ ] Set up SSL certificate
- [ ] Configure domain in ALLOWED_HOSTS

## Environment Variables
```env
# Production
DEBUG=False
SECRET_KEY=your-production-secret-key
ALLOWED_HOSTS=yourdomain.com,www.yourdomain.com

# Database
DB_NAME=housepark_prod
DB_USER=housepark_user
DB_PASSWORD=secure-password
DB_HOST=localhost
DB_PORT=5432

# Mapbox
MAPBOX_ACCESS_TOKEN=your-mapbox-token

# Email
EMAIL_BACKEND=django.core.mail.backends.smtp.EmailBackend
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USE_TLS=True
EMAIL_HOST_USER=your-email@gmail.com
EMAIL_HOST_PASSWORD=your-app-password
Server Setup (Ubuntu 20.04+)
bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install PostgreSQL
sudo apt install postgresql postgresql-contrib

# Create database and user
sudo -u postgres psql
CREATE DATABASE housepark_prod;
CREATE USER housepark_user WITH PASSWORD 'secure-password';
GRANT ALL PRIVILEGES ON DATABASE housepark_prod TO housepark_user;
\q

# Install Python and dependencies
sudo apt install python3-pip python3-venv
Deployment with Gunicorn & Nginx
bash
# Install Gunicorn
pip install gunicorn

# Test Gunicorn
gunicorn config.wsgi:application

# Create systemd service
sudo nano /etc/systemd/system/housepark.service
Example service file:

ini
[Unit]
Description=HousePark Django Application
After=network.target

[Service]
User=ubuntu
Group=www-data
WorkingDirectory=/home/ubuntu/HousePark/server
ExecStart=/home/ubuntu/HousePark/server/venv/bin/gunicorn --access-logfile - --workers 3 --bind unix:/home/ubuntu/HousePark/server/housepark.sock config.wsgi:application

[Install]
WantedBy=multi-user.target
text

### **3. User Guides Page**
**Title:** `User-Guides`

```markdown
# 👥 User Guides

## For Property Buyers

### Finding Properties
1. **Browse Listings**: Visit homepage to see featured properties
2. **Advanced Search**: Use filters for location, price, property type
3. **Save Favorites**: Click heart icon to save properties
4. **Contact Agents**: Use contact forms on property pages
5. **Schedule Tours**: Request property viewings

### Account Management
- **Profile Settings**: Update personal information
- **Saved Searches**: Save your search criteria
- **Email Alerts**: Get notified about new listings
- **Inquiry History**: Track your property inquiries

## For Property Sellers

### Creating Listings
1. **Register**: Create a seller account
2. **Get Approved**: Wait for admin verification
3. **Dashboard**: Access seller dashboard
4. **Create Listing**: Add property details, photos, pricing
5. **Publish**: Submit for review and publication

### Managing Listings
- **View Analytics**: Track views and inquiries
- **Update Information**: Edit property details
- **Respond to Inquiries**: Communicate with potential buyers
- **Price Adjustments**: Update pricing as needed

## For Real Estate Agents

### Agent Features
- **Multiple Listings**: Manage several properties
- **Client CRM**: Track client communications
- **Performance Analytics**: Monitor listing performance
- **Professional Profile**: Showcase experience and specialties

### Agent Dashboard
- **Listing Pipeline**: Track property status (Draft → Active → Sold)
- **Client Management**: Organize buyer/seller contacts
- **Commission Tracking**: Monitor earnings
- **Market Insights**: Access local market data

## Property Types Supported
- 🏡 **Land**: Vacant plots for development
- 🏢 **Commercial**: Office spaces, retail locations
- 🏠 **Rental**: Houses and apartments for rent
- 🏘️ **Apartment**: Condos and flats for sale
- 🏰 **Sale**: Residential properties for purchase
4. Troubleshooting Page
Title: Troubleshooting

markdown
# 🔧 Troubleshooting Guide

## Common Issues & Solutions

### Database Connection Issues
```bash
# Check if PostgreSQL is running
sudo systemctl status postgresql

# Start PostgreSQL if stopped
sudo systemctl start postgresql

# Test database connection
python manage.py dbshell

# If migrations are corrupted
rm -rf users/migrations/__pycache__
python manage.py makemigrations users
python manage.py migrate
Static Files Not Loading
bash
# Collect static files
python manage.py collectstatic

# Check static configuration in settings.py
# Verify STATIC_ROOT and STATIC_URL are set correctly
Module Import Errors
bash
# Check if all packages are installed
pip install -r requirements.txt

# Verify Python path
python -c "import django; print(django.__version__)"
JWT Authentication Issues
Token Expired: Refresh token using /api/auth/token/refresh/

Invalid Token: Re-login to get new tokens

CORS Errors: Check CORS configuration in settings

Mapbox Integration Problems
Map Not Loading: Verify MAPBOX_ACCESS_TOKEN in .env

Location Errors: Check coordinate formatting

Browser Console: Look for JavaScript errors

Development Server Issues
Port Already in Use
bash
# Find process using port 8000
sudo lsof -t -i tcp:8000

# Kill the process
sudo kill -9 $(sudo lsof -t -i tcp:8000)

# Or use different port
python manage.py runserver 8001
Migration Conflicts
bash
# Reset migrations (development only)
find . -path "*/migrations/*.py" -not -name "__init__.py" -delete
find . -path "*/migrations/*.pyc" -delete

python manage.py makemigrations
python manage.py migrate
Email Configuration
Gmail SMTP Setup
Enable 2-factor authentication

Generate app password

Use app password in EMAIL_HOST_PASSWORD

Test email sending: python manage.py sendtestemail

Getting Help
If you encounter issues not covered here:

Check Django logs in debug.log

Look for error messages in browser console

Contact: c43057772@gmail.com

WhatsApp: +254703274032

text

### **5. Contributing Guide Page**
**Title:** `Contributing-Guide`

```markdown
# 🤝 Contributing Guide

## How to Contribute

### Contact First
**Before making significant changes:**
- **Email**: c43057772@gmail.com
- **WhatsApp**: +254703274032
- **Response Time**: 24-48 hours

### Contribution Workflow
1. **Fork the repository**
2. **Create a feature branch**
3. **Make your changes**
4. **Test thoroughly**
5. **Submit pull request**

## Code Standards

### Python/Django
```python
# ✅ Good - Descriptive names, docstrings
class PropertyListView(APIView):
    """Handle property listing operations."""
    
    def get(self, request):
        """Retrieve filtered property listings."""
        properties = Property.objects.filter(is_active=True)
        serializer = PropertySerializer(properties, many=True)
        return Response(serializer.data)

# ❌ Avoid - Unclear names, no documentation
class propList(APIView):
    def get(self, req):
        p = Property.objects.filter(active=True)
        s = PropertySerializer(p, many=True)
        return Response(s.data)
Commit Messages
bash
# Format: type(scope): description

# Examples:
git commit -m "feat(auth): add email verification system"
git commit -m "fix(search): resolve location filter issue"
git commit -m "docs(api): update authentication documentation"
git commit -m "test(users): add registration test cases"
Pull Request Process
PR Checklist
Code follows project style guidelines

Tests added/updated for new features

Documentation updated

No breaking changes introduced

All tests pass

PR Template
markdown
## Description
Brief description of changes...

## Related Issues
Fixes #issue_number

## Testing
- [ ] Manual testing completed
- [ ] Unit tests added
- [ ] All existing tests pass

## Screenshots
[If applicable]
Development Setup
See [[Development-Setup]] for detailed instructions.

Need Help?
Small questions: Direct PR

Medium features: Email discussion

Major changes: WhatsApp/Email planning

text

## 🚀 How to Add These Pages

### **Step-by-Step:**
1. **Go to your wiki:** `https://github.com/Bobybuu/HousePark/wiki`
2. **Click "New Page"** in the sidebar
3. **Copy-paste** each page content above
4. **Click "Create page"**
5. **Repeat** for all 5 pages

### **Your Complete Wiki Structure:**


