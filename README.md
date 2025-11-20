# Learni-Verse

Learni-Verse is a comprehensive e-learning platform built with Spring Boot, designed to facilitate online education through course management, user interactions, and integrated payment systems. It supports multiple user roles including students, tutors, and administrators, enabling a seamless learning experience with features like course enrollment, quizzes, video content, and more.

## Features

### User Management
- **Role-based Access Control**: Supports Student, Tutor, and Admin roles with Spring Security
- **User Authentication**: Secure login/signup with OAuth2 integration
- **Profile Management**: User profiles with avatars and sensitive information handling

### Course Management
- **Course Creation**: Tutors can create and manage courses with detailed descriptions
- **Course Categories**: Organize courses into categories for easy browsing
- **Course Images**: Upload and display course images
- **Pricing**: Flexible pricing for courses

### Learning Features
- **Video Content**: Upload and stream video lessons
- **Quizzes and Assessments**: Create and take quizzes with grading functionality
- **Units and Lessons**: Organize course content into structured units
- **Progress Tracking**: Track user progress through enrolled courses

### E-commerce Features
- **Shopping Cart**: Add courses to cart and manage selections
- **Wishlist**: Save courses for later
- **Payment Integration**: Secure payments via VNPay
- **Order History**: Track past purchases and enrollments

### Social Features
- **Reviews and Ratings**: Students can review and rate courses
- **Comments**: Interactive commenting system
- **Reports**: Report inappropriate content

### Administrative Features
- **Admin Dashboard**: Manage users, courses, and categories
- **Analytics**: Monitor platform usage and performance
- **Content Moderation**: Oversee reviews, comments, and reports

## Tech Stack

### Backend
- **Java 17**: Programming language
- **Spring Boot 3.x**: Framework for building the application
- **Spring Data JPA**: Data access layer with Hibernate
- **Spring Security**: Authentication and authorization
- **Spring Session**: Session management with JDBC/Redis
- **Spring Mail**: Email functionality
- **Spring Cache**: Caching with Redis
- **Spring Actuator**: Application monitoring

### Frontend
- **Thymeleaf**: Server-side templating engine
- **HTML5/CSS3**: Frontend markup and styling
- **JavaScript**: Client-side scripting

### Database
- **MySQL**: Primary database
- **Redis**: Caching and session storage

### Payment
- **VNPay**: Vietnamese payment gateway integration

### Build Tool
- **Maven**: Dependency management and build automation

## Prerequisites

Before running this application, make sure you have the following installed:

- **Java 17** or higher
- **Maven 3.6+**
- **MySQL 8.0+**
- **Redis** (optional, for caching)
- **Git** (for cloning the repository)

## Installation and Setup

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/leani-verse.git
cd leani-verse
```

### 2. Database Setup
Create a MySQL database named `midterm`:
```sql
CREATE DATABASE midterm;
```

Update the database credentials in `src/main/resources/application.properties` if needed:
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/midterm
spring.datasource.username=your_username
spring.datasource.password=your_password
```

### 3. Configure Upload Directories
Create the necessary directories for file uploads:
```bash
mkdir -p C:/SE2/video
mkdir -p public/courseImg
```

Update paths in `application.properties` if using different locations.

### 4. Build the Application
```bash
mvn clean install
```

### 5. Run the Application
```bash
mvn spring-boot:run
```

The application will start on `http://localhost:8080`.

### 6. Access the Application
- **Home Page**: http://localhost:8080
- **Admin Panel**: http://localhost:8080/admin (requires admin role)
- **Tutor Dashboard**: http://localhost:8080/tutor (requires tutor role)

## Configuration

### Application Properties
Key configuration options in `application.properties`:

- **Database**: MySQL connection settings
- **JPA/Hibernate**: DDL auto-update and dialect
- **Thymeleaf**: Template caching (disabled in dev)
- **File Upload**: Max file sizes and upload directories
- **Security**: OAuth2 client configurations

### Environment Variables
For production deployment, consider using environment variables for:
- Database credentials
- OAuth2 client secrets
- Upload directory paths
- Redis configuration

## Usage

### For Students
1. **Register/Login**: Create an account or log in
2. **Browse Courses**: Explore available courses by category
3. **Enroll**: Purchase and enroll in courses
4. **Learn**: Access video content and complete quizzes
5. **Track Progress**: Monitor learning progress
6. **Review**: Rate and review completed courses

### For Tutors
1. **Register as Tutor**: Apply for tutor role
2. **Create Courses**: Add new courses with content
3. **Manage Content**: Upload videos and create quizzes
4. **Monitor Students**: View enrolled students and progress
5. **Update Courses**: Modify course content and pricing

### For Administrators
1. **User Management**: Manage user accounts and roles
2. **Course Moderation**: Approve/reject courses
3. **Category Management**: Create and manage categories
4. **Analytics**: View platform statistics
5. **Content Moderation**: Handle reports and reviews

## API Endpoints

The application provides RESTful APIs for various operations:

- **Authentication**: `/login`, `/signup`
- **Courses**: `/courses`, `/courses/{id}`
- **Users**: `/users`, `/profile`
- **Payments**: `/payment/*`
- **Admin**: `/admin/*`

## Testing

Run the tests using Maven:
```bash
mvn test
```

## Deployment

### JAR File
Build a JAR file for deployment:
```bash
mvn clean package
java -jar target/leani-verse-0.0.1-SNAPSHOT.jar
```

### Docker (if configured)
```bash
docker build -t leaniverse .
docker run -p 8080:8080 leaniverse
```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Support

For support and questions:
- Create an issue in the GitHub repository
- Contact the development team

## Acknowledgments

- Spring Boot framework
- Thymeleaf templating
- MySQL database
- VNPay payment gateway
- All contributors and supporters
