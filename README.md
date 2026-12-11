# Todo Application

A simple full-stack task management application with a React frontend and Node.js backend.

## Overview

This project implements a Todo application where users can:
- **View** a list of tasks
- **Add** new tasks via a form
- **Delete** tasks they no longer need

The application follows a client-server architecture with containerized deployment.

## Architecture

### Frontend (React)
- Built with React 17 using Create React App
- Communicates with the backend via REST API using Axios
- Features a simple UI for adding and deleting tasks
- Runs on port 3000 (default) and proxies API calls to `http://localhost:4000`

### Backend (Node.js/Express)
- REST API server running on port 4000
- In-memory task storage (tasks object)
- Exposes three endpoints:
  - `GET /tasks` - Retrieve all tasks
  - `POST /tasks` - Create a new task
  - `DELETE /tasks/:id` - Delete a task by ID
- Serves static frontend build files

### DevOps & Deployment
- **Dockerized**: Backend has a Dockerfile for containerization
- **CI/CD**: Jenkins pipeline automates building, testing, and deployment
- **Security**: Includes OWASP dependency scanning and Trivy vulnerability scanning
- **Registry**: Docker image pushed to a container registry

## Project Structure

```
todo-app/
├── backend/           # Node.js Express API
│   ├── Dockerfile     # Container definition
│   ├── index.js     # Main server file
│   └── package.json  # Dependencies (express)
├── frontend/          # React application
│   ├── src/          # Source code
│   ├── package.json  # Dependencies (react, axios, etc.)
│   └── public/       # Static assets
├── Jenkinsfile       # CI/CD pipeline configuration
├── .gitignore        # git ignore rules
├── LICENSE           # MIT license
└── .gitattributes  # Git attributes
```

## Getting Started

### Prerequisites
- Docker (for containerized deployment)
- Node.js and npm (for local development)
- Jenkins (for CI/CD pipeline)

### Local Development

**Backend:**
```bash
cd backend
npm install
node index.js
# API runs on http://localhost:4000
```

**Frontend:**
```bash
cd frontend
npm install
npm start
# UI runs on http://localhost:3000
```

### Docker Deployment

The application can be containerized using the provided Dockerfile:

```bash
docker build -t todoapp:latest -f backend/Dockerfile .
docker run -d --name to-do-app -p 4000:4000 todoapp:latest
```

## CI/CD Pipeline (Jenkins)

The Jenkinsfile defines a complete CI/CD pipeline:

1. **Git Checkout**: Retrieves source code from GitHub
2. **Sonar Analysis**: Code quality and security analysis via SonarQube
3. **OWASP Dependency Check**: Scans for known vulnerabilities
4. **Docker Build**: Builds the Docker image
5. **Docker Push**: Pushes image to container registry
6. **Trivy Scanning**: Container vulnerability scanning
7. **Deploy**: Runs the container

## License

MIT License - see LICENSE file for details
