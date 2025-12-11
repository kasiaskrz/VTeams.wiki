# Project Overview
VTeams is a full-stack MERN (MongoDB, Express, React, Node.js) application designed to manage esports teams and their associated players. The system enables users to create, view, update, and delete team profiles, as well as manage individual players within each team. The project was developed to demonstrate an understanding of end-to-end web application development, covering frontend component architecture, backend API design, and structured data modelling in MongoDB.
The application offers a structured and intuitive interface that allows users to browse teams, view detailed team and player information, and modify data through form components. Axios is used to handle communication between the React frontend and the Express backend, ensuring data retrieval and updates throughout the system.

Purpose and Objectives
The primary purpose of this project is to showcase practical competency in building an interactive and scalable MERN-based system. The objectives include:
* Implementing full CRUD functionality for teams and nested player entities.

* Applying React for data management and component rendering.

* Designing user-friendly forms and interfaces for managing esports data.

* Implementing backend logic for data persistence using MongoDB and Mongoose.

##  Key Features

VTeams includes several features:
* Nested CRUD Operations: Each team contains a list of player profiles stored as subdocuments in MongoDB.
* Dynamic Data Transformation: The application converts comma-separated strings into arrays to store structured data, and vice versa when editing.
* Reusable Axios API Instance: All frontend API calls use a central axios configuration to ensure clean and maintainable request logic.
* Dynamic Routing: React Router is used to navigate between team lists, player details, and edit pages using URL parameters.
* Data Hydration for Editing: Forms pre-load existing values by fetching data inside useEffect, demonstrating asynchronous data handling.
* RESTful API Architecture: Routes follow consistent REST conventions for clarity and scalability.
* Component-Based Structure: The UI is divided into small, reusable components, improving readability and maintainability.

## Technology Stack

1. Frontend:
* React
* React Router
* Axios
* Vite 
* CSS
* Font Awesome icons

2. Backend:

* Node.js
* Express.js
* Mongoose / MongoDB
* CORS middleware

## Target Audience
The application is intended for users with an interest in esports and team-based competitive games. It provides an organised platform for viewing team compositions, exploring player information, and checking signature agent selections. The system may be useful for fans who enjoy analysing roster composition in a team, player characteristics, and esports team structures in the game Valorant.