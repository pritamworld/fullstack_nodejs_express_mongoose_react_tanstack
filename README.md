# Full-Stack Node.js, Express, Mongoose, React, and TanStack

A full-stack books example built with Express and Mongoose on the backend and React, Material UI, TanStack Query, and TanStack Table on the frontend.

The application includes three UI examples:

- Basic book CRUD
- Filtering and pagination
- TanStack Table with filtering, sorting, and pagination

## Technology Stack

- Backend: Node.js 20, Express 5, Mongoose 8
- Frontend: React 19, Create React App, Material UI, Axios
- Data: TanStack Query and TanStack Table
- Database: MongoDB 7
- MongoDB administration: Mongo Express
- Containerization: Docker Compose

## Prerequisites

Choose one setup method:

- Docker setup: Docker Engine and Docker Compose
- Local setup: Node.js 20 or later and npm
- Local MongoDB setup: MongoDB running locally or a MongoDB connection string

## Quick Start with Docker

From the repository root:

```bash
docker compose up --build
```

Open:

- React application: http://localhost:3000
- Express API root: http://localhost:3001
- Mongo Express: http://localhost:8081

Stop the containers:

```bash
docker compose down
```

To also remove the persistent MongoDB volume:

```bash
docker compose down -v
```

### Docker Services

| Service | Container | Host port | Purpose |
| --- | --- | --- | --- |
| `backend` | `backend_app` | `3001` | Express REST API |
| `frontend` | `frontend_app` | `3000` | React application |
| `mongo` | `mongo_db` | `27017` | MongoDB database |
| `mongo-express` | `mongo_express` | `8081` | MongoDB web administration |

Docker Compose initializes MongoDB with the database name `week06_lab` through the backend connection string. MongoDB data is retained in the `mongo_data` Docker volume.

## Local Development

### 1. Start MongoDB

Start a local MongoDB instance on port `27017`, or provide a MongoDB connection string.

### 2. Configure the backend

In a terminal:

```bash
cd backend
npm install
```

Set the database connection and server port when starting the backend:

```bash
DB_CONNECTION_STRING="mongodb://127.0.0.1:27017/week06_lab" SERVER_PORT=3001 npm run dev
```

The backend listens on port `3001` by default.

### 3. Start the frontend

Open another terminal:

```bash
cd frontend
npm install
npm start
```

The frontend is available at http://localhost:3000.

The frontend API client uses `http://localhost:3001/api/v1` by default.

## API Routes

The API is served under `/api/v1`.

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/api/v1/books` | Fetch all books |
| `GET` | `/api/v1/books/page?_page=1&_limit=10&q=` | Fetch a page of books with optional title/author search |
| `GET` | `/api/v1/books/sort` | Fetch books sorted by title |
| `GET` | `/api/v1/book/:bookid` | Fetch a book by ID |
| `POST` | `/api/v1/books` | Create a book |
| `PUT` | `/api/v1/book/:bookid` | Update a book by ID |
| `DELETE` | `/api/v1/book/:bookid` | Delete a book by ID |

### Example Book

```json
{
  "title": "Clean Code",
  "author": "Robert C. Martin",
  "price": 35,
  "rating": 5
}
```

### Book Schema

- `title`: required, unique, lowercase, trimmed string with a maximum length of 200 characters
- `author`: string
- `price`: required number that cannot be negative
- `rating`: number with a default of `0`

## Useful Commands

### Backend

```bash
cd backend
npm start       # Run server.js with Node.js
npm run dev     # Run with nodemon
```

### Frontend

```bash
cd frontend
npm start       # Start the React development server
npm test        # Run tests in watch mode
npm run build   # Create an optimized production build
```

### Docker

```bash
docker compose up --build       # Build and start all services
docker compose ps               # Show service status
docker compose logs -f backend  # Follow backend logs
docker compose down             # Stop and remove containers/network
```

## Project Structure

```text
.
├── backend/
│   ├── models/
│   │   └── books.js
│   ├── routes/
│   │   └── books.js
│   ├── Dockerfile
│   ├── package.json
│   └── server.js
├── frontend/
│   ├── src/
│   │   ├── api/
│   │   ├── components/
│   │   └── queryoptions/
│   ├── Dockerfile
│   └── package.json
├── docker-compose.yml
└── README.md
```

## Troubleshooting

### MongoDB connection failures

Confirm the MongoDB container or local MongoDB process is running, then verify `DB_CONNECTION_STRING` and database connectivity.

For Docker Compose, the backend should use:

```text
mongodb://mongo:27017/week06_lab
```

For a local backend process, use:

```text
mongodb://127.0.0.1:27017/week06_lab
```

### Frontend cannot reach the backend

Confirm the backend is listening on port `3001` and that `frontend/src/api/book_api.js` points to the correct API URL.

### CORS errors

The backend currently allows requests from `http://localhost:3000`. Update the CORS origin in `backend/server.js` if the frontend runs at another address.

### Docker port conflicts

The Compose file uses ports `3000`, `3001`, `8081`, and `27017`. Stop the process using any conflicting port or update the host-side port mapping in `docker-compose.yml`.
