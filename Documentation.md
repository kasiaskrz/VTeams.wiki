# Project Overview
VTeams is a full-stack MERN (MongoDB, Express, React, Node.js) application designed to manage professional esports teams and their associated players. The system enables users to create, view, update, and delete team profiles, as well as manage individual players nested within each team. The project was developed to demonstrate an understanding of end-to-end web application development, covering frontend component architecture, backend API design, and structured data modelling in MongoDB.
The application incorporates several modern development practices, including component-based UI structure, RESTful routing conventions, state-driven React forms, and dynamic data retrieval from a backend server. Additionally, it highlights features commonly used in commercial applications, such as dynamic routing, reusable API instances, and controlled form components.

Purpose and Objectives
The primary purpose of this project is to showcase practical competency in building an interactive and scalable MERN-based system. The objectives include:
* Demonstrating full CRUD (Create, Read, Update, Delete) operations across both teams and nested player entities.

* Building a structured and maintainable project using widely adopted industry tools and patterns.

* Applying React hooks for data management, component rendering, and lifecycle behaviour.

* Designing a clear and intuitive user experience for interacting with teams and players.

* Implementing backend logic for data persistence using MongoDB and Mongoose.

##  Key Features

VTeams includes a number of features that contribute to its design quality and educational value:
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
The application is intended for users with an interest in esports and team-based competitive games. It provides a structured environment for exploring team compositions, player information, and signature agent selections. The system may be useful for fans who enjoy analysing team performance, roster composition, or player characteristics within the context of esports environments such as Valorant.