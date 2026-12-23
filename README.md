# CineVault
A full-stack movie discovery and personal watchlist app. Search the OMDb catalogue, open movie details, and save films with your own ratings and notes.
## Features
- Search movies through the OMDb API
- View movie details and open trailer links
- Create and manage a personal wishlist
- Add ratings and notes to saved movies
- Register and sign in with JWT-based authentication
## Stack
- **Frontend:** React, Vite, Axios, CSS
- **Backend:** Node.js, Express, Mongoose
- **Database:** MongoDB Atlas
- **Authentication:** JWT and bcrypt
## Run locally
1. Install Node.js and npm.
2. Clone the repository and inspect the package manifests in the root and `backend/` to identify the available scripts.
3. Install dependencies in the frontend and backend directories.
4. Configure the OMDb API key, MongoDB connection string, and JWT secret in the backend environment file. Keep real credentials out of Git.
5. Start the backend and frontend using the scripts defined in their `package.json` files.
The exact environment variable names and scripts are defined in the source and package manifests. Use your own API key and database when running the app.
