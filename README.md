# Task Manager - Full Stack Application

A full-stack task management application built with Spring Boot (Java) backend and React (Vite) frontend.

## 🚀 Features

- Create, read, update, and delete tasks
- Mark tasks as complete/incomplete
- RESTful API architecture
- Modern React UI with Vite
- CORS enabled for frontend-backend communication

## 📋 Tech Stack

### Backend
- **Java 17**
- **Spring Boot 4.0.1**
- **Maven** - Dependency management
- **Spring Web** - REST API
- **Lombok** - Code generation
- **Spring DevTools** - Hot reload

### Frontend
- **React 18**
- **Vite** - Build tool and dev server
- **Axios** - HTTP client
- **Modern CSS** - Styling

## 📁 Project Structure

```
FullStackApp/
├── backend/
│   └── taskmanager/          # Spring Boot application
│       ├── src/
│       │   └── main/
│       │       └── java/
│       │           └── com/example/taskmanager/
│       │               ├── TaskmanagerApplication.java
│       │               ├── controller/
│       │               │   └── TaskController.java
│       │               ├── model/
│       │               │   └── Task.java
│       │               └── config/
│       │                   └── CorsConfig.java
│       └── pom.xml
└── frontend/
    └── task-manager-frontend/ # React Vite application
        ├── src/
        │   ├── App.jsx
        │   └── api/
        │       └── taskApi.js
        └── package.json
```

## 🛠️ Setup and Installation

### Prerequisites
- Java Development Kit (JDK) 17 or higher
- Node.js 16+ and npm
- Git

### Backend Setup

1. Navigate to the backend directory:
```bash
cd backend/taskmanager
```

2. Clean and build the project:
```bash
./mvnw clean install
```

3. Run the Spring Boot application:
```bash
./mvnw spring-boot:run
```

The backend API will be available at `http://localhost:8080`

### Frontend Setup

1. Navigate to the frontend directory:
```bash
cd frontend/task-manager-frontend
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

The frontend will be available at `http://localhost:5173` (or the port shown in terminal)

## 🔌 API Endpoints

Base URL: `http://localhost:8080/api/tasks`

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/tasks` | Get all tasks |
| GET | `/api/tasks/{id}` | Get task by ID |
| POST | `/api/tasks` | Create new task |
| PUT | `/api/tasks/{id}` | Update task |
| DELETE | `/api/tasks/{id}` | Delete task |
| PATCH | `/api/tasks/{id}/toggle` | Toggle task completion status |

### Example Request Body (POST/PUT)
```json
{
  "title": "Learn Spring Boot",
  "description": "Complete the Spring Boot tutorial",
  "completed": false
}
```

## 🚦 Running the Application

1. Start the backend server (runs on port 8080)
2. Start the frontend development server (runs on port 5173)
3. Open your browser and navigate to `http://localhost:5173`

## 🔧 Configuration

### CORS Configuration
CORS is configured in the backend to allow requests from `http://localhost:5173`. If you change the frontend port, update the CORS configuration in `CorsConfig.java`.

### API Base URL
The frontend API base URL is configured in `src/api/taskApi.js`. Update this if your backend runs on a different port.

## 📝 Development Notes

- The backend currently uses in-memory storage. Tasks will be lost when the server restarts.
- Spring DevTools is enabled for hot reload during development.
- Vite provides fast HMR (Hot Module Replacement) for the frontend.

## 🐛 Troubleshooting

### Java Version Error
If you encounter a Java version error, ensure your `JAVA_HOME` environment variable points to JDK 17 and the `java.version` property in `pom.xml` matches your installed JDK version.

### CORS Issues
If you encounter CORS errors, verify that:
- The backend CORS configuration includes your frontend URL
- Both servers are running
- You're accessing the frontend through the correct port

### 404 Errors
Ensure there are no trailing slashes in API endpoints and that both frontend and backend are running.

## 📄 License

This project is for educational purposes.

## 👤 Author

Sameesh

---

Happy Coding! 🎉
