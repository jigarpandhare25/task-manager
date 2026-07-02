**TaskFlow - Task Management Application**



Project Overview



TaskFlow is a full-stack task management application that I built to improve my understanding of full-stack development using React, Node.js, Express, and PostgreSQL.

The application allows users to register, log in securely, create and manage tasks, organize teams, and monitor task progress through a simple dashboard. While building this project, I focused on writing clean, reusable code and separating the frontend and backend to make the application easier to maintain.



**Technology Stack**



* ***Frontend***
React
Vite
JavaScript (ES6)
CSS
Lucide React



* ***Backend***
Node.js
Express.js
JWT Authentication
bcrypt
* 

*Database*
PostgreSQL



* ***Tools***
Git \& GitHub
Render (Backend Deployment)
GitHub Pages (Frontend Deployment)
Postman



* ***Features***
Authentication
User registration
Secure login
JWT-based authentication
Password hashing with bcrypt
Protected API routes



* ***Task Management***
Create, update, and delete tasks
Assign tasks
Set due dates and priorities
Mark tasks as completed



* ***Team Management***
Create teams
View team members
Assign tasks to teams



* ***Dashboard***
Task statistics
Completed vs pending tasks
Overdue task tracking



* ***Code Quality***
Centralized API layer for frontend requests
Reusable React components
Shared response handling
Environment variable configuration
Organized project structure





**Project Structure
task-manager/
│
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── backend/
│   ├── routes/
│   ├── middleware/
│   ├── database/
│   ├── server.js
│   └── package.json
│
└── README.md**



***Getting Started***

1. 

**Clone the repository**
git clone https://github.com/jigarpandhare25/task\_manager.git
cd task-manager

2. Backend
cd backend
npm install

&#x20;  Create a .env file:

&#x20;  PORT=5000
DATABASE\_URL=your\_postgresql\_connection\_string
JWT\_SECRET=your\_secret\_key



3\. Start the backend:

&#x20;  npm start
-Frontend
cd frontend
npm install
npm run dev



\-The application will be available at:

http://localhost:5173



4. Database

Import the provided database.sql file into PostgreSQL and update the DATABASE\_URL in the backend .env file.



**What I Learned**

While building this project, I gained hands-on experience with:

Building REST APIs using Express
Connecting a React frontend with a backend
PostgreSQL database design and queries
JWT-based authentication
Managing application state in React
Organizing a full-stack project into reusable modules
Deploying frontend and backend separately using GitHub Pages and Render
Future Improvements

Some features I'd like to add in the future include:

Refresh token authentication
Search and filter functionality
Pagination for large task lists
Real-time notifications
File attachments
Activity history
Unit and integration tests
Docker support
CI/CD pipeline
Repository



GitHub: https://github.com/jigarpandhare25/task\_manager

**Author**

**Jigar Pandhare**

I'm currently building full-stack projects to strengthen my skills in React, Node.js, Express, PostgreSQL, and modern web development. I'm always looking for opportunities to learn, improve, and contribute to real-world software projects.

