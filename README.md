# Accelengine · Centralized Logs Module

Internship project at **Discovery Intech** (Tunis, June to August 2024).
I designed and built the **centralized logs module** of Accelengine, an internal ERP framework: operators can browse every server log file from the web UI and read it, without SSH access to the machines.

![Java](https://img.shields.io/badge/Java_11-Spring_Boot-6DB33F?logo=springboot&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-13-DD0031?logo=angular&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-12-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![SonarQube](https://img.shields.io/badge/SonarQube-quality-4E9BCD?logo=sonarqube&logoColor=white)

## The problem

Debugging the ERP meant connecting to servers and searching log folders by hand. Support teams needed one place to find and read logs safely.

## What I built

- **REST API (Spring Boot)** in `backend/accelengine-modules/module-logs`
  - `POST /listlogfiles` returns the log folders and files as a tree
  - `POST /getlogcontentbypath` returns the content of a selected file
  - Hexagonal architecture: `domain`, `port/in`, `usecase`, `adapter/api`, with a unit test for the use case
  - Module installer that registers the menus and translations (`logs_menus.csv`, `logs_translate.csv`)
- **Angular 13 UI** in `frontend/accelengine-modules/module-logs`
  - File explorer with a tree view of log folders, filtering, and a log viewer
  - Lazy-loaded module with its own routing

## Architecture

```
Angular (nginx)  ──HTTP──>  Spring Boot API  ──>  log files on the server
     :4500                      :8088
                                  │
                                  └──> PostgreSQL 12 (application data)
```

## Run it locally

```bash
docker compose up --build
# Front-end: http://localhost:4500
# API:       http://localhost:8088
```

The stack is defined in `docker-compose.yml` (PostgreSQL, Spring Boot back-end, Angular front-end served by nginx). Code quality settings are in `sonar-project.properties`.

## Tech stack

Java 11 · Spring Boot · Gradle · Angular 13 · TypeScript · PostgreSQL · Docker · Docker Compose · nginx · SonarQube

---

**Ala Daas**, Cloud & DevOps Engineer · [LinkedIn](https://www.linkedin.com/in/ala-daas-915b48254/) · ala.daas@esprit.tn
