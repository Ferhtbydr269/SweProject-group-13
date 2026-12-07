# Backend — Express + MongoDB REST API

> 🚧 Skeleton will be created in issue **"[Backend] Express + MongoDB project skeleton"** (owner: @FurkannCetin).

## Planned structure

```
backend/
├── src/
│   ├── config/        # db connection, env loading
│   ├── models/        # Mongoose schemas (User, Property, Favorite, Comment, Message, Report)
│   ├── routes/        # user, auth, property, agent, admin, message routes
│   ├── controllers/   # route handlers (business logic)
│   ├── middleware/    # auth (JWT), role check, validation, error handler, upload (multer)
│   ├── utils/
│   ├── app.js         # express app (exported for tests)
│   └── server.js      # entry point
├── tests/             # Jest + Supertest
├── uploads/           # uploaded images (git-ignored)
├── .env.example
└── package.json
```

## Planned stack
Express.js · Mongoose · jsonwebtoken · bcryptjs · multer · express-validator · cors · dotenv · nodemon · Jest · Supertest · mongodb-memory-server
