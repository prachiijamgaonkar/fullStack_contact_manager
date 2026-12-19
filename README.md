# Contact Manager – Full Stack (Spring Boot + React)

A full-stack app to add, view, edit and delete contacts. It has a React frontend and a Spring Boot REST API backed by MySQL.

**Tech stack:** React 18 · React Router 6 · Axios · Bootstrap 5 · Java 21 · Spring Boot · Spring Data JPA · MySQL · Maven

## Features
- Contact list with view, add, edit and delete
- Client-side routing with React Router
- Loading spinner while data is fetched
- REST API with CORS enabled for the React app
- Optional `json-server` mock backend for working on the frontend alone

## Project structure
```
contact-manager-B/   # Spring Boot backend (controller, service, repository, entity)
contact-manager_F/   # React frontend
  ├── src/Component/Contacts/{list,add,edit,view}
  ├── src/Services/ContactServices.jsx   # Axios API calls
  └── Server/db.json                     # json-server mock data
```

## API
| Method | Endpoint | Description |
|---|---|---|
| GET | `/users` | List contacts |
| GET | `/user/{id}` | Get one contact |
| POST | `/users` | Add a contact |
| PUT | `/users/{id}` | Update a contact |
| DELETE | `/user/{id}` | Delete a contact |

## Run locally
Prerequisites: JDK 21, Node.js 18+ and MySQL.

**Backend**
```bash
cd contact-manager-B
# set your MySQL username/password in src/main/resources/application.properties
./mvnw spring-boot:run      # http://localhost:8081
```

**Frontend**
```bash
cd contact-manager_F
npm install
npm start                   # http://localhost:3000
```
