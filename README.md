# Task Manager — Backend

REST API for the [task-manager-react](https://github.com/pasanghilp-art/task-manager-react) app. It provides authentication, personal task and expense storage, and AI-powered chat backed by MongoDB.

## Features
- JWT-based registration, login, guest sessions, and identity lookup
- User-scoped task CRUD
- Expense creation, listing, and deletion
- AI chat with context from the authenticated user's tasks and expenses
- MongoDB persistence with Mongoose
- CORS allowlist for local development and the deployed frontend

## Tech Stack
- Node.js
- Express 5
- MongoDB + Mongoose
- bcrypt and JSON Web Tokens
- Google Gen AI
- dotenv
- cors

## Data Models

### Task
| Field | Type | Default |
|-------|------|---------|
| name | String | — |
| priority | String | — |
| done | Boolean | false |
| user | ObjectId | required |

### Expense
| Field | Type | Default |
|-------|------|---------|
| amount | Number | required |
| category | String | required |
| date | String | — |
| note | String | — |
| user | ObjectId | required |

### User
| Field | Type | Default |
|-------|------|---------|
| name | String | required |
| email | String | required and unique |
| password | String | required (bcrypt hash) |

## API Endpoints

### Authentication
| Method | Route | Description |
|--------|-------|-------------|
| POST | /api/register | Register a user |
| POST | /api/login | Login and receive a JWT |
| POST | /api/guest | Create a temporary guest JWT |
| GET | /api/me | Get the authenticated identity |

Registration and login bodies use `name`, `email`, and `password`, as appropriate. Protected endpoints accept `Authorization: Bearer <token>`.

### Tasks
| Method | Route | Description |
|--------|-------|-------------|
| GET | /tasks | Get the authenticated user's tasks |
| POST | /tasks | Create a task |
| PUT | /tasks/:id | Update a task owned by the authenticated user |
| DELETE | /tasks/:id | Delete a task owned by the authenticated user |

### Expenses
| Method | Route | Description |
|--------|-------|-------------|
| GET | /expenses | Get the authenticated user's expenses |
| POST | /expenses | Create an expense |
| DELETE | /expenses/:id | Delete an expense owned by the authenticated user |

### AI
| Method | Route | Description |
|--------|-------|-------------|
| POST | /ai/chat | Chat using the authenticated user's task and expense context |

Send an array of recent chat messages in the request body:

```json
{
  "messages": [
    { "role": "user", "content": "How much did I spend this month?" }
  ]
}
```

Guest users can authenticate but cannot create or save tasks or expenses.

## Running Locally

```bash
git clone https://github.com/pasanghilp-art/task-manager-backend.git
cd task-manager-backend
npm install
```

Create a `.env` file in the project root:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
GEMINI_API_KEY=your_google_gemini_api_key
GEMINI_MODELS=gemini-3.5-flash-lite,gemini-3.8-flash
PORT=3000
```

Then start the server:

```bash
npm start
```

The server listens on `PORT` or port `3000` by default.
