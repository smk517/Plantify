\# Plantify 🌱



Plantify is a plant management application that helps users organize and monitor their plants. Users can create an account, manage their personal plant collection, update plant information, and track plant health and watering schedules.



\## Features



\- User registration and login

\- Secure password hashing

\- JWT-based authentication

\- Add and view plants

\- Update plant information and health status

\- Delete plants

\- Manage watering schedules

\- User-specific plant records

\- MySQL database integration



\## Technology Stack



\### Frontend

\- React Native

\- Expo

\- React

\- JavaScript



\### Backend

\- Node.js

\- Express.js

\- MySQL

\- mysql2

\- JWT (JSON Web Tokens)

\- bcryptjs



\## Project Structure



```text

Plantify/

│

├── backend/

│   ├── config/

│   ├── middleware/

│   ├── routes/

│   ├── server.js

│   └── package.json

│

├── frontend/

│   ├── assets/

│   ├── App.js

│   ├── app.json

│   └── package.json

│

├── .gitignore

├── README.md

├── PROMPT\_LOG.md

└── DEPLOYMENT.mdDatabase



Database name: plantify\_db



The database contains two main tables:

users

Stores user account information.

\- id

\- name

\- email

\- password\_hash

\- created\_at

\- updated\_at

plants

Stores plant information associated with users.

\- id

\- user\_id

\- name

\- species

\- category

\- health

\- watering\_schedule

\- is\_watered\_today

\- last\_watered

\- image\_url

\- created\_at

\- updated\_at

Relationship: One user can have multiple plants (One-to-Many).

API Endpoints

Authentication

Method	Endpoint	Description

POST	/api/auth/register	Register a new user

POST	/api/auth/login	Login and receive JWT token



Plant Management

Method	Endpoint	Description

GET	/api/plants	Get logged-in user's plants

POST	/api/plants	Add a new plant

PUT	/api/plants/:id	Update a plant

DELETE	/api/plants/:id	Delete a plant



All plant management endpoints require authentication.

Installation and Setup

Prerequisites

\- Node.js and npm

\- MySQL Server

\- MySQL Workbench (optional)

\- Expo Go application on an Android or iOS device

1\. Clone the Repository

git clone https://github.com/smk517/Plantify.git

cd Plantify





2\. Configure the Database

1\. Open MySQL Workbench.

2\. Create a database named plantify\_db.

3\. Create the users and plants tables using the project database schema.

3\. Configure Backend Environment

Create a .env file inside the backend folder.



Add the following configuration using your own local database credentials:

PORT=5000

DB\_HOST=localhost

DB\_USER=your\_mysql\_username

DB\_PASSWORD=your\_mysql\_password

DB\_NAME=plantify\_db

DB\_PORT=3306

JWT\_SECRET=your\_secret\_key





Never upload your actual .env file or credentials to GitHub.

4\. Install and Run Backend

cd backend

npm install

node server.js





The backend runs on port 5000 by default.

5\. Install and Run Frontend

Open another terminal:

cd frontend

npm install

npm start





Expo will display a QR code. Scan it using Expo Go.



Important: For mobile testing, update the API base URL in frontend/App.js to your computer's current local network IP address. The phone and computer should be connected to the same Wi-Fi network.

Security

\- Passwords are hashed using bcryptjs.

\- JWT tokens are used for authentication.

\- Protected routes require a valid authentication token.

\- Plant records are queried using the authenticated user's ID.

\- Parameterized SQL queries are used for database operations.

\- Environment variables are used for sensitive configuration.

Development and Testing

The backend was tested locally for:

\- Server startup

\- HTTP response from the root endpoint

\- MySQL database connectivity

\- Authentication middleware responses

\- Plant API operations and input validation

Project Status

Plantify has been configured and tested in a local development environment using Expo, Node.js, Express, and MySQL.



Cloud production deployment is not included in the current setup.

License

This project was developed for academic purposes.

