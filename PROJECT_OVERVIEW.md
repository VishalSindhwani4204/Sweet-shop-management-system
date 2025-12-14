# 🍯 Mithai Wala - Indian Sweet Shop Management System

## Project Overview

A comprehensive full-stack web application for managing an Indian sweet shop (mithai shop) with modern technology stack, featuring authentic Indian sweets, INR pricing, and complete inventory management.

## 🚀 Features

### Core Functionality
- **User Authentication & Authorization**: JWT-based auth with role-based access control
- **Inventory Management**: Complete CRUD operations for Indian sweets
- **Purchase System**: Real-time inventory updates with purchase tracking
- **Admin Dashboard**: Comprehensive management interface for administrators
- **Search & Filter**: Advanced filtering by category, price range, and name
- **Responsive Design**: Mobile-first design with Tailwind CSS

### Indian Sweet Shop Specific
- **Authentic Indian Sweets**: 15+ traditional mithai varieties
- **INR Currency**: Proper Indian Rupee formatting and pricing
- **Cultural Branding**: Indian-themed UI with appropriate colors and greetings
- **Category Organization**: Milk Based, Dry Fruit, Traditional, Savory, etc.

## 🛠️ Technology Stack

### Backend
- **Runtime**: Node.js 18+
- **Language**: TypeScript
- **Framework**: Express.js
- **Database**: MongoDB with Mongoose ODM
- **Authentication**: JWT + bcryptjs
- **Testing**: Jest + Supertest (33 comprehensive tests)
- **Security**: Helmet, CORS, Rate Limiting, Input Validation

### Frontend
- **Framework**: React 18 + TypeScript
- **Build Tool**: Vite
- **Routing**: React Router DOM v6
- **Styling**: Tailwind CSS
- **HTTP Client**: Axios
- **Icons**: Lucide React
- **Testing**: Vitest + Testing Library

## 📁 Project Structure

```
mithai-wala/
├── backend/                    # Node.js/Express API
│   ├── src/
│   │   ├── controllers/        # Route controllers
│   │   ├── middleware/         # Auth & error handling
│   │   ├── models/            # MongoDB schemas
│   │   ├── routes/            # API routes
│   │   ├── utils/             # Utilities & validation
│   │   ├── config/            # Database configuration
│   │   ├── scripts/           # Seed data scripts
│   │   ├── tests/             # Test setup
│   │   ├── app.ts             # Express app setup
│   │   └── server.ts          # Server entry point
│   ├── dist/                  # Compiled JavaScript
│   └── package.json
├── frontend/                   # React application
│   ├── src/
│   │   ├── components/        # Reusable components
│   │   ├── contexts/          # React contexts
│   │   ├── lib/              # API client
│   │   ├── pages/            # Page components
│   │   ├── types/            # TypeScript types
│   │   ├── utils/            # Utility functions
│   │   ├── test/             # Test setup
│   │   └── main.tsx          # App entry point
│   ├── dist/                 # Built application
│   └── package.json
└── README.md
```

## 🍯 Indian Sweets Catalog

### Milk Based Sweets
- **Gulab Jamun** - ₹450/kg - Soft milk dumplings in sugar syrup
- **Rasgulla** - ₹380/kg - Spongy cottage cheese balls
- **Barfi** - ₹520/kg - Dense milk-based sweet
- **Ras Malai** - ₹550/kg - Cottage cheese in flavored milk
- **Peda** - ₹400/kg - Milk-based round sweets

### Traditional Sweets
- **Laddu** - ₹420/kg - Round gram flour sweets
- **Mysore Pak** - ₹480/kg - Ghee-rich Karnataka specialty
- **Soan Papdi** - ₹350/kg - Flaky, layered sweet
- **Halwa** - ₹280/kg - Dense, sweet pudding

### Dry Fruit Sweets
- **Kaju Katli** - ₹850/kg - Premium cashew diamonds

### Fried Sweets
- **Jalebi** - ₹320/kg - Spiral-shaped crispy sweet

### Savory Items
- **Samosa** - ₹25/piece - Crispy triangular pastry
- **Dhokla** - ₹180/kg - Steamed gram flour cake

### Desserts & Frozen
- **Kheer** - ₹120/kg - Rice pudding
- **Kulfi** - ₹80/piece - Traditional Indian ice cream

## 🔐 Authentication System

### Demo Accounts
- **Admin**: admin@mithaiwala.com / admin123
- **User**: user@mithaiwala.com / user123

### Roles & Permissions
- **Admin**: Full CRUD access, inventory management, user management
- **User**: Browse catalog, purchase items, view dashboard

## 🚀 Getting Started

### Prerequisites
- Node.js 18+
- MongoDB (local or Atlas)
- npm or yarn

### Installation & Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd mithai-wala
   ```

2. **Backend Setup**
   ```bash
   cd backend
   npm install
   npm run build
   ```

3. **Frontend Setup**
   ```bash
   cd frontend
   npm install
   npm run build
   ```

4. **Environment Configuration**
   - Backend: `.env` file with MongoDB URI and JWT secret
   - Frontend: `.env` file with API URL

5. **Database Seeding**
   ```bash
   cd backend
   npm run seed
   ```

6. **Start Development Servers**
   ```bash
   # Backend (Terminal 1)
   cd backend && npm run dev

   # Frontend (Terminal 2)
   cd frontend && npm run dev
   ```

### Production Deployment

1. **Build Applications**
   ```bash
   cd backend && npm run build
   cd frontend && npm run build
   ```

2. **Start Production Server**
   ```bash
   cd backend && npm start
   ```

## 🧪 Testing

### Backend Tests
```bash
cd backend
npm test                # Run all tests
npm run test:coverage   # Run with coverage
```

### Frontend Tests
```bash
cd frontend
npm test               # Run all tests
npm run test:coverage  # Run with coverage
```

## 📊 API Endpoints

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login

### Sweets Management
- `GET /api/sweets` - Get all sweets (with filters)
- `POST /api/sweets` - Create new sweet (Admin)
- `PUT /api/sweets/:id` - Update sweet (Admin)
- `DELETE /api/sweets/:id` - Delete sweet (Admin)
- `POST /api/sweets/:id/purchase` - Purchase sweet
- `POST /api/sweets/:id/restock` - Restock sweet (Admin)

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
- **Monospace**: Consolas, Monaco

## 🔒 Security Features

- JWT token authentication
- Password hashing with bcrypt
- Rate limiting on API endpoints
- Input validation and sanitization
- CORS configuration
- Helmet security headers
- Environment variable protection

## 📱 Responsive Design

- Mobile-first approach
- Breakpoints: sm (640px), md (768px), lg (1024px), xl (1280px)
- Touch-friendly interface
- Optimized for all device sizes

## 🚀 Performance Optimizations

- Code splitting with React.lazy
- Image optimization
- Bundle size optimization
- Database indexing
- Efficient API queries
- Caching strategies

## 📈 Future Enhancements

- Payment gateway integration
- Order management system
- Customer loyalty program
- Multi-language support (Hindi/English)
- Mobile app development
- Analytics dashboard
- Inventory alerts
- Supplier management

## 🤝 Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open Pull Request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 👥 Team

**Mithai Wala Development Team**
- Full-stack development
- UI/UX design
- Quality assurance
- DevOps & deployment

---

**Made with ❤️ for Indian Sweet Shop Owners**