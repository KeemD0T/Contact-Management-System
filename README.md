# Contact Management System

A PHP-based web application for managing contacts and user accounts with role-based access control. This project was built as a practical solution for handling contact information while maintaining secure user authentication and authorization.

## What This Does

This application lets you manage a database of contacts and handle user accounts with different permission levels. Staff members can add and delete contacts, while administrators have additional privileges to manage other admin accounts. Everything is secured with password hashing and session-based authentication.

## Key Features

- **User Authentication**: Secure login system with password hashing
- **Role-Based Access Control**: Different permissions for staff and admin users
- **Contact Management**: Add, view, and delete contact records
- **Admin Management**: Administrators can create and manage other admin accounts
- **Form Validation**: Comprehensive input validation with helpful error messages
- **Sticky Forms**: Form values are preserved when validation errors occur (no more re-typing everything!)
- **Responsive Design**: Clean, modern interface built with Bootstrap 5

## Tech Stack

- **PHP** - Server-side logic and routing
- **MySQL** - Database for storing contacts and user accounts
- **PDO** - Secure database interactions with prepared statements
- **Bootstrap 5** - Frontend styling and responsive layout
- **Sessions** - User authentication and state management

## Project Structure

```
├── classes/          # Core classes (database, validation, forms)
├── controllers/      # Form processing and business logic
├── includes/         # Security and navigation utilities
├── routes/           # Routing logic
├── sql/              # Database schema
├── views/            # HTML templates
└── index.php         # Application entry point
```

## Getting Started

### Prerequisites

- PHP 7.4 or higher
- MySQL database
- Web server (Apache/Nginx) or PHP built-in server

### Installation

1. Clone the repository:
   ```bash
   git clone [repository-url]
   cd Assigment12
   ```

2. Set up your database:
   - Create a MySQL database
   - Import the schema from `sql/modTable.sql`
   - Update database credentials in `classes/Db_conn.php`

3. Configure database connection:
   Edit `classes/Db_conn.php` with your database credentials:
   ```php
   $dbHost = 'localhost';
   $dbName = 'your_database_name';
   $dbUsr = 'your_username';
   $dbPass = 'your_password';
   ```

4. Start the server:
   ```bash
   php -S localhost:8000
   ```

5. Open your browser and navigate to:
   ```
   http://localhost:8000
   ```

## How It Works

The application uses a simple routing system based on query parameters. When you visit `index.php?page=addContact`, the router checks your permissions and loads the appropriate view. Forms are processed through controllers that validate input, interact with the database, and provide feedback to users.

### User Roles

- **Staff**: Can add and delete contacts
- **Admin**: Can do everything staff can do, plus manage admin accounts

### Security Features

- Passwords are hashed using PHP's `password_hash()` function
- SQL injection protection through PDO prepared statements
- Session-based authentication
- Role-based page access control
- Input validation and sanitization

## Usage

1. **Login**: Start by logging in with your admin credentials
2. **Add Contacts**: Fill out the contact form with required information
3. **Manage Contacts**: View and delete contacts from the delete page
4. **Manage Admins** (Admin only): Create new admin/staff accounts or remove existing ones

## Notes

- The application uses "sticky forms" - if you make a validation error, your input is preserved so you don't have to start over
- All database operations use prepared statements to prevent SQL injection
- The navigation menu automatically adjusts based on your user role
- Email addresses must be unique for admin accounts

## Contributing

Feel free to submit issues or pull requests if you'd like to improve the project!

## License

This project was created as an assignment. Use it as a reference or starting point for your own projects.

