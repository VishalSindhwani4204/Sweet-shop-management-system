# Contributing to Mithai Wala

First off, thank you for considering contributing to Mithai Wala! It's people like you that make this project a great tool for Indian sweet shop owners.

## Code of Conduct

This project and everyone participating in it is governed by our Code of Conduct. By participating, you are expected to uphold this code.

## How Can I Contribute?

### Reporting Bugs

Before creating bug reports, please check the existing issues as you might find out that you don't need to create one. When you are creating a bug report, please include as many details as possible:

- **Use a clear and descriptive title**
- **Describe the exact steps to reproduce the problem**
- **Provide specific examples to demonstrate the steps**
- **Describe the behavior you observed after following the steps**
- **Explain which behavior you expected to see instead and why**
- **Include screenshots if possible**

### Suggesting Enhancements

Enhancement suggestions are tracked as GitHub issues. When creating an enhancement suggestion, please include:

- **Use a clear and descriptive title**
- **Provide a step-by-step description of the suggested enhancement**
- **Provide specific examples to demonstrate the steps**
- **Describe the current behavior and explain which behavior you expected to see instead**
- **Explain why this enhancement would be useful**

### Pull Requests

1. Fork the repository
2. Create a new branch from `main`
3. Make your changes
4. Add or update tests as needed
5. Ensure all tests pass
6. Update documentation if needed
7. Submit a pull request

## Development Setup

### Prerequisites
- Node.js 18+
- MongoDB
- Git

### Setup Steps

1. **Fork and clone the repository**
   ```bash
   git clone https://github.com/your-username/mithai-wala.git
   cd mithai-wala
   ```

2. **Install dependencies**
   ```bash
   npm run install:all
   ```

3. **Set up environment variables**
   ```bash
   cp backend/.env.example backend/.env
   cp frontend/.env.example frontend/.env
   ```

4. **Start development servers**
   ```bash
   npm run dev
   ```

## Development Guidelines

### Code Style

- Use TypeScript for all new code
- Follow the existing code style
- Use meaningful variable and function names
- Add comments for complex logic
- Keep functions small and focused

### Commit Messages

Use conventional commit format:
```
type(scope): description

[optional body]

[optional footer]
```

Types:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

Examples:
```
feat(auth): add password reset functionality
fix(api): resolve sweet creation validation error
docs(readme): update installation instructions
```

### Branch Naming

- `feature/description` - New features
- `fix/description` - Bug fixes
- `docs/description` - Documentation updates
- `refactor/description` - Code refactoring

### Testing

- Write tests for new features
- Ensure all existing tests pass
- Aim for good test coverage
- Test both happy path and error cases

```bash
# Run all tests
npm test

# Run tests with coverage
npm run test:coverage

# Run specific test file
npm run test:backend -- auth.test.ts
```

### API Development

When adding new API endpoints:

1. Add route handler in appropriate controller
2. Add route definition in routes file
3. Update API documentation
4. Add validation middleware
5. Write comprehensive tests
6. Update TypeScript types

### Frontend Development

When working on the frontend:

1. Use TypeScript for all components
2. Follow React best practices
3. Use Tailwind CSS for styling
4. Ensure responsive design
5. Add proper error handling
6. Write component tests

### Database Changes

When modifying database schemas:

1. Update Mongoose models
2. Create migration scripts if needed
3. Update seed data if necessary
4. Test with existing data
5. Update API documentation

## Project Structure

```
mithai-wala/
├── backend/
│   ├── src/
│   │   ├── controllers/     # API route handlers
│   │   ├── middleware/      # Express middleware
│   │   ├── models/         # Mongoose schemas
│   │   ├── routes/         # API routes
│   │   ├── utils/          # Utility functions
│   │   ├── config/         # Configuration files
│   │   └── tests/          # Test files
├── frontend/
│   ├── src/
│   │   ├── components/     # Reusable components
│   │   ├── contexts/       # React contexts
│   │   ├── lib/           # API client and utilities
│   │   ├── pages/         # Page components
│   │   ├── types/         # TypeScript type definitions
│   │   └── utils/         # Utility functions
└── docs/                  # Documentation files
```

## Adding New Features

### Backend Features

1. **Create the model** (if needed)
   ```typescript
   // backend/src/models/NewModel.ts
   import mongoose from 'mongoose';
   
   const newModelSchema = new mongoose.Schema({
     // Define schema
   });
   
   export const NewModel = mongoose.model('NewModel', newModelSchema);
   ```

2. **Create the controller**
   ```typescript
   // backend/src/controllers/newModel.controller.ts
   import { Request, Response } from 'express';
   import { NewModel } from '../models/NewModel';
   
   export const createNewModel = async (req: Request, res: Response) => {
     // Implementation
   };
   ```

3. **Add routes**
   ```typescript
   // backend/src/routes/newModel.routes.ts
   import express from 'express';
   import { createNewModel } from '../controllers/newModel.controller';
   
   const router = express.Router();
   router.post('/', createNewModel);
   
   export { router as newModelRoutes };
   ```

4. **Add tests**
   ```typescript
   // backend/src/controllers/__tests__/newModel.controller.test.ts
   describe('NewModel Controller', () => {
     test('should create new model', async () => {
       // Test implementation
     });
   });
   ```

### Frontend Features

1. **Create types**
   ```typescript
   // frontend/src/types/index.ts
   export interface NewModel {
     id: string;
     name: string;
     // Other properties
   }
   ```

2. **Add API functions**
   ```typescript
   // frontend/src/lib/api.ts
   export const newModelAPI = {
     create: (data: CreateNewModelData) => api.post('/new-models', data),
     getAll: () => api.get('/new-models'),
     // Other methods
   };
   ```

3. **Create components**
   ```typescript
   // frontend/src/components/NewModelComponent.tsx
   import React from 'react';
   
   export const NewModelComponent: React.FC = () => {
     // Component implementation
   };
   ```

## Documentation

- Update README.md for significant changes
- Update API documentation for new endpoints
- Add JSDoc comments for functions
- Update type definitions
- Include examples in documentation

## Review Process

1. **Self-review** your changes before submitting
2. **Ensure all tests pass** and coverage is maintained
3. **Update documentation** as needed
4. **Submit pull request** with clear description
5. **Address review feedback** promptly
6. **Squash commits** before merging (if requested)

## Getting Help

- Check existing issues and documentation
- Ask questions in GitHub Discussions
- Join our community chat (if available)
- Contact maintainers directly for urgent issues

## Recognition

Contributors will be recognized in:
- README.md contributors section
- Release notes for significant contributions
- GitHub contributors page

Thank you for contributing to Mithai Wala! 🍯