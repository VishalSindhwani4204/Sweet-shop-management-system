# 📚 API Documentation - Mithai Wala

## Base URL
```
Development: http://localhost:5000/api
Production: https://your-domain.com/api
```

## Authentication

All protected endpoints require a JWT token in the Authorization header:
```
Authorization: Bearer <jwt-token>
```

## Response Format

### Success Response
```json
{
  "success": true,
  "message": "Operation successful",
  "data": { ... }
}
```

### Error Response
```json
{
  "success": false,
  "message": "Error description",
  "errors": ["Detailed error messages"]
}
```

## Authentication Endpoints

### Register User
```http
POST /api/auth/register
Content-Type: application/json

{
  "email": "user@mithaiwala.com",
  "password": "password123",
  "role": "user" // optional, defaults to "user"
}
```

**Response:**
```json
{
  "message": "User registered successfully",
  "token": "jwt-token-here",
  "user": {
    "_id": "user-id",
    "email": "user@mithaiwala.com",
    "role": "user",
    "createdAt": "2024-01-01T00:00:00.000Z",
    "updatedAt": "2024-01-01T00:00:00.000Z"
  }
}
```

### Login User
```http
POST /api/auth/login
Content-Type: application/json

{
  "email": "user@mithaiwala.com",
  "password": "password123"
}
```

**Response:**
```json
{
  "message": "Login successful",
  "token": "jwt-token-here",
  "user": {
    "_id": "user-id",
    "email": "user@mithaiwala.com",
    "role": "user",
    "createdAt": "2024-01-01T00:00:00.000Z",
    "updatedAt": "2024-01-01T00:00:00.000Z"
  }
}
```

## Sweet Management Endpoints

### Get All Sweets
```http
GET /api/sweets
Authorization: Bearer <token>

# Query Parameters (optional):
# ?name=gulab          - Filter by name
# ?category=Milk Based  - Filter by category
# ?minPrice=100        - Minimum price filter
# ?maxPrice=500        - Maximum price filter
# ?page=1              - Page number
# ?limit=10            - Items per page
```

**Response:**
```json
{
  "message": "Sweets retrieved successfully",
  "sweets": [
    {
      "_id": "sweet-id",
      "name": "Gulab Jamun",
      "category": "Milk Based",
      "price": 450,
      "quantity": 25,
      "createdAt": "2024-01-01T00:00:00.000Z",
      "updatedAt": "2024-01-01T00:00:00.000Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": 15,
    "pages": 2
  }
}
```

### Get Single Sweet
```http
GET /api/sweets/:id
Authorization: Bearer <token>
```

**Response:**
```json
{
  "message": "Sweet retrieved successfully",
  "sweet": {
    "_id": "sweet-id",
    "name": "Gulab Jamun",
    "category": "Milk Based",
    "price": 450,
    "quantity": 25,
    "createdAt": "2024-01-01T00:00:00.000Z",
    "updatedAt": "2024-01-01T00:00:00.000Z"
  }
}
```

### Create Sweet (Admin Only)
```http
POST /api/sweets
Authorization: Bearer <admin-token>
Content-Type: application/json

{
  "name": "Kaju Katli",
  "category": "Dry Fruit",
  "price": 850,
  "quantity": 15
}
```

**Response:**
```json
{
  "message": "Sweet created successfully",
  "sweet": {
    "_id": "new-sweet-id",
    "name": "Kaju Katli",
    "category": "Dry Fruit",
    "price": 850,
    "quantity": 15,
    "createdAt": "2024-01-01T00:00:00.000Z",
    "updatedAt": "2024-01-01T00:00:00.000Z"
  }
}
```

### Update Sweet (Admin Only)
```http
PUT /api/sweets/:id
Authorization: Bearer <admin-token>
Content-Type: application/json

{
  "name": "Premium Kaju Katli",
  "category": "Dry Fruit",
  "price": 900,
  "quantity": 20
}
```

**Response:**
```json
{
  "message": "Sweet updated successfully",
  "sweet": {
    "_id": "sweet-id",
    "name": "Premium Kaju Katli",
    "category": "Dry Fruit",
    "price": 900,
    "quantity": 20,
    "createdAt": "2024-01-01T00:00:00.000Z",
    "updatedAt": "2024-01-01T00:00:00.000Z"
  }
}
```

### Delete Sweet (Admin Only)
```http
DELETE /api/sweets/:id
Authorization: Bearer <admin-token>
```

**Response:**
```json
{
  "message": "Sweet deleted successfully"
}
```

### Purchase Sweet
```http
POST /api/sweets/:id/purchase
Authorization: Bearer <token>
Content-Type: application/json

{
  "quantity": 1 // optional, defaults to 1
}
```

**Response:**
```json
{
  "message": "Sweet purchased successfully",
  "sweet": {
    "_id": "sweet-id",
    "name": "Gulab Jamun",
    "category": "Milk Based",
    "price": 450,
    "quantity": 24, // reduced by 1
    "createdAt": "2024-01-01T00:00:00.000Z",
    "updatedAt": "2024-01-01T00:00:00.000Z"
  }
}
```

### Restock Sweet (Admin Only)
```http
POST /api/sweets/:id/restock
Authorization: Bearer <admin-token>
Content-Type: application/json

{
  "quantity": 10
}
```

**Response:**
```json
{
  "message": "Sweet restocked successfully",
  "sweet": {
    "_id": "sweet-id",
    "name": "Gulab Jamun",
    "category": "Milk Based",
    "price": 450,
    "quantity": 35, // increased by 10
    "createdAt": "2024-01-01T00:00:00.000Z",
    "updatedAt": "2024-01-01T00:00:00.000Z"
  }
}
```

## Error Codes

| Status Code | Description |
|-------------|-------------|
| 200 | Success |
| 201 | Created |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 409 | Conflict |
| 422 | Validation Error |
| 429 | Too Many Requests |
| 500 | Internal Server Error |

## Rate Limiting

- **General endpoints**: 100 requests per 15 minutes per IP
- **Auth endpoints**: 5 requests per 15 minutes per IP
- **Admin endpoints**: 50 requests per 15 minutes per IP

## Data Models

### User Model
```typescript
interface User {
  _id: string;
  email: string;
  password: string; // hashed
  role: 'user' | 'admin';
  createdAt: Date;
  updatedAt: Date;
}
```

### Sweet Model
```typescript
interface Sweet {
  _id: string;
  name: string;
  category: string;
  price: number; // in INR
  quantity: number;
  createdAt: Date;
  updatedAt: Date;
}
```

## Validation Rules

### User Registration
- **email**: Valid email format, unique
- **password**: Minimum 6 characters
- **role**: Either 'user' or 'admin'

### Sweet Creation/Update
- **name**: Required, 2-100 characters, unique
- **category**: Required, 2-50 characters
- **price**: Required, positive number
- **quantity**: Required, non-negative integer

## Example Usage

### JavaScript/Node.js
```javascript
const axios = require('axios');

const api = axios.create({
  baseURL: 'http://localhost:5000/api',
  headers: {
    'Content-Type': 'application/json'
  }
});

// Login
const login = async (email, password) => {
  const response = await api.post('/auth/login', { email, password });
  const token = response.data.token;
  
  // Set token for future requests
  api.defaults.headers.Authorization = `Bearer ${token}`;
  
  return response.data;
};

// Get sweets
const getSweets = async () => {
  const response = await api.get('/sweets');
  return response.data.sweets;
};

// Purchase sweet
const purchaseSweet = async (sweetId) => {
  const response = await api.post(`/sweets/${sweetId}/purchase`);
  return response.data;
};
```

### cURL Examples
```bash
# Login
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"user@mithaiwala.com","password":"user123"}'

# Get sweets with token
curl -X GET http://localhost:5000/api/sweets \
  -H "Authorization: Bearer your-jwt-token"

# Purchase sweet
curl -X POST http://localhost:5000/api/sweets/sweet-id/purchase \
  -H "Authorization: Bearer your-jwt-token" \
  -H "Content-Type: application/json" \
  -d '{"quantity":1}'
```

## Testing

### Postman Collection
Import the provided Postman collection for easy API testing:
- Authentication flows
- CRUD operations
- Error scenarios
- Edge cases

### Demo Data
Use the seeded demo accounts for testing:
- **Admin**: admin@mithaiwala.com / admin123
- **User**: user@mithaiwala.com / user123

---

**API Version**: 1.0.0  
**Last Updated**: December 2024