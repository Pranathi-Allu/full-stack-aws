# Full-Stack Application Deployment using AWS, Docker & Jenkins

A simple containerized full-stack web application built to explore cloud deployment, Docker-based containerization, and CI/CD automation using Jenkins.

The application consists of a frontend served through Nginx and a Python Flask backend that exposes a REST API. Both components are packaged as separate Docker images and orchestrated using Docker Compose.

## Project Overview

The application displays student profile information by fetching data from a Flask REST API.

The project demonstrates how frontend and backend services can be containerized independently, connected through Docker networking, and integrated into a Jenkins CI/CD pipeline for automated image building and publishing.

## Architecture

```text
                 GitHub Repository
                        |
                        v
                  Jenkins Pipeline
                        |
                 Checkout Source Code
                        |
                        v
                Build Docker Images
                   /          \
                  /            \
             Frontend          Backend
              Image             Image
                |                 |
                +--------+--------+
                         |
                         v
                     Docker Hub
                         |
                         v
                   Docker Compose
                         |
               +---------+---------+
               |                   |
               v                   v
          Frontend              Backend
          Container             Container
          (Nginx)               (Flask)
               |                   |
               +--------+----------+
                        |
                        v
                  REST API Request
                        |
                        v
                 Student Details UI
```

## Tech Stack

| Category | Technologies |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Python, Flask |
| API | REST API, JSON |
| Web Server | Nginx |
| Containerization | Docker |
| Orchestration | Docker Compose |
| CI/CD | Jenkins |
| Image Registry | Docker Hub |
| Cloud | AWS |

## Project Structure

```text
full-stack-aws/
│
├── backend/
│   ├── app.py
│   ├── requirements.txt
│   └── Dockerfile
│
├── frontend/
│   ├── index.html
│   └── Dockerfile
│
├── docker-compose.yml
├── Jenkinsfile
└── README.md
```

## Application Features

- **Student Profile Interface:** Displays student information through a simple web interface.
- **REST API Integration:** Uses a Flask API to provide student details in JSON format.
- **Containerized Services:** Frontend and backend are packaged into separate Docker images.
- **Nginx Web Server:** Serves the static frontend application.
- **Docker Compose:** Runs and connects multiple containers using a shared bridge network.
- **Automated CI/CD Pipeline:** Uses Jenkins to automate source code checkout, Docker image building, and publishing to Docker Hub.

## REST API

The Flask backend exposes the following endpoint:

| Method | Endpoint | Description |
|---|---|---|
| GET | `/student-details` | Returns student information in JSON format |

Example API response:

```json
{
    "name": "Allu Pranathi",
    "roll_number": "2023BCD0065"
}
```

## Docker Configuration

The application uses separate Dockerfiles for its frontend and backend.

**Backend Dockerfile**
- Uses Python 3.11 Slim as the base image.
- Installs Python dependencies.
- Runs the Flask application on port 5000.

**Frontend Dockerfile**
- Uses Nginx Alpine as the base image.
- Copies the HTML application into the Nginx web root.
- Serves the frontend on port 80.

## Docker Compose

Docker Compose manages both application services.

- Backend container: Exposes port `5000`.
- Frontend container: Exposes port `80`.
- Both containers communicate through a shared Docker bridge network.

Start the application:

```bash
docker compose up -d
```

Stop the application:

```bash
docker compose down
```

## Jenkins CI/CD Pipeline

The project includes a declarative Jenkins pipeline defined in the `Jenkinsfile`.

The pipeline consists of the following stages:

1. **Checkout:** Retrieves the latest source code from the GitHub repository.
2. **Build Docker Images:** Builds separate Docker images for the frontend and backend.
3. **Push to Docker Hub:** Authenticates with Docker Hub using Jenkins credentials and pushes the generated images.
4. **Cleanup:** Logs out of Docker Hub after pipeline execution.

### Jenkins Prerequisites

- Jenkins installed and configured.
- Docker installed on the Jenkins agent.
- Docker Hub account.
- Jenkins credentials configured with the ID `dockerhub-credentials`.

## Running Locally

### Prerequisites

- Git
- Docker
- Docker Compose

### 1. Clone the repository

```bash
git clone https://github.com/Pranathi-Allu/full-stack-aws.git

cd full-stack-aws
```

### 2. Build Docker images

```bash
docker build -t allupranathi10/2023bcd0065_backend ./backend

docker build -t allupranathi10/2023bcd0065_frontend ./frontend
```

### 3. Start the containers

```bash
docker compose up -d
```

### 4. Access the application

Open the following URL in your browser:

```text
http://localhost
```

The frontend's API URL should be configured to point to the locally accessible backend (`http://localhost:5000/student-details`) when testing locally.

## Learning Outcomes

Through this project, I gained practical exposure to:

- Building and containerizing frontend and backend applications.
- Creating and integrating REST APIs using Flask.
- Understanding Docker images, containers, ports, and networking.
- Managing multiple services using Docker Compose.
- Creating declarative Jenkins pipelines.
- Automating Docker image builds and publishing through CI/CD.
- Understanding the workflow involved in deploying containerized applications in a cloud environment.

## Future Improvements

- Introduce environment variables for application configuration.
- Implement automated testing in the Jenkins pipeline.
- Add deployment automation to AWS EC2.
- Configure HTTPS using a reverse proxy.
- Introduce monitoring and logging for application services.

## Repository

[GitHub – Full-Stack AWS Project](https://github.com/Pranathi-Allu/full-stack-aws)
