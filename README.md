<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=soft&color=0:0F172A,50:1D4ED8,100:0891B2&height=180&section=header&text=College%20Election%20System&fontSize=38&fontColor=FFFFFF&animation=fadeIn&fontAlignY=45&desc=Digital%20Election%20Management%20Platform&descSize=18&descAlignY=75"/>

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

<p>
A full-stack digital election management platform designed to streamline
college elections through secure authentication, role-based access,
controlled voting, and election result tracking.
</p>

![GitHub Stars](https://img.shields.io/github/stars/Bharaths73/College_Election_Voting_System?style=flat-square&color=EAB308)
![GitHub Forks](https://img.shields.io/github/forks/Bharaths73/College_Election_Voting_System?style=flat-square&color=38BDF8)
![Repository Size](https://img.shields.io/github/repo-size/Bharaths73/College_Election_Voting_System?style=flat-square&color=8B5CF6)
![Last Commit](https://img.shields.io/github/last-commit/Bharaths73/College_Election_Voting_System?style=flat-square&color=22C55E)

</div>

---

## 📌 Overview

The **College Election Voting System** is a full-stack web application
that digitizes the traditional college election process.

The platform provides dedicated interfaces for administrators and
student voters, enabling efficient candidate management, voter
registration, election administration, voting, and result monitoring.

It uses role-based authorization and JWT-based authentication to
protect application resources and restrict access to authorized users.

---

## ✨ Features

### 🛡️ Admin Interface

- **Candidate Management** — Add, update, and remove election candidates.
- **Position Management** — Create and manage available election positions.
- **Election Control** — Start and stop the election process.
- **Voter Management** — Manage registered student voters.
- **Election Dashboard** — Monitor election activities through a dedicated dashboard.
- **Result Tracking** — View voting statistics and candidate-wise election results.

### 🎓 Student Interface

- **Student Registration** — Register and create a voter account.
- **Secure Authentication** — Access protected resources using JWT authentication.
- **Candidate Registration** — Register as a candidate for available election positions.
- **Candidate Discovery** — Browse candidates and election positions.
- **Digital Voting** — Cast votes through a dedicated voting interface.
- **Controlled Election Access** — Access the voting interface only when the election is active.

### 🔐 Security & Data Integrity

- JWT-based authentication.
- Role-based access control for administrators and voters.
- Protected REST API endpoints.
- Database-level uniqueness constraints to prevent duplicate voting.
- Relational database constraints for maintaining data integrity.

---

## 🛠️ Tech Stack

### Frontend

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Redux Toolkit](https://img.shields.io/badge/Redux_Toolkit-764ABC?style=for-the-badge&logo=redux&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-0891B2?style=for-the-badge&logo=tailwindcss&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)

### Backend

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white)
![Spring Data JPA](https://img.shields.io/badge/Spring_Data_JPA-6DB33F?style=for-the-badge&logo=spring&logoColor=white)
![Hibernate](https://img.shields.io/badge/Hibernate-59666C?style=for-the-badge&logo=hibernate&logoColor=white)
![REST APIs](https://img.shields.io/badge/REST_APIs-0284C7?style=for-the-badge)
![JWT](https://img.shields.io/badge/JWT-181717?style=for-the-badge&logo=jsonwebtokens&logoColor=white)

### Database & Development Tools

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

---

## 🏗️ System Architecture

The application follows a layered architecture that separates
presentation, security, business logic, and data persistence.

```mermaid
flowchart TD
    A["Admin"] --> C["React Frontend"]
    B["Student / Voter"] --> C

    C --> D["REST APIs"]
    D --> E["Spring Security & JWT"]
    E --> F["Controller Layer"]
    F --> G["Service Layer"]
    G --> H["Repository Layer"]
    H --> I["Spring Data JPA / Hibernate"]
    I --> J[("MySQL Database")]

    style C fill:#164E63,color:#FFFFFF
    style E fill:#166534,color:#FFFFFF
    style G fill:#1E40AF,color:#FFFFFF
    style J fill:#713F12,color:#FFFFFF
```

---

## 🗄️ Database Design

The database consists of entities responsible for managing
students, voters, profiles, candidates, election positions,
votes, OTP information, and election status.

```mermaid
erDiagram
    VOTERS o|--o| PROFILE : has
    VOTERS o|--o| VOTES : casts
    POSITIONS o|--o{ CANDIDATES : contains
    POSITIONS o|--o{ VOTES : receives
    CANDIDATES o|--o{ VOTES : receives

    VOTERS {
        int id PK
        string firstName
        string lastName
        string email UK
        string password
        string role
    }

    PROFILE {
        int id PK
        string registerNumber UK
        string department
        boolean isVoted
    }

    POSITIONS {
        int id PK
        string positionName
    }

    CANDIDATES {
        int id PK
        string registerNumber
        string firstname
        string lastName
        string department
        int position_id FK
    }

    VOTES {
        int id PK
        int voter_id FK,UK
        int candidate_id FK
        int position_id FK
    }

    STUDENTS {
        int id PK
        string registerNumber UK
        string department
        string email UK
    }

    OTP {
        int id PK
        string email
        string otp
        datetime createdAt
        datetime expiresAt
    }

    ELECTION_STATUS {
        int id PK
        boolean startOrStop
    }
```

---

## 📸 Screenshots

<div align="center">

<img width="100%" alt="Application Screenshot 1" src="https://github.com/user-attachments/assets/63bcb630-eb76-415d-8b41-07dbc23459b4"/>

<br/>

<img width="49%" alt="Application Screenshot 2" src="https://github.com/user-attachments/assets/15c0a8b4-784e-460c-82bf-95af6dca0b75"/>
<img width="49%" alt="Application Screenshot 3" src="https://github.com/user-attachments/assets/b5eda915-97e4-4c03-b06b-fe4f86a3aa8d"/>

<img width="49%" alt="Application Screenshot 4" src="https://github.com/user-attachments/assets/de2815db-5d37-4861-8387-b0c4463a7fa9"/>
<img width="49%" alt="Application Screenshot 5" src="https://github.com/user-attachments/assets/84f640d0-3a5b-40c2-960a-db1c6825fc18"/>

<img width="49%" alt="Application Screenshot 6" src="https://github.com/user-attachments/assets/e471a908-44e1-464e-82c8-a8873ee0d0e9"/>
<img width="49%" alt="Application Screenshot 7" src="https://github.com/user-attachments/assets/a0b3f3f6-55f8-4a67-b001-4c511191a5ef"/>

<img width="49%" alt="Application Screenshot 8" src="https://github.com/user-attachments/assets/e9022809-823c-47ab-90c1-5904353613ca"/>
<img width="49%" alt="Application Screenshot 9" src="https://github.com/user-attachments/assets/662c3876-1cb1-46e7-b696-a3caf5bee88b"/>

<img width="49%" alt="Application Screenshot 10" src="https://github.com/user-attachments/assets/ba28a4a4-40b8-4d2c-97f7-2cfbc90234d0"/>
<img width="49%" alt="Application Screenshot 11" src="https://github.com/user-attachments/assets/4dea0994-1e34-4e8b-9b57-ea00355ef035"/>

</div>

---

## 🚀 Getting Started

### Prerequisites

Ensure the following software is installed:

- Java JDK compatible with the project's Maven configuration
- Maven
- Node.js
- npm
- MySQL
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/Bharaths73/College_Election_Voting_System.git
cd College_Election_Voting_System
```

### 2. Configure the Database

Create a MySQL database.

```sql
CREATE DATABASE college_election_voting;
```

Configure the database connection in the backend's
`application.properties` file.

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/college_election_voting
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}
```

Set the required environment variables for database credentials,
JWT configuration, email services, and other external integrations
used by the application.

### 3. Initialize Student Data

Before using the application, populate the `students` table with eligible student records.

The system uses these pre-registered records to verify student eligibility during voter registration.

Each student record must contain:

- A unique registration number
- Department
- A unique email address

Start the backend once to initialize the database tables if automatic schema creation is enabled. Alternatively, create the schema manually before inserting student records.

Insert sample student records into the database:

```sql
USE college_election_voting;

INSERT INTO students (register_number, department, email)
VALUES
    ('REG001', 'MCA', 'student1@example.com'),
    ('REG002', 'MCA', 'student2@example.com'),
    ('REG003', 'BCA', 'student3@example.com'),
    ('REG004', 'Computer Science', 'student4@example.com'),
    ('REG005', 'Information Science', 'student5@example.com');
```

> [!IMPORTANT]
> Student records must exist in the database before students attempt
> to register as voters. Only eligible students with pre-registered
> information can participate in the election.
> 
### 4. Run the Backend

Navigate to the Spring Boot application directory.

```bash
cd college_election_voting
mvn clean install
mvn spring-boot:run
```

### 5. Run the Frontend

Open a separate terminal from the repository root.

```bash
cd frontend
npm install
npm run dev
```

Open the local application URL displayed in the terminal.

---

## 💡 Engineering Concepts

This project demonstrates the practical implementation of:

- Full-stack application development
- Layered application architecture
- RESTful API development
- JWT authentication and role-based authorization
- Relational database design
- JPA entity relationships and cascade operations
- Database-level uniqueness constraints
- Global state management using Redux Toolkit
- Conditional rendering and protected routes
- Responsive user interface development

---

## 👨‍💻 Author

<div align="center">

### Bharath S

**Full Stack Developer**

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Bharaths73)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/bharath-s-40a679215/)
[![Portfolio](https://img.shields.io/badge/Portfolio-2563EB?style=for-the-badge&logo=googlechrome&logoColor=white)](https://bharaths73.github.io/Portfolio/)

<br/>

⭐ If you find this project useful, consider giving it a star!

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:1D4ED8,100:0891B2&height=100&section=footer"/>

</div>
