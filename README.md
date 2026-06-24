# MERN Stack App Deployment on Azure

## Overview
This project is a MERN stack application (MongoDB, Express, React, Node.js) ready for deployment on Microsoft Azure using Local Git. MongoDB Atlas is used as the database.

## Project Structure
- `/server`: Node.js/Express backend
- `/client`: React frontend

## 1. MongoDB Atlas Setup
1. Go to https://www.mongodb.com/cloud/atlas and sign up/log in.
2. Create a new free cluster.
3. Add your IP address to the cluster’s access list.
4. Create a database user and password.
5. Get your connection string (replace `<password>` and `<dbname>`).
6. Copy the connection string to `/server/.env` as `MONGODB_URI`.

## 2. Local Development
```
cd server
npm install
cd ../client
npm install
npm run build
cd ../server
# Copy client/build to server if needed
npm start
```

## 3. Prepare for Azure Deployment
- Ensure your React app is built (`npm run build` in `/client`).
- The backend serves the frontend from `/client/build`.
- Use environment variables for sensitive data (see `.env.example`).

## 4. Deploy to Azure Web App (Local Git)
1. In Azure Portal, create a new Web App (Node.js runtime).
2. Go to Deployment Center, select Local Git, and copy the Git URL.
3. In your project root:
   ```
   git init
   git remote add azure <your-azure-git-url>
   git add .
   git commit -m "Initial Azure deploy"
   git push azure master
   ```
4. In Azure Portal, go to Configuration and set environment variables (e.g., `MONGODB_URI`).
5. Restart the Web App.

## 5. Test
- Visit the Azure-provided URL to test your deployed app.

---

## Notes
- For production, secure your environment variables and review Azure pricing.
- For more details, see Azure and MongoDB Atlas documentation.
