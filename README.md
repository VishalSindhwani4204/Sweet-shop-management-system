# 🍯 Mithai Wala - Indian Sweet Shop Management System

A comprehensive full-stack web application for managing an Indian sweet shop (mithai shop) with modern technology stack, featuring authentic Indian sweets, INR pricing, and complete inventory management.

![Mithai Wala](https://img.shields.io/badge/Mithai-Wala-orange?style=for-the-badge&logo=react)
![Version](https://img.shields.io/badge/version-1.0.0-blue?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-green?style=for-the-badge)

## ✨ Features

- 🔐 **JWT Authentication** with role-based access control
- 🍯 **15+ Authentic Indian Sweets** with proper categorization
- 💰 **INR Currency Support** with proper formatting
- 📊 **Admin Dashboard** for complete inventory management
- 🛒 **Purchase System** with real-time inventory updates
- 🔍 **Advanced Search & Filtering** by category, price, and name
- 📱 **Responsive Design** optimized for all devices
- 🧪 **Comprehensive Testing** with 33+ test cases
- 🚀 **Production Ready** with security best practices

## 🛠️ Tech Stack

### Backend
- **Runtime**: Node.js 18+ with TypeScript
- **Framework**: Express.js with middleware
- **Database**: MongoDB with Mongoose ODM
- **Authentication**: JWT + bcryptjs hashing
- **Testing**: Jest + Supertest (33 tests)
- **Security**: Helmet, CORS, Rate Limiting, Validation

### Frontend
- **Framework**: React 18 with TypeScript
- **Build Tool**: Vite for fast development
- **Routing**: React Router DOM v6
- **Styling**: Tailwind CSS with responsive design
- **HTTP Client**: Axios with interceptors
- **Icons**: Lucide React
- **Testing**: Vitest + Testing Library

## 🚀 Quick Start

### Prerequisites
- Node.js 18+ and npm
- MongoDB (local or Atlas)
- Git

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd mithai-wala
   ```

2. **Install all dependencies**
   ```bash
   npm run install:all
   ```

3. **Set up environment variables**
   ```bash
   # Backend (.env)
   cp backend/.env.example backend/.env
   
   # Frontend (.env)
   cp frontend/.env.example frontend/.env
   ```

4. **Seed the database**
   ```bash
   npm run seed
   ```

5. **Start development servers**
   ```bash
   npm run dev
   ```

6. **Open your browser**
   - Frontend: http://localhost:3000
   - Backend API: http://localhost:5000

### Demo Accounts
- **Admin**: admin@mithaiwala.com / admin123
- **User**: user@mithaiwala.com / user123

## 📁 Project Structure

```
mithai-wala/
├── 📁 backend/                 # Node.js/Express API
│   ├── 📁 src/
│   │   ├── 📁 controllers/     # Route controllers
│   │   ├── 📁 middleware/      # Auth & validation
│   │   ├── 📁 models/         # MongoDB schemas
│   │   ├── 📁 routes/         # API endpoints
│   │   ├── 📁 utils/          # Helper functions
│   │   ├── 📁 config/         # Database config
│   │   ├── 📁 scripts/        # Seed scripts
│   │   └── 📁 tests/          # Test files
│   └── 📄 package.json
├── 📁 frontend/               # React application
│   ├── 📁 src/
│   │   ├── 📁 components/     # Reusable components
│   │   ├── 📁 contexts/       # React contexts
│   │   ├── 📁 lib/           # API client
│   │   ├── 📁 pages/         # Page components
│   │   ├── 📁 types/         # TypeScript types
│   │   ├── 📁 utils/         # Utility functions
│   │   └── 📁 test/          # Test setup
│   └── 📄 package.json
├── 📄 README.md
├── 📄 LICENSE
└── 📄 package.json            # Root package.json
```

## 🍯 Indian Sweets Catalog

Our application features authentic Indian sweets organized by categories:

### 🥛 Milk Based (₹380-₹550/kg)
- Gulab Jamun, Rasgulla, Barfi, Ras Malai, Peda

### 🏺 Traditional (₹350-₹480/kg)  
- Laddu, Mysore Pak, Soan Papdi, Halwa

### 🥜 Dry Fruit (₹850/kg)
- Kaju Katli (Premium cashew diamonds)

### 🔥 Fried (₹320/kg)
- Jalebi (Spiral-shaped crispy sweet)

### 🥟 Savory (₹25/piece - ₹180/kg)
- Samosa, Dhokla

### 🍨 Desserts & Frozen (₹80/piece - ₹120/kg)
- Kheer, Kulfi

## 🔐 Authentication & Authorization

- **JWT-based authentication** with secure token management
- **Role-based access control** (Admin/User permissions)
- **Password hashing** with bcrypt
- **Protected routes** on both frontend and backend
- **Session management** with automatic token refresh

## 📊 API Endpoints

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login

### Sweet Management
- `GET /api/sweets` - Get all sweets (with filters)
- `POST /api/sweets` - Create sweet (Admin only)
- `PUT /api/sweets/:id` - Update sweet (Admin only)
- `DELETE /api/sweets/:id` - Delete sweet (Admin only)
- `POST /api/sweets/:id/purchase` - Purchase sweet
- `POST /api/sweets/:id/restock` - Restock sweet (Admin only)

## 🧪 Testing

### Run Tests
```bash
# All tests
npm test

# Backend tests only
npm run test:backend

# Frontend tests only  
npm run test:frontend

# With coverage
npm run test:coverage
```

### Test Coverage
- **Backend**: 33+ comprehensive tests
- **Authentication**: Login, registration, JWT validation
- **CRUD Operations**: Complete sweet management
- **Authorization**: Role-based access control
- **Validation**: Input validation and error handling

## 🚀 Deployment

### Development
```bash
npm run dev          # Start both servers
npm run build        # Build both applications
```

### Production
```bash
npm run build        # Build applications
npm start           # Start production server
```

### Docker (Optional)
```bash
docker-compose up --build
```

## 🔒 Security Features

- ✅ JWT token authentication
- ✅ Password hashing with bcrypt (12 rounds)
- ✅ Rate limiting (100 req/15min general, 5 req/15min auth)
- ✅ Input validation and sanitization
- ✅ CORS configuration
- ✅ Helmet security headers
- ✅ Environment variable protection
- ✅ SQL injection prevention
- ✅ XSS protection

## 📱 Responsive Design

- **Mobile-first approach** with Tailwind CSS
- **Breakpoints**: sm(640px), md(768px), lg(1024px), xl(1280px)
- **Touch-friendly interface** for mobile devices
- **Optimized layouts** for all screen sizes

## 🎨 Design System

### Color Palette
- **Primary**: Orange theme (#EA580C, #FB923C)
- **Success**: Green (#10B981)
- **Warning**: Yellow (#F59E0B)  
- **Error**: Red (#EF4444)
- **Neutral**: Gray scale

### Typography
- **Headings**: Inter font family
- **Body**: System font stack
- **Icons**: Lucide React icon library

## 📈 Performance

- ⚡ **Fast build times** with Vite
- 🗜️ **Optimized bundles** with code splitting
- 💾 **Efficient caching** strategies
- 🔍 **Database indexing** for fast queries
- 📊 **Bundle analysis** tools included

## 🤝 Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open Pull Request

## 📚 Documentation

- 📖 [API Documentation](./API_DOCUMENTATION.md)
- 🚀 [Deployment Guide](./DEPLOYMENT_GUIDE.md)
- 📋 [Project Overview](./PROJECT_OVERVIEW.md)

## 🐛 Issues & Support

- 🐛 [Report Issues](https://github.com/your-username/mithai-wala/issues)
- 💬 [Discussions](https://github.com/your-username/mithai-wala/discussions)
- 📧 Email: support@mithaiwala.com

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👥 Team

**Mithai Wala Development Team**
- Full-stack development
- UI/UX design  
- Quality assurance
- DevOps & deployment

## 🙏 Acknowledgments

- Indian sweet shop owners for inspiration
- Open source community for amazing tools
- Contributors and testers

---

**Made with ❤️ for Indian Sweet Shop Owners**

[![GitHub stars](https://img.shields.io/github/stars/your-username/mithai-wala?style=social)](https://github.com/your-username/mithai-wala)
[![GitHub forks](https://img.shields.io/github/forks/your-username/mithai-wala?style=social)](https://github.com/your-username/mithai-wala)
[![GitHub issues](https://img.shields.io/github/issues/your-username/mithai-wala)](https://github.com/your-username/mithai-wala/issues)
- **Icons**: Lucide React
- **Testing**: React Testing Library + Vitest

## Features Implemented ✅

### Authentication System
- [x] User Registration (POST /api/auth/register)
- [x] User Login with JWT (POST /api/auth/login)
- [x] Password hashing with bcrypt
- [x] Input validation
- [x] Error handling

### User Roles
- [x] User role: 'user' (default)
- [x] Admin role: 'admin'

## TDD Development Process

This project follows **strict Test-Driven Development (TDD)**:

1. **RED**: Write failing test first
2. **GREEN**: Write minimal code to pass the test
3. **REFACTOR**: Improve code quality while keeping tests green

### Completed TDD Cycles

#### Cycle 1: User Registration
- ✅ RED: Created failing test for user registration
- ✅ GREEN: Implemented User model, auth controller, and routes
- ✅ REFACTOR: Added error handling, validation utilities

#### Cycle 2: User Login
- ✅ RED: Created failing test for user login
- ✅ GREEN: Implemented login controller with JWT generation
- ✅ REFACTOR: Extracted JWT utilities, improved validation

## Setup Instructions

### Prerequisites
- Node.js (v18 or higher)
- MongoDB (running locally or connection string)
- npm or yarn

### Quick Start (Recommended)

**Windows:**
```bash
# Run the startup script
start-dev.bat
```

**Linux/Mac:**
```bash
# Make script executable and run
chmod +x start-dev.sh
./start-dev.sh
```

This will start both backend and frontend servers automatically.

### Manual Setup

#### Backend Setup

1. **Navigate to backend**:
   ```bash
   cd backend
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Environment setup**:
   ```bash
   cp .env.example .env
   # Edit .env with your MongoDB connection string and JWT secret
   ```

4. **Run tests**:
   ```bash
   npm test
   ```

5. **Start development server**:
   ```bash
   npm run dev
   ```

#### Frontend Setup

1. **Navigate to frontend**:
   ```bash
   cd frontend
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Environment setup**:
   ```bash
   cp .env.example .env
   # Edit .env with your backend API URL (default: http://localhost:5000/api)
   ```

4. **Start development server**:
   ```bash
   npm run dev
   ```

### Access the Application

- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:5000/api

### Demo Accounts

The application includes demo accounts for testing:

- **Admin Account**: 
  - Email: `admin@mithaiwala.com`
  - Password: `admin123`
  - Access: Full admin privileges (create, update, delete sweets, restock)

- **User Account**:
  - Email: `user@mithaiwala.com` 
  - Password: `user123`
  - Access: Browse and purchase sweets

## API Endpoints

### Authentication (Public)

#### Register User
```http
POST /api/auth/register
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "password123",
  "role": "user" // optional, defaults to "user"
}
```

**Response (201)**:
```json
{
  "message": "User created successfully",
  "user": {
    "_id": "...",
    "email": "user@example.com",
    "role": "user",
    "createdAt": "...",
    "updatedAt": "..."
  }
}
```

#### Login User
```http
POST /api/auth/login
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "password123"
}
```

**Response (200)**:
```json
{
  "message": "Login successful",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "_id": "...",
    "email": "user@example.com",
    "role": "user",
    "createdAt": "...",
    "updatedAt": "..."
  }
}
```

### Sweet Management (JWT Protected)

#### Create Sweet (Admin Only)
```http
POST /api/sweets
Authorization: Bearer <jwt_token>
Content-Type: application/json

{
  "name": "Chocolate Cake",
  "category": "Cakes",
  "price": 25.99,
  "quantity": 10
}
```

**Response (201)**:
```json
{
  "message": "Sweet created successfully",
  "sweet": {
    "_id": "...",
    "name": "Chocolate Cake",
    "category": "Cakes",
    "price": 25.99,
    "quantity": 10,
    "createdAt": "...",
    "updatedAt": "..."
  }
}
```

#### Get All Sweets
```http
GET /api/sweets
Authorization: Bearer <jwt_token>
```

**Response (200)**:
```json
{
  "sweets": [
    {
      "_id": "...",
      "name": "Chocolate Cake",
      "category": "Cakes",
      "price": 25.99,
      "quantity": 10,
      "createdAt": "...",
      "updatedAt": "..."
    }
  ]
}
```

#### Search Sweets
```http
GET /api/sweets/search?name=Chocolate&category=Cakes&minPrice=10&maxPrice=50
Authorization: Bearer <jwt_token>
```

**Query Parameters:**
- `name` - Search by sweet name (case-insensitive)
- `category` - Search by category (case-insensitive)
- `minPrice` - Minimum price filter
- `maxPrice` - Maximum price filter

**Response (200)**:
```json
{
  "sweets": [
    {
      "_id": "...",
      "name": "Chocolate Cake",
      "category": "Cakes",
      "price": 25.99,
      "quantity": 10,
      "createdAt": "...",
      "updatedAt": "..."
    }
  ]
}
```

### Inventory Management (JWT Protected)

#### Purchase Sweet
```http
POST /api/sweets/:id/purchase
Authorization: Bearer <jwt_token>
```

**Response (200)**:
```json
{
  "message": "Sweet purchased successfully",
  "sweet": {
    "_id": "...",
    "name": "Chocolate Cake",
    "category": "Cakes",
    "price": 25.99,
    "quantity": 9,
    "createdAt": "...",
    "updatedAt": "..."
  }
}
```

**Error Responses:**
- `400` - Sweet is out of stock
- `404` - Sweet not found

#### Restock Sweet (Admin Only)
```http
POST /api/sweets/:id/restock
Authorization: Bearer <jwt_token>
Content-Type: application/json

{
  "quantity": 20
}
```

**Response (200)**:
```json
{
  "message": "Sweet restocked successfully",
  "sweet": {
    "_id": "...",
    "name": "Chocolate Cake",
    "category": "Cakes",
    "price": 25.99,
    "quantity": 30,
    "createdAt": "...",
    "updatedAt": "..."
  }
}
```

**Error Responses:**
- `400` - Invalid restock quantity (must be positive integer)
- `403` - Access denied (admin role required)
- `404` - Sweet not found

### Complete CRUD Operations

#### Get Single Sweet
```http
GET /api/sweets/:id
Authorization: Bearer <jwt_token>
```

**Response (200)**:
```json
{
  "sweet": {
    "_id": "...",
    "name": "Chocolate Cake",
    "category": "Cakes",
    "price": 25.99,
    "quantity": 10,
    "createdAt": "...",
    "updatedAt": "..."
  }
}
```

#### Update Sweet (Admin Only)
```http
PUT /api/sweets/:id
Authorization: Bearer <jwt_token>
Content-Type: application/json

{
  "name": "Updated Chocolate Cake",
  "category": "Premium Cakes",
  "price": 29.99,
  "quantity": 15
}
```

**Response (200)**:
```json
{
  "message": "Sweet updated successfully",
  "sweet": {
    "_id": "...",
    "name": "Updated Chocolate Cake",
    "category": "Premium Cakes",
    "price": 29.99,
    "quantity": 15,
    "createdAt": "...",
    "updatedAt": "..."
  }
}
```

**Error Responses:**
- `400` - Invalid update data or sweet name already exists
- `403` - Access denied (admin role required)
- `404` - Sweet not found

#### Delete Sweet (Admin Only)
```http
DELETE /api/sweets/:id
Authorization: Bearer <jwt_token>
```

**Response (200)**:
```json
{
  "message": "Sweet deleted successfully"
}
```

**Error Responses:**
- `403` - Access denied (admin role required)
- `404` - Sweet not found

## Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `NODE_ENV` | Environment mode | `development` |
| `PORT` | Server port | `5000` |
| `MONGODB_URI` | MongoDB connection string | `mongodb://localhost:27017/sweet-shop-dev` |
| `MONGODB_TEST_URI` | Test database connection | `mongodb://localhost:27017/sweet-shop-test` |
| `JWT_SECRET` | JWT signing secret | Required in production |
| `JWT_EXPIRES_IN` | JWT expiration time | `7d` |
| `BCRYPT_ROUNDS` | Password hashing rounds | `12` |

## Testing

Run all tests:
```bash
npm test
```

Run tests in watch mode:
```bash
npm run test:watch
```

Generate coverage report:
```bash
npm run test:coverage
```

## Next Steps (Upcoming TDD Cycles)

### Sweet Management System
- [ ] Sweet Model (name, category, price, quantity)
- [ ] CRUD operations for sweets (admin only)
- [ ] Search and filter functionality
- [ ] Inventory management (purchase/restock)

### Authentication Middleware
- [ ] JWT verification middleware
- [ ] Role-based access control
- [ ] Protected routes

### Frontend Development
- [ ] React application setup
- [ ] Authentication pages
- [ ] Sweet management interface
- [ ] User dashboard

## My AI Usage

This project was developed with assistance from **Kiro AI** as a senior engineer and TDD coach:

- **TDD Guidance**: Strict Red-Green-Refactor cycle enforcement
- **Code Architecture**: Clean code principles and SOLID design patterns
- **Testing Strategy**: Comprehensive test coverage with Jest and Supertest
- **TypeScript Best Practices**: Type safety and interface design
- **Security Implementation**: JWT authentication, password hashing, input validation

Co-authored-by: Kiro <AI@users.noreply.github.com>

## License

MIT License - see LICENSE file for details