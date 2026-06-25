# JWT Authentication API

A simple Node.js REST API that demonstrates JWT authentication.

## Features

- User Registration
- User Login
- Password Hashing with bcrypt
- JWT Authentication
- Protected Profile Route
- Automated Tests

## Installation

```bash
npm install
```

## Start Server

```bash
npm start
```

Server runs on:

```
http://localhost:3000
```

## Endpoints

### Register

POST /register

```json
{
  "username": "alice",
  "password": "secret123"
}
```

### Login

POST /login

```json
{
  "username": "alice",
  "password": "secret123"
}
```

### Profile

GET /profile

Header:

```
Authorization: Bearer <token>
```

## Run Tests

```bash
npm test
```