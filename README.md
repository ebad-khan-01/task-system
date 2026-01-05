# Task System - PHP & MySQL Application

A full-stack web application built with PHP 8.2+, MySQL 8.0, HTML, JavaScript, and AJAX.

## Requirements

- XAMPP (PHP 8.2+ & MySQL 8.0)
- Apache Web Server
- MySQL Database

## Installation Steps

### 1. Install XAMPP
- Download and install XAMPP from [Apache Friends](https://www.apachefriends.org/)
- Ensure PHP 8.2 or higher is included
- Ensure MySQL 8.0 is included

### 2. Start Services
- Open XAMPP Control Panel
- Start **Apache** service
- Start **MySQL** service

### 3. Setup Database
1. Open phpMyAdmin: `http://localhost/phpmyadmin`
2. Create a new database or import the SQL file:
   - Click "New" to create a database named `task_system`
   - Or import `Backend/database.sql` file
3. After importing, run the password setup script:
   - Navigate to: `http://localhost/task-system/Backend/setup_passwords.php`
   - This will set the default passwords for super and admin users

### 4. Configure Database Connection
Edit `Backend/config.php` if your MySQL credentials are different:
```php
define('DB_HOST', 'localhost');
define('DB_USER', 'root');
define('DB_PASS', '');  // Change if you have a password
define('DB_NAME', 'task_system');
```

### 5. Set Up Project
- Copy the project folder to `C:\xampp\htdocs\task-system\`
- Or configure Apache virtual host to point to your project directory

### 6. Create Uploads Directory
Create an `uploads` folder in the `Backend` directory for product images:
```
Backend/uploads/
```

## Project Structure

```
task-system/
├── Backend/          # PHP backend files (admin panel)
│   ├── config.php    # Database configuration
│   ├── login.php     # Login API endpoint
│   ├── logout.php    # Logout handler
│   ├── dashboard.php # Admin dashboard
│   ├── users.php     # User management
│   ├── categories.php # Category management
│   ├── products.php  # Product management
│   ├── database.sql  # Database schema
│   └── uploads/      # Product images directory
├── Api/              # JSON API endpoints
│   ├── category.php  # Categories API
│   ├── product.php   # Products API
│   ├── user.php      # Users API
│   ├── signup.php    # Signup API
│   └── check_login.php # Login status check
└── Frontend/         # Frontend pages (HTML + JS + AJAX)
    ├── index.html    # Main product catalog page
    ├── login.html    # Login page
    └── signup.html   # Signup page
```

## Default Login Credentials

### Super Admin
- **Username:** `super`
- **Password:** `super`
- **Access:** All sections (Users, Categories, Products)

### Admin
- **Username:** `admin`
- **Password:** `admin`
- **Access:** Categories and Products only

## Features

### Backend Administration
1. **Session-Based Login System**
   - Secure session-based authentication
   - Role-based access control (super admin vs admin)

2. **User Management**
   - Add/edit admin users
   - Assign category and product permissions via checkboxes
   - Super admin can manage all users

3. **Category Management**
   - Add/edit/delete categories
   - Fields: Name, Description

4. **Product Management**
   - Add/edit/delete products
   - Fields: Name, Category, SKU, Description, Price, Image Upload
   - Image upload functionality

### JSON API Endpoints
- `Api/category.php` - Get all categories (JSON)
- `Api/product.php` - Get products by category (JSON)
- `Api/user.php` - User CRUD operations (JSON)
- `Api/signup.php` - User registration (JSON)
- `Api/check_login.php` - Check login status (JSON)

### Frontend Pages
1. **Product Catalog (`Frontend/index.html`)**
   - Left sidebar displays all categories (fetched via AJAX)
   - Products displayed based on selected category
   - Price shown only when user is logged in
   - All data fetched via AJAX from JSON APIs

2. **Signup Page (`Frontend/signup.html`)**
   - User registration form
   - AJAX submission to backend API

3. **Login Page (`Frontend/login.html`)**
   - Login form
   - AJAX submission to backend API

## Access URLs

### Backend (Admin Panel)
- Login: `http://localhost/task-system/Backend/login_form.php`
- Dashboard: `http://localhost/task-system/Backend/dashboard.php`
- Users: `http://localhost/task-system/Backend/users.php`
- Categories: `http://localhost/task-system/Backend/categories.php`
- Products: `http://localhost/task-system/Backend/products.php`

### Frontend (Public Pages)
- Home: `http://localhost/task-system/Frontend/index.html`
- Login: `http://localhost/task-system/Frontend/login.html`
- Signup: `http://localhost/task-system/Frontend/signup.html`

### API Endpoints
- Categories: `http://localhost/task-system/Api/category.php`
- Products: `http://localhost/task-system/Api/product.php?category_id=1`
- Check Login: `http://localhost/task-system/Api/check_login.php`

## Key Features Implementation

### Session-Based Authentication
- PHP sessions used for authentication
- Session variables store user ID, username, user type, and permissions
- Permissions loaded on login for admin users

### Permission System
- Super admin sees all categories and products
- Admin users see only assigned categories and products
- Permissions stored in `user_category_permissions` and `user_product_permissions` tables

### AJAX & JSON
- All frontend pages use AJAX to fetch data
- Backend APIs return JSON responses
- No PHP code in frontend - pure HTML, JavaScript, and AJAX

### Price Visibility
- Product prices are hidden for non-logged-in users
- Prices shown when user is logged in
- Login status checked via AJAX call to `Api/check_login.php`

## Security Features
- Prepared statements (PDO) to prevent SQL injection
- Password hashing using `password_hash()` and `password_verify()`
- Session-based authentication
- Input validation and sanitization
- CSRF protection through session validation

## Troubleshooting

### Database Connection Error
- Check MySQL service is running in XAMPP
- Verify database credentials in `Backend/config.php`
- Ensure database `task_system` exists

### Login Not Working
- Run `Backend/setup_passwords.php` to set default passwords
- Check session is started in `config.php`
- Verify database has user records

### Images Not Uploading
- Create `Backend/uploads/` directory
- Check directory permissions (should be writable)
- Verify `upload_max_filesize` in php.ini

### API Not Returning JSON
- Check PHP error logs
- Verify database connection
- Ensure proper headers are set (`Content-Type: application/json`)

## Notes
- All tasks are created in separate files as instructed
- No AI tools used for testing - manual testing required
- Follows strict folder structure: Backend, Api, Frontend
- Uses PDO prepared statements throughout
- All API responses are in JSON format

