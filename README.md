# Campus Notice Board

A simple HTTP API that provides campus club notices.

## Tech Stack
- Node.js
- JavaScript
- Node.js built-in HTTP module
- Node.js built-in test runner

## Prerequisites
- Node.js 18 or later
- npm

## Setup

Clone the repository and navigate into the project directory.

```bash
npm install
```

## Run the Application

```bash
npm start
```

The server runs at http://localhost:3000.

## API Endpoints

- `GET /health` - Returns application health status.
- `GET /notices` - Returns all campus notices.

## Run Tests

```bash
npm test
```

## Environment Variables

- `PORT` - Server port (default: 3000).