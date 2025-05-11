# Technical Architecture

Expert Events follows a traditional PHP web application architecture with the following components:

![Technical Architecture Diagram](images/technical-architecture.png)

## Frontend
- **HTML/CSS**: Standard markup and styling
- **PHP Templates**: Dynamic content rendering
- **JavaScript**: Enhanced user interactions
- **Responsive Design**: Adapts to different screen sizes

## Backend
- **PHP 7+**: Server-side scripting language
- **MySQL**: Relational database management system
- **Session Management**: User authentication and state
- **Form Processing**: Data validation and processing

## Security Features
- **Password Hashing**: BCRYPT algorithm for secure password storage
- **Prepared Statements**: Protection against SQL injection
- **Input Validation**: Sanitization of user inputs
- **Role-Based Access Control**: Restricted access based on user roles
- **Session Protection**: Guards against session hijacking

## System Components

### Authentication System
- Login/logout functionality
- Password reset capabilities
- Role-based redirects
- Account approval workflow

### Event Management
- Event creation and editing
- Event listing and filtering
- Event details display

### Package System
- Package creation and management
- Pricing and discount calculation
- Package booking workflow

### Progress Tracking
- Update submission
- Progress history
- Client notification

### Guest Management
- Invitation system
- RSVP tracking
- Guest list management

## File Structure

Expert_Events_CS623/
├── admin/                  # Admin-specific pages
├── manager/                # Manager-specific pages
├── user/                   # User-specific pages
├── includes/               # Shared components and utilities
│   ├── db.php              # Database connection
│   ├── header.php          # Common header
│   └── functions.php       # Helper functions
├── css/                    # Stylesheets
├── js/                     # JavaScript files
├── sql/                    # Database schema
├── index.php               # Homepage
├── login.php               # Login page
├── register.php            # Registration page
├── logout.php              # Logout script
└── create_admin.php        # Admin creation script
└── create_admin.php        # Admin creation script

