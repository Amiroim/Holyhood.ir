# Holyhood.ir Backend

Backend API for **Holyhood.ir**, built with Node.js, Express.js, and MySQL/MariaDB.

This project provides authentication, user management, OTP verification, administrative operations, and Minecraft server integration through a centralized REST API.

---

## Tech Stack

- **Runtime:** Node.js
- **Framework:** Express.js
- **Database:** MySQL / MariaDB
- **Database Driver:** mysql2
- **Authentication:** JSON Web Tokens (JWT)
- **Password Hashing:** Argon2
- **Validation:** Zod
- **Security:** Helmet, CORS, API Key Authentication
- **Logging:** Winston
- **Email:** SMTP
- **SMS:** SMS Provider API

---

## Project Structure

```text
src/
├── app.js
├── server.js
│
├── config/
│   ├── cors.js
│   ├── database.js
│   ├── env.js
│   └── logger.js
│
├── database/
│   ├── migrate.js
│   └── migrations/
│       ├── 001_create_otp.js
│       ├── 002_create_logins.js
│       └── 003_create_users.js
│
├── logs/
│
├── middleware/
│   ├── apiKey.js
│   ├── authenticate.js
│   ├── authorize.js
│   ├── errorHandler.js
│   ├── index.js
│   ├── notFound.js
│   ├── rateLimiter.js
│   └── validate.js
│
├── modules/
│   ├── admins/
│   │   ├── admins.controller.js
│   │   ├── admins.repository.js
│   │   ├── admins.routes.js
│   │   ├── admins.service.js
│   │   └── admins.validation.js
│   │
│   ├── auth/
│   │   ├── auth.controller.js
│   │   ├── auth.routes.js
│   │   └── auth.validation.js
│   │
│   ├── minecraft/
│   │   ├── minecraft.controller.js
│   │   ├── minecraft.routes.js
│   │   └── minecraft.service.js
│   │
│   ├── otp/
│   │   ├── otp.controller.js
│   │   ├── otp.routes.js
│   │   └── otp.validation.js
│   │
│   └── users/
│       ├── users.controller.js
│       ├── users.repository.js
│       ├── users.routes.js
│       ├── users.service.js
│       └── users.validation.js
│
├── routes/
│   └── index.js
│
├── services/
│   ├── auth.service.js
│   ├── email.service.js
│   ├── index.js
│   ├── login.service.js
│   ├── otp.service.js
│   ├── sms.service.js
│   └── user.service.js
│
└── utils/
    ├── ApiError.js
    ├── asyncHandler.js
    ├── crypto.js
    ├── date.js
    ├── generate.js
    ├── index.js
    └── response.js
```

---

## Architecture

The backend uses a modular architecture.

Each module is responsible for a specific feature and separates its responsibilities into different files:

| Layer | Responsibility |
|---|---|
| Routes | Define API endpoints |
| Controller | Handle HTTP requests and responses |
| Service | Implement business logic |
| Repository | Handle database queries |
| Validation | Validate incoming data |
| Middleware | Handle authentication, authorization, and request processing |

Shared services, utilities, and middleware are located outside individual modules.

---

## Modules

### 1. Authentication (`modules/auth`)

Handles user authentication and account access.

Features include:

- Phone number authentication
- OTP-based verification
- Email verification
- User registration
- Login
- Password reset
- Username availability checks
- JWT-based authentication

### 2. Users (`modules/users`)

Handles user profile and account management.

### 3. Admins (`modules/admins`)

Provides administrative operations and user management.

### 4. OTP (`modules/otp`)

Handles OTP validation and verification workflows.

Supported delivery services:

- SMS
- Email

### 5. Minecraft (`modules/minecraft`)

Provides API integration between the backend and the Minecraft server plugin.

Features:

- Check whether a Minecraft username exists
- Check account access restrictions
- Authenticate Minecraft players
- Validate player UUID
- Record player login events
- Record player logout events

Minecraft plugin requests use a dedicated API key through the `X-API-Key` HTTP header.

---

## API Base URL

```text
http://localhost:3000/api/v1
```

### API Route Groups

| Route | Description |
|---|---|
| `/auth` | Authentication and account access |
| `/users` | User management |
| `/admins` | Administrative operations |
| `/otp` | OTP operations |
| `/plugin` | Minecraft plugin integration |

### Minecraft Plugin Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/plugin/checkUser` | Check player account |
| POST | `/plugin/login` | Authenticate Minecraft player |
| POST | `/plugin/logout` | Record player logout |

All Minecraft plugin endpoints require the `X-API-Key` header.

---

## Database

The backend uses MySQL/MariaDB with a shared connection pool.

Database configuration is managed in:

```text
src/config/database.js
```

### Database Migrations

Database migrations are stored in:

```text
src/database/migrations/
```

Current migrations:

| Migration | Description |
|---|---|
| `001_create_otp.js` | Creates OTP storage |
| `002_create_logins.js` | Creates login history |
| `003_create_users.js` | Creates users table |

Run database migrations:

```bash
npm run migrate
```

---

## Security

The project includes several security mechanisms:

- Argon2 password hashing
- JWT authentication
- Role-based authorization middleware
- Dedicated API key authentication for Minecraft
- Request validation using Zod
- CORS configuration
- Helmet security headers
- Rate limiting
- Centralized error handling
- HMAC-SHA256 hashing for phone number storage and lookup

### Phone Number Privacy

Phone numbers are stored as deterministic HMAC-SHA256 hashes instead of plaintext values.

The secret used for hashing is configured through:

```env
PHONE_HASH_SECRET=
```

**Important:** Keep this secret private and never change it without a migration plan. Losing or changing it can prevent the application from finding existing phone-number records.

---

## Environment Variables

Create a `.env` file in the project root.

Example configuration:

```env
# ==================================
# APPLICATION
# ==================================
NODE_ENV=
PORT=

APP_NAME="example.ir API"
APP_URL=https://api.example.ir
API_VERSION=v1


# ==================================
# MYSQL DATABASE
# ==================================
DB_HOST=
DB_PORT=

DB_USER=
DB_PASSWORD=
DB_NAME=

DB_CONNECTION_LIMIT=


# ==================================
# AUTHENTICATION
# ==================================

# Plugin Api-key
API_KEY=""

JWT_SECRET=""

JWT_ACCESS_EXPIRES_IN=
JWT_REFRESH_EXPIRES_IN=


# ==================================
# ENCRYPTION
# ==================================
PHONE_ENCRYPTION_KEY=""
PHONE_HASH_SECRET=""
PASSWORD_PEPPER=""


# ==================================
# EMAIL
# ==================================
SMTP_ENABLED=true

SMTP_HOST=mail.example.ir
SMTP_PORT=
SMTP_SECURE=false

SMTP_USER=noreply@example.ir
SMTP_PASSWORD=""
SMTP_FROM="example.ir <noreply@example.ir>"


# ==================================
# SMS
# ==================================
SMS_API_URL=https://api.example.ir
SMS_API_KEY=""
SMS_TEMPLATE_ID=
# SMS_TEMPLATE_ID=254149


# ==================================
# OTP
# ==================================
OTP_EXPIRY_SECONDS=
OTP_LENGTH=

OTP_MAX_ATTEMPTS=
OTP_RESEND_COOLDOWN=


# ==================================
# CORS
# ==================================
CORS_ORIGINS=https://example.ir,https://www.example.ir


# ==================================
# LOGGING
# ==================================
LOG_LEVEL=info


# ==================================
# REDIS
# ==================================
REDIS_ENABLED=false
REDIS_URL=redis://127.0.0.1:6379
```

Actual required variables and defaults are defined in:

```text
src/config/env.js
```

Do not commit `.env` files or expose their secrets publicly.

---

## Installation

Clone or download the project, then install dependencies:

```bash
npm install
```

Configure environment variables:

```bash
cp .env.example .env
```

Run database migrations:

```bash
npm run migrate
```

---

## Running the Application

### Development

```bash
npm run dev
```

### Production

```bash
npm start
```

The API runs on the configured port, defaulting to:

```text
http://localhost:3000
```

---

## Logging

Application logs are handled through the shared logger configuration:

```text
src/config/logger.js
```

Log files are stored in:

```text
src/logs/
```

Sensitive information such as passwords, OTP codes, API keys, and complete phone numbers must never be written to logs.

---

## Error Handling

The backend uses centralized error handling.

Shared error utilities:

```text
src/utils/ApiError.js
src/utils/asyncHandler.js
src/utils/response.js
```

Middleware:

```text
src/middleware/errorHandler.js
src/middleware/notFound.js
```

---

## License

Private project. All rights reserved.

**Holyhood.ir**
