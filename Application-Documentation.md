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

##  Key Features

VTeams includes several features:
Nested CRUD operations: Each team can have multiple players, and both teams and players can be created, edited, and deleted. Players are stored inside their team as subdocuments in MongoDB.

* When users type championships or signature agents as comma-separated text, the app converts it into arrays for storage, and back into text when editing.
* All API requests use a single axios configuration so the frontend stays clean and consistent.
*  React Router handles navigation between pages using IDs, allowing users to open specific teams and players directly.
* When editing a team or player, the form automatically loads the existing data using useEffect, making updates simple and intuitive.
* The API follows REST conventions, with clear routes for creating, reading, updating, and deleting data.
* The UI is broken into small components, making the code easy to understand, reuse, and maintain.

## Technology Stack

_**Frontend**_
* React
* React Router
* Axios
* Vite 
* CSS
* Font Awesome icons

_**Backend**_

* Node.js
* Express.js
* Mongoose / MongoDB
* CORS middleware

## Target Audience
The application is intended for users with an interest in esports and team-based competitive games. It provides an organised platform for viewing team compositions, exploring player information, and checking signature agent selections. The system may be useful for fans who enjoy analysing roster composition in a team, player characteristics, and esports team structures in the game Valorant.