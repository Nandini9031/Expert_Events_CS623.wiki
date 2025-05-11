# Installation Guide

Follow these steps to set up Expert Events on your server:

## Prerequisites
- PHP 7.0 or higher
- MySQL 5.7 or higher
- Web server (Apache/Nginx)

## Step-by-Step Installation
1. **Clone the repository**
 https://github.com/Nandini9031/Expert_Events_CS623.git


2. **Import database schema**
- Locate the SQL file in the `/sql` directory
- Create a new MySQL database
- Import the SQL file using phpMyAdmin or command line:
  ```
  mysql -u username -p database_name < sql/schema.sql
  ```

3. **Configure database connection**
- Open `includes/db.php`
- Update the following variables with your database credentials:
  ```php
  $host = 'your_database_host';
  $db = 'your_database_name';
  $user = 'your_database_username';
  $pass = 'your_database_password';
  ```

4. **Deploy to web server**
- Move all files to your web server's document root
- Ensure proper file permissions (typically 755 for directories, 644 for files)

5. **Create admin account**
- Navigate to `create_admin.php` in your browser
- Follow the prompts to create an administrator account
- Delete `create_admin.php` after use for security

6. **Access the application**
- Open your web browser and navigate to the application URL
- Log in with your admin credentials

![Installation Complete](images/installation-complete.png)
