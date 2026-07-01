# CyberArcade — Educational Cybersecurity Training Platform

CyberArcade is a web-based cybersecurity training platform designed to bridge the gap between theoretical cybersecurity education and hands-on practical experience. The platform provides structured courses, realistic lab environments, browser-based access, guided tasks, time-controlled hints, AI chatbot assistance, automated lab-solving demonstrations, and instructor-managed classes.

## Overview

CyberArcade helps cybersecurity learners practice real attack and defense scenarios in safe, isolated environments. Labs are deployed using Docker containers and accessed through the browser using Apache Guacamole. The system supports students, instructors, administrators, and AI-assisted learning workflows.

## Key Features

- Structured cybersecurity courses and lab modules
- Docker-based attacker and victim lab environments
- Browser-based terminal access using Apache Guacamole
- Time-controlled hint system to encourage independent problem-solving
- AI-powered chatbot for conceptual lab guidance
- Automated lab solver available after all hints are used
- Instructor class management using Class IDs
- Student progress tracking and achievement system
- Role-based access control for students, instructors, and administrators
- Secure authentication using JWT and password hashing
- PostgreSQL database with SQLAlchemy ORM

## Tech Stack

### Frontend
- React.js
- Vite
- JavaScript / HTML / CSS

### Backend
- FastAPI
- Python
- SQLAlchemy ORM
- Alembic
- JWT Authentication
- Argon2 Password Hashing

### Database
- PostgreSQL

### Lab Infrastructure
- Docker
- Docker Networking
- Kali Linux containers
- Ubuntu/Linux victim containers
- Apache Guacamole

### Security Controls
- Role-Based Access Control (RBAC)
- JWT authentication
- HttpOnly cookies
- Argon2 password hashing
- Rate limiting
- Docker network isolation
- Container resource limits
- Capability restrictions
- No-new-privileges Docker option
- SQL injection prevention through ORM parameterized queries

## System Architecture

CyberArcade follows a multi-layered architecture:

1. **Presentation Layer** — React.js frontend  
2. **Application Layer** — FastAPI backend  
3. **Database Layer** — PostgreSQL  
4. **Virtual Lab Layer** — Docker attacker and victim containers  
5. **Remote Access Layer** — Apache Guacamole  
6. **AI Assistance Layer** — Context-aware chatbot and AI Coach  

## Main Modules

- Authentication and authorization
- Course and module management
- Lab deployment and lifecycle management
- Docker container orchestration
- Apache Guacamole connection management
- Hint timing and usage tracking
- AI chatbot context assembly
- Automated lab solver
- Instructor class management
- Student progress tracking
- Reports and analytics

## Project Highlights

- Designed as a B.Sc. final year cybersecurity project.
- Supports browser-based cybersecurity labs without requiring local VM setup.
- Combines hands-on labs, adaptive hints, chatbot guidance, and controlled automation.
- Tested selected workflows including authentication, lab deployment, hint enforcement, auto-solver validation, and end-to-end lab interaction.

## Repository Structure

```text
backend/        FastAPI backend, database models, routes, services
frontend/       React.js frontend and UI components
docker/         Docker and lab infrastructure examples
docs/           Documentation, diagrams, screenshots
reports/        Project summaries and supporting reports
