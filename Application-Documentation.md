# Project Overview
## VTeams

is a full-stack MERN (MongoDB, Express, React, Node.js) application designed to manage esports teams and their associated players. The system enables users to create, view, update, and delete team profiles, as well as manage individual players within each team. The project was developed to demonstrate an understanding of end-to-end web application development, covering frontend component architecture, backend API design, and structured data modelling in MongoDB.
The application offers a structured and intuitive interface that allows users to browse teams, view detailed team and player information, and modify data through form components. Axios is used to handle communication between the React frontend and the Express backend, ensuring data retrieval and updates throughout the system.



## Purpose and Objectives
The primary purpose of this project is to showcase practical competency in building an interactive and scalable MERN-based system. The objectives include:
* Implementing full CRUD functionality for teams and nested player entities.
* Applying React for data management and component rendering.
* Designing user-friendly forms and interfaces for managing esports data.
* Implementing backend logic for data persistence using MongoDB and Mongoose.


## System Architecture

The application is built using three main parts: the frontend, the backend, and the database. Each part has its own job, and together they make the whole system work smoothly.

### **Frontend (Client) – React**

This is the part users interact with. Its responsibilities include:

* Rendering all pages and layouts in the browser.
* Handling navigation between pages using React Router.
* Managing form input and page data using React hooks like useState and useEffect.
* Sending requests to the backend using Axios.
* Displaying teams, player details, and edit forms based on dynamic routes (e.g. /teams/:id).

### **Backend (Server) – Express & Node.js**

The backend handles everything behind the scenes. It is responsible for:

* Providing API endpoints for all CRUD operations (teams and players).
* Receiving requests from the frontend and sending back the correct data.
* Validating and processing the incoming data before saving it.
* Communicating with the MongoDB database using Mongoose.

### **Database – MongoDB**

* MongoDB stores all the persistent data the app needs:
* Keeps all teams and their player information in collections.
* Uses a Team schema where each team contains an array of embedded player objects.

The database ensures that all information remains saved even after the app is closed or restarted.


## Project Structure

### **Backend**

* backend/server.js — Express server entry point
* backend/models/Team.js — Mongoose schema
* backend/routes/teamRoutes.js — API routes
* backend/.env — Environment variables

### **Frontend**

* frontend/src/components/ — All React components
* frontend/src/App.jsx — App routes
* frontend/src/main.jsx — React entry point
* frontend/src/axiosConfig.js — Axios instance
* frontend/index.html — Root HTML
* vite.config.js — Vite config


##  Key Features

VTeams includes several features:
Nested CRUD operations: Each team can have multiple players, and both teams and players can be created, edited, and deleted. Players are stored inside their team as subdocuments in MongoDB.

* When users type championships or signature agents as comma-separated text, the app converts it into arrays for storage, and back into text when editing.
* All API requests use a single axios configuration so the frontend stays clean and consistent.
* React Router handles navigation between pages using IDs, allowing users to open specific teams and players directly.
* When editing a team or player, the form automatically loads the existing data using useEffect, making updates simple and intuitive.
* The API follows REST conventions, with clear routes for creating, reading, updating, and deleting data.
* The UI is broken into small components, making the code easy to understand, reuse, and maintain.

## Backend Documentation
The backend of VTeams is built with Express (Node.js) and MongoDB, and it provides all the API routes that the frontend uses. The backend handles creating, reading, updating, and deleting both teams and players.

### **Server (server.js)**

* Starts the Express server
* Connects to MongoDB using Mongoose
* Enables CORS and JSON middleware
* Loads the team routes from teamRoutes.js

This file is basically the entry point for the backend.

### **Data Model (Team.js)**
The backend uses one main model called Team.
Players are stored inside the team document as an array of subdocuments.

**Each team includes:**

* teamName
* region
* logoUrl
* championships (array)
* players (array of objects)

**Each player includes:**
* name
* age
* signatureAgentsPlayed (array)

This structure works well because players always belong to a specific team.

### **API Routes (teamRoutes.js)**

All backend routes follow REST conventions:

**Team Routes**

* GET /teams — get all teams
* GET /teams/:id — get one team
* POST /teams — create a team
* PUT /teams/:id — update a team
* DELETE /teams/:id — delete a team

**Player Routes (nested)**
* POST /teams/:teamId/players — add a player
* PUT /teams/:teamId/players/:playerId — edit a player
* DELETE /teams/:teamId/players/:playerId — delete a player
* These routes let the frontend manage players inside their team.

The frontend sends an Axios request → Express receives it → Mongoose reads or updates MongoDB → a JSON response is returned.

## Target Audience
The application is intended for users with an interest in esports and team-based competitive games. It provides an organised platform for viewing team compositions, exploring player information, and checking signature agent selections. The system may be useful for fans who enjoy analysing roster composition in a team, player characteristics, and esports team structures in the game Valorant.

