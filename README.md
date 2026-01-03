# Respect CFW - Backend API
by icon 
user d0_30
𝐆𝐡𝐨𝐬𝐭 𝐜𝐨𝐦𝐦𝐮𝐧𝐢𝐭𝐲
The backend API for the Respect CFW community platform, built with Node.js, Express, and MongoDB. This service handles authentication, content management (Streamers, Rules), and system settings.

## 🚀 Features

*   **Authentication**: Secure JWT-based auth with role-based access control (Admin/User).
*   **Content Management**: CRUD APIs for Streamers and Rules.
*   **System Settings**: Centralized configuration for site-wide settings.
*   **Security**: Implements Helmet, CORS, Rate Limiting, and Input Validation (Joi).
*   **Performance**: Gzip/Brotli compression for API responses and static assets.
*   **File Handling**: Secure image uploads for streamer profiles.
*   **Logging**: Request logging with Morgan.

## 🛠️ Tech Stack

*   **Runtime**: Node.js
*   **Framework**: Express.js
*   **Database**: MongoDB (Mongoose ODM)
*   **Validation**: Joi
*   **Auth**: JSON Web Tokens (JWT) & Bcrypt

## 📦 Installation

1.  **Clone the repository** (if not already done).
2.  **Navigate to the server directory**:
    ```bash
    cd server
    ```
3.  **Install dependencies**:
    ```bash
    bun install
    # or
    npm install
    ```

## ⚙️ Configuration

Create a `.env` file in the root of the `server` directory based on `.env.example`.

**Required Variables:**
```env
PORT=4000
NODE_ENV=development
MONGO_DATABASE_URL=mongodb://localhost:27017/respect-cfw
JWT_SECRET=your_jwt_secret_key
JWT_EXPIRE=30d
CLIENT_URL=http://localhost:3000
```

## 🏃‍♂️ Running the Server

### Development Mode
Runs the server with `nodemon` for hot-reloading.
```bash
bun run dev
# or
npm run dev
```

### Production Mode
Starts the server in production mode.
```bash
bun start
# or
npm start
```

## 🔌 API Endpoints

### Authentication
*   `POST /api/auth/login` - Admin login
*   `GET /api/auth/me` - Get current user info

### Streamers
*   `GET /api/streamers` - Get active streamers (Public)
*   `GET /api/streamers/admin/all` - Get all streamers (Admin)
*   `POST /api/streamers` - Add new streamer (Admin)
*   `PUT /api/streamers/:id` - Update streamer (Admin)
*   `DELETE /api/streamers/:id` - Remove streamer (Admin)

𝐆𝐡𝐨𝐬𝐭 𝐜𝐨𝐦𝐦𝐮𝐧𝐢𝐭𝐲

### Rules
*   `GET /api/rules` - Get active rules (Public)
*   `GET /api/rules/admin/all` - Get all rules (Admin)
*   `POST /api/rules` - Add new rule (Admin)
*   `PUT /api/rules/:id` - Update rule (Admin)
*   `DELETE /api/rules/:id` - Remove rule (Admin)

### System Settings
*   `GET /api/settings` - Get site settings (Public)
*   `PUT /api/settings` - Update settings (Admin)

## 📂 Project Structure

```
src/
├── common/         # Shared utilities & middleware
├── config/         # DB & Env config
├── controllers/    # Request handlers
├── middleware/     # Custom middleware
├── models/         # Mongoose models
├── routes/         # Route definitions
└── services/       # Business logic
```
https://discord.gg/gvrHAyDesm

https://discord.gg/gs1