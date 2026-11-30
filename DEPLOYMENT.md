\# Plantify - Deployment and Maintenance Guide



\## 1. Introduction



This document explains how to configure, run, test, and maintain the Plantify application.



Plantify uses a React Native and Expo frontend, a Node.js and Express backend, and a MySQL database.



\*\*Deployment status:\*\* The project has been configured and tested in a local development environment. Cloud hosting and production deployment have not yet been performed.



\## 2. System Requirements



The tested development environment includes:



| Component | Version / Requirement |

|---|---|

| Node.js | 24.13.1 |

| npm | 11.8.0 |

| MySQL Server | 8.0.44 |

| Frontend | React Native with Expo |

| Backend | Node.js and Express |

| Mobile testing | Expo Go |

| Code management | Git and GitHub |



\## 3. Database Configuration



1\. Install and start MySQL Server.

2\. Open MySQL Workbench.

3\. Create a database named `plantify\_db`.

4\. Create the required `users` and `plants` tables using the project database schema.

5\. Configure the backend database credentials in the backend `.env` file.



The database contains:



\- `users`: Stores user account information.

\- `plants`: Stores plant records associated with users.



The relationship between the tables is one-to-many.



\## 4. Backend Deployment (Local)



\### Step 1: Open the Backend Directory



```bash

cd backend

Step 2: Install Dependencies

npm install





Step 3: Configure Environment Variables

Create a .env file inside the backend directory.



Required configuration:

PORT=5000

DB\_HOST=localhost

DB\_USER=your\_mysql\_username

DB\_PASSWORD=your\_mysql\_password

DB\_NAME=plantify\_db

DB\_PORT=3306

JWT\_SECRET=your\_secret\_key





Replace the example values with your local configuration.



Security Note: Never upload the actual .env file, database password, or JWT secret to GitHub.

Step 4: Start the Backend Server

node server.js





Expected startup message:

Plantify server running on port 5000





Step 5: Verify Backend

Open a browser or terminal and visit:

http://localhost:5000/





Expected response:

Plantify Backend is Running!





To verify MySQL connectivity, visit:

http://localhost:5000/test-db





A successful response confirms that the backend can communicate with MySQL.

5\. Frontend Deployment (Local)

Step 1: Open a New Terminal

Keep the backend server running and open another terminal.

Step 2: Navigate to Frontend

cd frontend





Step 3: Install Dependencies

npm install





Step 4: Configure API Base URL

Open frontend/App.js and locate the API\_BASE\_URL variable.



Set it to your computer's current local network IP address:

const API\_BASE\_URL = 'http://YOUR\_COMPUTER\_LAN\_IP:5000';





Replace YOUR\_COMPUTER\_LAN\_IP with your actual computer IP address.



For mobile testing, the computer and mobile device should be connected to the same Wi-Fi network.

Step 5: Start Expo

npm start





Expo starts the development server and displays a QR code.

Step 6: Run on Mobile

1\. Install Expo Go on the mobile device.

2\. Connect the device to the same Wi-Fi network as the computer.

3\. Scan the QR code displayed in the terminal.

4\. Wait for Plantify to load.

6\. Maintenance Guidelines

Dependency Maintenance

Install project dependencies when setting up the application:

npm install





Review package updates before upgrading dependencies to avoid compatibility issues.

Backend Maintenance

\- Keep the backend .env file secure.

\- Monitor terminal output for server errors.

\- Verify MySQL connectivity when database operations fail.

\- Restart the backend server after configuration changes.

Database Maintenance

\- Back up the plantify\_db database regularly.

\- Verify that user and plant records are stored correctly.

\- Avoid manually modifying production data without a backup.

Frontend Maintenance

\- Keep the Expo and React Native dependencies compatible.

\- Verify the API base URL when changing networks.

\- Test application screens after frontend updates.

GitHub Maintenance

\- Commit meaningful changes regularly.

\- Use separate branches for new features and documentation.

\- Review pull requests before merging into the main branch.

\- Never commit passwords, tokens, or environment files.

7\. Troubleshooting

Problem	Possible Solution

Backend does not start	Check Node.js installation, dependencies, and environment variables.

MySQL connection fails	Verify MySQL is running and database credentials are correct.

API does not respond	Confirm the backend server is running on port 5000.

Mobile app cannot connect	Verify the API base URL and ensure both devices use the same Wi-Fi network.

Expo dependency errors	Run npm install inside the frontend directory.

Authentication fails	Check login credentials, JWT configuration, and token validity.



8\. Security Considerations

\- Passwords are hashed using bcryptjs.

\- JWT authentication protects plant management routes.

\- Parameterized SQL queries help prevent SQL injection.

\- Plant operations use the authenticated user's ID for ownership checks.

\- Environment variables protect sensitive configuration.

A separate cross-user access test should be performed before considering user-data isolation fully verified.

9\. Production Deployment Considerations

Before deploying Plantify to a production environment:

1\. Choose a suitable cloud hosting provider for the backend.

2\. Configure a managed or hosted MySQL database.

3\. Set production environment variables securely.

4\. Update the frontend API base URL to the deployed backend HTTPS address.

5\. Configure appropriate network access and security settings.

6\. Test authentication, CRUD operations, and user-data isolation.

7\. Perform backups and monitor application errors.

These are recommended future deployment steps and have not been completed as part of the current local setup.

10\. Conclusion

Plantify has been configured and tested locally with a working backend server and MySQL database connection. This guide provides the setup, execution, verification, maintenance, and future production deployment instructions.

