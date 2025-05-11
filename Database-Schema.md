# Database Schema

Expert Events uses a relational database with the following structure:

![Database Schema Diagram](images/database-schema.png)

## Tables Overview

### users
Stores user account information and authentication details.

| Column | Type | Description |
|--------|------|-------------|
| id | INT | Primary key |
| full_name | VARCHAR(100) | User's full name |
| email | VARCHAR(100) | User's email address |
| username | VARCHAR(50) | Login username |
| password | VARCHAR(255) | Hashed password |
| role | ENUM | 'user', 'manager', or 'admin' |
| is_approved | BOOLEAN | Account approval status |
| created_at | TIMESTAMP | Account creation time |

### events
Contains event details and ownership information.

| Column | Type | Description |
|--------|------|-------------|
| id | INT | Primary key |
| user_id | INT | Foreign key to users table |
| name | VARCHAR(100) | Event name |
| description | TEXT | Event description |
| date | DATE | Event date |
| time | TIME | Event time |
| location | VARCHAR(255) | Event location |
| created_at | TIMESTAMP | Event creation time |

### packages
Defines available service packages and pricing.

| Column | Type | Description |
|--------|------|-------------|
| id | INT | Primary key |
| title | VARCHAR(100) | Package title |
| description | TEXT | Package description |
| price | DECIMAL | Base price |
| discount | INT | Discount percentage |
| created_at | TIMESTAMP | Package creation time |

### bookings
Records package bookings for specific events.

| Column | Type | Description |
|--------|------|-------------|
| id | INT | Primary key |
| user_id | INT | Foreign key to users table |
| event_id | INT | Foreign key to events table |
| package_id | INT | Foreign key to packages table |
| total_price | DECIMAL | Final price after discount |
| created_at | TIMESTAMP | Booking time |

### progress_updates
Tracks work progress for events.

| Column | Type | Description |
|--------|------|-------------|
| id | INT | Primary key |
| manager_id | INT | Foreign key to users table |
| event_id | INT | Foreign key to events table |
| update_text | TEXT | Progress update content |
| updated_at | TIMESTAMP | Update time |

### guests
Manages guest invitations and RSVPs.

| Column | Type | Description |
|--------|------|-------------|
| id | INT | Primary key |
| event_id | INT | Foreign key to events table |
| email | VARCHAR(100) | Guest email address |
| rsvp_status | ENUM | 'yes', 'no', 'maybe', or NULL |
| created_at | TIMESTAMP | Invitation time |