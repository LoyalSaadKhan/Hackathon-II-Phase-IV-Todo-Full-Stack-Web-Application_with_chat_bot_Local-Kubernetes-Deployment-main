Hackathon II – Phase IV
Full-Stack Todo Web Application with AI Chatbot (Kubernetes Deployment)

A full-stack Todo web application built with Next.js and FastAPI, enhanced with an AI-powered chatbot for natural language task management.
In Phase IV, the application is fully containerized and deployed on Kubernetes using Minikube and Helm, demonstrating scalable and production-ready infrastructure.

🌟 Key Features
Core Application

Full-stack architecture with Next.js (frontend) and FastAPI (backend)

Secure JWT-based authentication

Complete CRUD operations for todo tasks

User isolation (users can only access their own data)

Responsive UI with Tailwind CSS and dark mode

AI Chatbot

Natural language task management using Google Gemini AI

Create, update, complete, and delete tasks via chat

Context-aware conversations with task understanding

Supports multiple command formats

Advanced & Security Features

MCP (Model Context Protocol) integration

Real-time task synchronization

Secure authentication using Better Auth

Input validation and role-based access control

🚢 Phase IV – Kubernetes Deployment

Kubernetes orchestration using Minikube

Helm charts for simplified deployment and upgrades

Separate frontend and backend services

Kubernetes Service Accounts and RBAC

Liveness & readiness probes

Horizontal scalability with replica management

Load balancing via Kubernetes Services

🏗️ Project Architecture
frontend/   → Next.js frontend
backend/    → FastAPI backend
charts/     → Helm charts for Kubernetes
src/        → AI agents and core logic
specs/      → Project documentation
history/    → Project evolution

🧰 Tech Stack

Frontend

Next.js 16+, React, TypeScript

Tailwind CSS

Backend

Python, FastAPI

SQLModel, Pydantic

Database

PostgreSQL (Neon compatible)

AI

Google Gemini (OpenAI-compatible API)

DevOps

Docker

Kubernetes (Minikube)

Helm

🚀 Local Development Setup
Prerequisites

Node.js 18+

Python 3.11+

Docker Desktop

PostgreSQL / Neon

Google Gemini API Key

Steps
git clone https://github.com/loyalsaadkhan/Hackathon-II-Phase-IV-Todo-Full-Stack-Web-Application_with_chat_bot.git
cd Hackathon-II-Phase-IV-Todo-Full-Stack-Web-Application_with_chat_bot


Backend

cd backend
pip install -r requirements.txt
uvicorn main:app --reload --port 8000


Frontend

cd frontend
npm install
npm run dev


Frontend: http://localhost:3000

Backend: http://localhost:8000

🐳 Docker Support
Build Images
docker build -t todo-backend:latest ./backend
docker build -t todo-frontend:latest ./frontend

Run Containers
docker run -p 8000:8000 todo-backend
docker run -p 3000:3000 todo-frontend

☸️ Kubernetes Deployment (Minikube)
Start Minikube
minikube start

Use Minikube Docker
@FOR /f "tokens=*" %i IN ('minikube docker-env --shell cmd') DO @%i

Deploy with Helm
helm upgrade --install todo ./charts/todo-app

Access Application
kubectl port-forward service/todo-todo-app-frontend 3000:3000
kubectl port-forward service/todo-todo-app-backend 8000:8000

🧪 Verification & Monitoring
kubectl get all
kubectl get pods
kubectl get services
kubectl logs -l app.kubernetes.io/component=backend
kubectl logs -l app.kubernetes.io/component=frontend

🤖 AI Chat Examples

“Add a task to buy groceries”

“Show my tasks”

“Mark buy groceries as completed”

“Delete meeting task”

🔐 Security Highlights

JWT authentication

Strict user-level authorization

Input validation & sanitization

Kubernetes RBAC and service accounts

Secure API communication

📈 Scaling
kubectl scale deployment todo-todo-app-frontend --replicas=3
kubectl scale deployment todo-todo-app-backend --replicas=2

📄 License

MIT License

🙏 Acknowledgments

Next.js & FastAPI

Google Gemini AI

Kubernetes & Helm

Spec-Driven Development approach