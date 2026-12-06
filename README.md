# CodeMentorAI – AI-Powered Code Review Platform

An AI-powered student coding and skill management platform built using ASP.NET Core Web API, C#, SQL Server, HTML, CSS, JavaScript, and Google Gemini API.

CodeMentorAI helps students submit programming code, receive AI-assisted code reviews, track their technical skills, and monitor their learning progress through a centralized dashboard.

## 🚀 Project Overview

CodeMentorAI is a full-stack web application designed to support students in improving their programming skills through AI-assisted code analysis and performance tracking.

The application combines a secure backend API, database management, and AI-powered code review capabilities to provide a centralized platform for student development.

## ✨ Key Features

### 1. Authentication and Authorization
- Secure user authentication.
- JWT-based authentication.
- Token-based authorization for protected APIs.
- Authenticated access to student features.

### 2. AI-Powered Code Review
- Integration with Google Gemini API.
- AI-assisted source code analysis.
- Automated code review functionality.
- Programming feedback and improvement suggestions.

### 3. Student Dashboard
- Personalized student dashboard.
- Student performance information.
- Centralized access to student features.

### 4. Student Skills Management
- Student technical skill management.
- Skill-related information retrieval.
- Student skill tracking.

### 5. Analytics
- Student performance analytics.
- Dashboard-based progress information.
- Centralized analytics API.

### 6. Code Submissions
- Student code submission management.
- Submission-related API operations.
- Review management.

### 7. API Testing
- Swagger API documentation.
- xUnit unit testing.
- Backend API testing.

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | ASP.NET Core Web API |
| Programming Language | C# |
| Framework | .NET 10 |
| Database | Microsoft SQL Server |
| Database Access | Entity Framework Core |
| Authentication | JWT |
| AI Integration | Google Gemini API |
| API Documentation | Swagger / OpenAPI |
| Testing Framework | xUnit |
| Version Control | Git and GitHub |
| Development Environment | Visual Studio |

## 🏗️ System Architecture

The application follows a layered architecture.

```text
             STUDENT
                |
                v
       HTML / CSS / JavaScript
                |
                v
       ASP.NET Core Web API
                |
       +--------+---------+
       |        |         |
       v        v         v
    Auth     Dashboard  Analytics
       |        |         |
       +--------+---------+
                |
                v
          Application
             Services
                |
       +--------+---------+
       |                  |
       v                  v
  SQL Server         Gemini API
       |                  |
       v                  v
 Student Data       AI Code Review
 Submissions        Feedback
 Reviews
 Skills
```

## 📂 Main Backend Components

The backend is organized into the following functional areas:

| Component | Responsibility |
|---|---|
| Controllers | Handle incoming API requests |
| Models | Define application data models |
| DTOs | Transfer data between API layers |
| Data | Database context and configuration |
| Services | Business logic and AI integration |
| Tests | Unit testing and validation |

Important application components include:

- Authentication and JWT token generation
- DashboardController
- AnalyticsController
- StudentSkillsController
- SubmissionsController
- CodeReviewController
- GeminiCodeReviewService
- AppDbContext

## 🔐 Security

CodeMentorAI implements security features including:

- JWT bearer authentication.
- Authorization for protected endpoints.
- Secure configuration of API credentials.
- Separation of application configuration from source code.
- Protected student-related API operations.

**Important:** Never upload API keys, passwords, JWT signing keys, or database credentials to a public GitHub repository.

## ⚙️ Installation and Setup

### Prerequisites

Install the following software:

1. Visual Studio 2022 or compatible IDE with .NET 10 support.
2. .NET 10 SDK.
3. Microsoft SQL Server or SQL Server LocalDB.
4. Git.
5. Google Gemini API key.

### Step 1: Clone the Repository

```bash
git clone https://github.com/gamewithdata11/codementorAI-server.git
```

### Step 2: Open the Project

Navigate to the project directory:

```bash
cd codementorAI-server
```

Open the backend solution or project in Visual Studio.

### Step 3: Restore Dependencies

From the backend project directory, execute:

```bash
dotnet restore
```

### Step 4: Configure the Database

Configure your SQL Server connection string in the application's development configuration.

Example format:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "YOUR_SQL_SERVER_CONNECTION_STRING"
  }
}
```

Replace the example with your actual connection string and verify that its key matches the application's DbContext registration.

### Step 5: Configure JWT Authentication

Configure the following settings securely:

```text
Jwt:Key
Jwt:Issuer
Jwt:Audience
Jwt:ExpiryMinutes
```

Use development secrets instead of committing sensitive values.

### Step 6: Configure Google Gemini API

Configure the Gemini API credentials:

```text
Gemini:ApiKey
Gemini:Model
```

Add your actual API key and configured model name using .NET User Secrets or environment variables.

Do not publish your credentials.

### Step 7: Apply Database Migrations

If migrations are available, execute:

```bash
dotnet ef database update
```

Ensure the Entity Framework Core tools are installed and the correct startup and database projects are selected.

### Step 8: Run the Application

```bash
dotnet run
```

The API will display its local address in the terminal.

Open the Swagger URL displayed by the application to explore the available APIs.

## 🧪 Testing

The project uses xUnit for automated testing.

Run the test suite using:

```bash
dotnet test
```

The tests help validate application functionality and backend components.

## 🔄 GitHub Workflow

The project uses Git for version control and GitHub for source code hosting.

Basic Git commands:

```bash
git add .
git commit -m "Update project"
git push origin main
```

Feature development can be managed using separate Git branches and pull requests.

## 🔮 Future Enhancements

Potential future improvements include:

- Advanced AI code quality analysis.
- Support for additional programming languages.
- Detailed student performance reports.
- Enhanced analytics and visualization.
- Role-based administration features.
- Automated CI/CD using GitHub Actions.
- Cloud deployment and production hosting.

These are planned enhancements, not necessarily current features.

## 🎯 Project Objective

The main objective of CodeMentorAI is to combine artificial intelligence with student skill management to support programming education, code improvement, and performance monitoring.

## 👨‍💻 Developer

**Gaurav Singh**

B.Tech – Computer Science and Engineering

GitHub: https://github.com/gamewithdata11

## 📄 License

No open-source license has been selected for this project yet.

---

**CodeMentorAI – Learn, Code, Review, and Improve with AI.**
