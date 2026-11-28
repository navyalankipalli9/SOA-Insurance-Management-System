# API Documentation

## Auth Service

### POST `/api/auth/register`
Registers a new Policyholder.

**Request:**
```json
{
  "username": "johndoe",
  "email": "john@example.com",
  "password": "securepassword123"
}
```

**Response (201 Created):**
```json
{
  "message": "User registered successfully."
}
```

**Errors:**
- `400 Bad Request`: Validation failure or duplicate email/username.

---

### POST `/api/auth/login`
Authenticates a user and returns a JWT.

**Request:**
```json
{
  "username": "johndoe",
  "password": "securepassword123"
}
```

**Response (200 OK):**
```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiJ9...",
  "tokenType": "Bearer",
  "expiresIn": 1800,
  "role": "POLICYHOLDER"
}
```

**Errors:**
- `401 Unauthorized`: Invalid credentials.
