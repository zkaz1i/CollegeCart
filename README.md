# CollegeCart
### A Campus-Based Quick Commerce and Student Marketplace Platform

## About the Project

CollegeCart is a student-focused platform designed to simplify campus shopping by connecting students with nearby vendors and fellow students through a single application.

It provides a digital marketplace where students can purchase everyday essentials from campus vendors and buy or sell second-hand academic products, making campus shopping more convenient and accessible.

## Key Features

### Student
- User registration and secure login.
- Browse and search products from campus and nearby vendors.
- Add products to cart and place orders.
- View order history and track order status.
- Buy and sell second-hand academic products.

### Vendor
- Vendor registration with administrator approval.
- Add, update and manage product listings.
- Manage product availability.
- View and manage incoming orders.

### Administrator
- Manage student and vendor accounts.
- Approve or reject vendor registrations.
- Activate or deactivate user accounts.
- Monitor platform activities.

## Technologies Used

| Category | Technologies |
|---|---|
| Programming Language | Java 21 |
| Frontend | React.js, JavaScript |
| Styling | Tailwind CSS |
| Backend | Spring Boot |
| Security | Spring Security, JWT |
| Database | PostgreSQL |
| ORM | Spring Data JPA, Hibernate |
| Build Tool | Maven |
| API Testing | Postman |
| Version Control | Git, GitHub |

## System Architecture

CollegeCart follows a three-tier client-server architecture:

1. **Presentation Layer:** React.js provides the user interface for students, vendors and administrators.
2. **Application Layer:** Spring Boot handles business logic, REST APIs, authentication and authorization.
3. **Data Layer:** PostgreSQL stores application data, including users, vendor profiles, products and orders.

## Authentication and Security

- JWT-based authentication for secure user access.
- Role-based access control for Student, Vendor and Admin roles.
- BCrypt password hashing.
- Vendor registration approval workflow.
- Protected API endpoints using Spring Security.

## Project Structure

```text
CollegeCart/
│
├── backend/
│   └── Spring Boot application
│
├── frontend/
│   └── React application
│
├── docs/
│   └── Project documentation
│
└── README.md
```

## Getting Started

### Prerequisites

- Java 21
- Node.js and npm
- PostgreSQL
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/barmawararuba-lab/CollegeCart.git
cd CollegeCart
```

### 2. Configure the Backend

Create a PostgreSQL database named `collegecart`.

Configure the required environment variables:

- `DB_PASSWORD`
- `JWT_SECRET`
- `ADMIN_EMAIL`
- `ADMIN_PASSWORD`
- `ADMIN_FULL_NAME`

Use your own local database credentials and a secure JWT secret. Do not commit passwords or secrets to GitHub.

### 3. Run the Backend

```bash
cd backend
./mvnw spring-boot:run
```

On Windows PowerShell, use:

```powershell
.\mvnw.cmd spring-boot:run
```

### 4. Run the Frontend

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Open the local URL displayed by Vite in your browser.

## Team Project

CollegeCart is developed as a collaborative academic project, with responsibilities divided across backend development, marketplace and order management, student interface, and vendor/admin interface.

## 🎯 Project Objective

To create a centralized campus-focused digital marketplace that makes everyday shopping and student-to-student trading more convenient through a unified platform.
