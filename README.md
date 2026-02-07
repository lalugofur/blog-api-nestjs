# Blog API - NestJS REST API

REST API application built with NestJS, TypeScript, PostgreSQL, and JWT Authentication.

## Features

- ✅ User Management (CRUD)
- ✅ Posts Management (CRUD)
- ✅ JWT Authentication
- ✅ PostgreSQL Database
- ✅ E2E Testing
- ✅ Input Validation
- ✅ Repository Pattern

## Architecture Pattern

### Repository Pattern + Service Layer

This project follows the **Repository Pattern** combined with a **Service Layer architecture**. Here's why:

#### Why Repository Pattern?

1. **Separation of Concerns**: Business logic (in services) is separated from data access logic (in repositories/TypeORM)
2. **Testability**: Easy to mock repositories for unit testing
3. **Maintainability**: Database queries are centralized and can be modified without affecting business logic
4. **Flexibility**: Easy to switch ORMs or databases in the future

#### Architecture Layers:
```
┌─────────────────────────────────────┐
│         Controllers Layer           │  ← HTTP Request Handling
│  (users.controller, auth.controller)│
└─────────────────────────────────────┘
                  ↓
┌─────────────────────────────────────┐
│          Services Layer             │  ← Business Logic
│   (users.service, auth.service)     │
└─────────────────────────────────────┘
                  ↓
┌─────────────────────────────────────┐
│      Repository Layer (TypeORM)     │  ← Data Access
│        (User, Post entities)        │
└─────────────────────────────────────┘
                  ↓
┌─────────────────────────────────────┐
│          Database (PostgreSQL)      │
└─────────────────────────────────────┘
```

#### Benefits in This Project:

- **Controllers**: Handle HTTP requests, validation, and response formatting
- **Services**: Contain business logic (e.g., password hashing, authorization checks)
- **Repositories (TypeORM)**: Handle database operations
- **DTOs**: Ensure type safety and validation
- **Guards**: Protect routes with JWT authentication

This pattern makes the codebase:
- Easy to understand
- Simple to test
- Ready to scale
- Maintainable in the long run

## Prerequisites

- Node.js (v16+)
- PostgreSQL (v12+)
- npm or yarn

## Installation

1. Clone the repository:
```bash
git clone <your-repo-url>
cd blog-api
```

2. Install dependencies:
```bash
npm install
```

3. Setup PostgreSQL database:
```bash
createdb blog_api
createuser blog_user -P
# Enter password: blog_password
```

Or using psql:
```sql
CREATE DATABASE blog_api;
CREATE USER blog_user WITH PASSWORD 'blog_password';
GRANT ALL PRIVILEGES ON DATABASE blog_api TO blog_user;
```

4. Configure environment variables:
Create a `.env` file in the root directory:
```env
DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_USER=blog_user
DATABASE_PASSWORD=blog_password
DATABASE_NAME=blog_api

JWT_SECRET=your-super-secret-jwt-key
JWT_EXPIRATION=1d
```

5. Run the application:
```bash
npm run start:dev
```

The API will be available at `http://localhost:3000`

## API Endpoints

### Authentication
- `POST /auth/register` - Register new user
- `POST /auth/login` - Login user
- `GET /auth/profile` - Get current user profile (Protected)

### Users
- `GET /users` - Get all users (Protected)
- `GET /users/:id` - Get user by ID (Protected)
- `POST /users` - Create user (Protected)
- `PATCH /users/:id` - Update user (Protected)
- `DELETE /users/:id` - Delete user (Protected)

### Posts
- `GET /posts` - Get all posts (Protected)
- `GET /posts/:id` - Get post by ID (Protected)
- `GET /posts/my-posts` - Get current user's posts (Protected)
- `POST /posts` - Create post (Protected)
- `PATCH /posts/:id` - Update post (Protected)
- `DELETE /posts/:id` - Delete post (Protected)

## Testing

### E2E Tests
```bash
npm run test:e2e
```

### Unit Tests
```bash
npm run test
```

### Test Coverage
```bash
npm run test:cov
```

## API Usage Examples

### Register User
```bash
curl -X POST http://localhost:3000/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "name": "John Doe",
    "password": "password123"
  }'
```

### Login
```bash
curl -X POST http://localhost:3000/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "password123"
  }'
```

Response:
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "...",
    "email": "user@example.com",
    "name": "John Doe"
  }
}
```

### Get Profile (Protected)
```bash
curl -X GET http://localhost:3000/auth/profile \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

### Create Post (Protected)
```bash
curl -X POST http://localhost:3000/posts \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -d '{
    "title": "My First Post",
    "content": "This is the content of my post",
    "published": true
  }'
```

### Get All Posts (Protected)
```bash
curl -X GET http://localhost:3000/posts \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

## Project Structure
```
src/
├── auth/
│   ├── dto/
│   │   ├── login.dto.ts
│   │   └── register.dto.ts
│   ├── guards/
│   │   └── jwt-auth.guard.ts
│   ├── strategies/
│   │   └── jwt.strategy.ts
│   ├── auth.controller.ts
│   ├── auth.service.ts
│   └── auth.module.ts
├── users/
│   ├── dto/
│   │   ├── create-user.dto.ts
│   │   └── update-user.dto.ts
│   ├── entities/
│   │   └── user.entity.ts
│   ├── users.controller.ts
│   ├── users.service.ts
│   └── users.module.ts
├── posts/
│   ├── dto/
│   │   ├── create-post.dto.ts
│   │   └── update-post.dto.ts
│   ├── entities/
│   │   └── post.entity.ts
│   ├── posts.controller.ts
│   ├── posts.service.ts
│   └── posts.module.ts
├── config/
│   └── database.config.ts
├── app.module.ts
└── main.ts
```

## Technologies Used

- **NestJS** - Progressive Node.js framework
- **TypeScript** - Type-safe JavaScript
- **TypeORM** - ORM for TypeScript
- **PostgreSQL** - Relational database
- **Passport JWT** - Authentication strategy
- **class-validator** - Validation decorators
- **bcryptjs** - Password hashing

## Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| DATABASE_HOST | PostgreSQL host | localhost |
| DATABASE_PORT | PostgreSQL port | 5432 |
| DATABASE_USER | Database user | blog_user |
| DATABASE_PASSWORD | Database password | blog_password |
| DATABASE_NAME | Database name | blog_api |
| JWT_SECRET | Secret key for JWT | (required) |
| JWT_EXPIRATION | Token expiration time | 1d |

## License

MIT

## Author

Lalu Abdul Gofururrohiem