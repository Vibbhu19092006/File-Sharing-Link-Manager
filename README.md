# Internal File Sharing System

A complete Spring Boot web application for internal file sharing with secure link generation, access control, and comprehensive tracking.

## Features

- **User Management**: Registration, authentication, and role-based access (User/Admin)
- **File Upload**: Secure file upload with size limits and local storage
- **Share Links**: Generate secure, time-limited, and download-limited share links
- **Access Control**: Link expiration and maximum download limits
- **Download Tracking**: Complete audit trail of all file downloads
- **Admin Panel**: Comprehensive system overview and management
- **Responsive UI**: Modern Bootstrap-based interface

## Tech Stack

- **Backend**: Spring Boot 3.2.0, Spring Web, Spring Data JPA, Spring Security
- **Database**: MySQL 8.0
- **Frontend**: Thymeleaf, Bootstrap 5, Font Awesome
- **Build Tool**: Maven
- **Additional**: Lombok for boilerplate reduction

## Prerequisites

- Java 17 or higher
- Maven 3.6+
- MySQL 8.0+

## Database Setup

1. Create MySQL database:
```sql
CREATE DATABASE internalshare;
```

2. Update database credentials in `src/main/resources/application.properties` if needed:
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/internalshare
spring.datasource.username=root
spring.datasource.password=root@1234
```

## Running the Application

1. Clone or download the project
2. Navigate to the project directory
3. Run the application:
```bash
mvn spring-boot:run
```

4. Access the application at: http://localhost:8080

## Default Setup

- The application will automatically create database tables on first run
- Register your first user through the registration page
- Set the role to "ADMIN" for administrative access

## API Endpoints

### User Management
- `POST /api/users` - Register new user
- `GET /api/users` - View all users (admin only)

### File Operations
- `POST /api/files` - Upload a new file
- `GET /api/files` - View all uploaded files
- `GET /api/files/{id}` - Get file details
- `DELETE /api/files/{id}` - Delete a file
- `GET /api/files/user/{userId}` - View files by user

### Share Links
- `POST /api/links` - Generate a shareable link
- `GET /api/links/{token}` - Download file via link token
- `DELETE /api/links/{id}` - Revoke a link

### Download History
- `GET /api/downloads` - View download history

## Web Pages

- `/login` - User login
- `/register` - User registration
- `/dashboard` - Main dashboard
- `/upload` - File upload page
- `/files` - File management
- `/history` - Download history
- `/admin` - Admin panel (admin only)

## Security Features

- Password encryption using BCrypt
- Role-based access control
- Secure file storage
- Link token validation
- Session management
- CSRF protection disabled for API endpoints

## File Storage

Files are stored locally in the `uploads/` directory within the project root. The system generates unique filenames to prevent conflicts.

## Configuration

Key configuration options in `application.properties`:

```properties
# File upload limits
spring.servlet.multipart.max-file-size=50MB
spring.servlet.multipart.max-request-size=50MB

# File storage location
file.upload-dir=uploads

# Database auto-creation
spring.jpa.hibernate.ddl-auto=update
```

## Project Structure

```
src/
├── main/
│   ├── java/com/filesharing/
│   │   ├── controller/          # Web and API controllers
│   │   ├── service/             # Business logic services
│   │   ├── repository/          # Data access repositories
│   │   ├── model/               # JPA entities
│   │   ├── config/              # Configuration classes
│   │   └── FileSharingApplication.java
│   └── resources/
│       ├── templates/           # Thymeleaf templates
│       ├── static/              # CSS, JS, images
│       └── application.properties
└── uploads/                     # File storage directory
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is licensed under the MIT License.