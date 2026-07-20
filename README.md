# 💼 Job Portal - Job Service

The Job Service is responsible for managing companies, job postings, and job applications within the **Job Portal** application. It provides APIs for recruiters to create and manage companies and jobs, while allowing applicants to browse opportunities and track application updates. The service also communicates with other microservices through Kafka and integrates with PostgreSQL and the Utils Service.

---

## ✨ Features

- 🏢 Company Management
- 💼 Job Creation & Management
- ✏️ Update Job Details
- 🗑️ Delete Companies
- 📋 View All Active Jobs
- 🔍 Get Job & Company Details
- 📨 Manage Job Applications
- 🔄 Application Status Updates
- ☁️ Company Logo Upload through Utils Service
- 📨 Kafka Producer Integration
- 🗄️ PostgreSQL Database Integration
- 🔐 JWT Protected Recruiter Routes
- 🐳 Dockerized Deployment
- 📝 Centralized Error Handling
- 📂 TypeScript Support

---

## 🏗️ Architecture

```text
                    Client
                       │
                       ▼
               Job Service (Express)
                       │
        ┌──────────────┼──────────────┐
        │              │              │
        ▼              ▼              ▼
 PostgreSQL      Auth Service      Kafka
        │                             │
        ▼                             ▼
 Utils Service              Other Microservices
 (Company Logo Upload)
```

The Job Service manages companies, job postings, and application workflows. Protected operations require authentication from the Auth Service, company assets are uploaded through the Utils Service, and important events are published to Kafka for communication with other services.

---

# 🛠️ Tech Stack

| Category | Technologies |
|----------|--------------|
| Runtime | Node.js |
| Language | TypeScript |
| Framework | Express.js |
| Database | PostgreSQL |
| Authentication | JWT |
| Messaging | Kafka |
| HTTP Client | Axios |
| File Upload | Multer |
| Environment | dotenv |
| Deployment | Docker |

---

# 📁 Project Structure

```text
job-service/
│
├── src/
│   ├── controllers/
│   ├── middleware/
│   ├── routes/
│   ├── templates/
│   ├── utils/
│   ├── app.ts
│   ├── index.ts
│   └── producer.ts
│
├── Dockerfile
├── package.json
├── tsconfig.json
└── README.md
```

---

# 🌐 API Endpoints

| Method | Endpoint | Description |
|---------|----------|-------------|
| POST | `/company/new` | Create a new company |
| DELETE | `/company/:companyId` | Delete a company |
| GET | `/company/all` | Get all companies |
| GET | `/company/:id` | Get company details |
| POST | `/new` | Create a new job |
| PUT | `/:jobId` | Update a job |
| GET | `/all` | Get all active jobs |
| GET | `/:jobId` | Get job details |
| GET | `/application/:jobId` | Get applications for a job |
| PUT | `/application/update/:id` | Update application status |

---

# 🔑 Authentication

Protected recruiter routes require a valid **JWT Access Token** issued by the **Auth Service**.

Authentication middleware validates incoming tokens before allowing company, job, and application management operations.

---

# 📨 Kafka Integration

This service acts as a Kafka producer to communicate job-related events with other microservices.

Typical events include:

- Application Status Updates
- Candidate Notifications

---

# ☁️ Company Logo Upload

Instead of directly storing media files, the Job Service delegates company logo uploads to the **Utils Service**.

Benefits:

- Centralized file management
- Independent scaling
- Reduced service complexity
- Better separation of concerns

---

# 🐳 Docker

The project is fully containerized using Docker, enabling consistent deployments across different environments.

The Docker image packages the application along with all required dependencies for production-ready execution.

---

# 📦 Dependencies

Some of the primary packages used include:

- Express
- PostgreSQL
- JWT
- KafkaJS
- Axios
- Multer
- dotenv
- DataURI
- TypeScript

---

# 🛡️ Error Handling

The service includes centralized error handling for:

- Unauthorized requests
- Invalid company or job data
- File upload failures
- Missing resources
- Validation errors
- Database exceptions
- Internal server errors

---

# 🔗 Related Microservices

| Service | Description |
|----------|-------------|
| Auth Service | Handles authentication and JWT generation |
| User Service | Manages user profiles and job applications |
| Payment Service | Processes subscriptions and payments |
| Utils Service | File uploads and utility operations |