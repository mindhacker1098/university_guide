# University Guide: Campus Portal

A web portal that brings together everything a student needs on campus: an **alumni directory**, **study materials**, **teachers**, **meetings and events**, a **Q&A chatbot** and a **360° virtual campus tour**.

Team project built at Centurion University of Technology and Management (2022–2023).

## Features

| Feature | What it does |
|---|---|
| Login | Students sign in before using the portal |
| Alumni directory | Browse alumni and add new entries (name, batch year) |
| Study materials | Add materials by subject, subject code and category, and upload or download the PDFs |
| Teachers | View faculty information |
| Events | Create events with an image, date, place and description; list upcoming events by date |
| Meetings + chatbot | Meeting page with a chat box that sends questions to a Q&A chatbot service |
| Virtual tour | "Virtual Tour" button that opens a 360° campus tour built with Concept3D |

## Architecture

```
React frontend (frontend/)
   │  REST (axios / fetch)
   ├──► alumni-service  (Spring Boot, port 9999) ──► MySQL database "almuni"
   ├──► events-service  (Spring Boot, port 8080) ──► MySQL database "img"
   └──► chatbot service (port 5000, /ask/<question>; not included in this repo)
```

## Tech stack

- **Frontend:** React 18, React Router 6, Axios, Ant Design, Font Awesome, Bootstrap; deployed with Firebase Hosting
- **Backend:** Java 17, Spring Boot 2.7 (Spring Web, Spring Data JPA), Maven
- **Database:** MySQL

## Project structure

```
frontend/                  React app (src/components holds one component per page)
backend/alumni-service/    Spring Boot: login, alumni, study materials, file upload/download
backend/events-service/    Spring Boot: events (image, date, place, description) and media
```

## API overview

**alumni-service** (`localhost:9999`)

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/add` | Add an alumni profile |
| POST | `/addmaterial` | Add a study material entry |
| POST | `/upload` | Upload a file |
| GET | `/files`, `/files/{id}` | List / download files |
| GET | `/loginn` | Login check |

**events-service** (`localhost:8080`)

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/file` | Create an event (name, date, description, place, image) |
| GET | `/img` | All events, ordered by date |
| GET | `/damn?date=YYYY-MM-DD` | Upcoming events after a date |

## Running locally

**Requirements:** Node.js 16+, Java 17, Maven (or the included `mvnw`), MySQL 8.

1. **Databases.** Create two MySQL databases and set your MySQL username and password in each service's `src/main/resources/application.properties`:
   ```sql
   CREATE DATABASE almuni;
   CREATE DATABASE img;
   ```
   Tables are created automatically (`spring.jpa.hibernate.ddl-auto=update`).
2. **Backends.** In two terminals:
   ```bash
   cd backend/alumni-service && ./mvnw spring-boot:run   # port 9999
   cd backend/events-service && ./mvnw spring-boot:run   # port 8080
   ```
3. **Frontend.**
   ```bash
   cd frontend
   npm install
   npm start                                             # http://localhost:3000
   ```
