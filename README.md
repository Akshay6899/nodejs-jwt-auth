# Node.js JWT Authentication

A scalable authentication system built with **Node.js, Express, MongoDB, and JWT**.

## Features
- User registration with hashed passwords (bcryptjs)
- User login with JWT token generation
- Middleware to protect routes using JWT
- Scalable project structure
- Environment variable support with `.env`

## Tech Stack
- Node.js
- Express.js
- MongoDB (Mongoose)
- JWT
- bcryptjs

## Getting Started
### Clone the repo
```terminal
git clone https://github.com/YOUR_USERNAME/nodejs-jwt-auth.git
cd nodejs-jwt-auth
```

### Install dependencies
```terminal
npm install
```

### Setup environment
Create a `.env` file in the root with:
```
MONGO_URI=your_mongodb_connection
JWT_SECRET=your_secret
PORT=5000
```

### Run the server
```terminal
npm start
```

## API Endpoints
- `POST /api/auth/register` → Register user
- `POST /api/auth/login` → Login user and get token
- `GET /api/dashboard` → Access protected route (requires token)

## License
MIT
