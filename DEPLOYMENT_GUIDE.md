# 🚀 Deployment Guide - Mithai Wala

## Quick Start Commands

### Development Mode
```bash
# Start both servers simultaneously
npm run dev:all

# Or start individually:
# Backend
cd backend && npm run dev

# Frontend  
cd frontend && npm run dev
```

### Production Build
```bash
# Build both applications
npm run build:all

# Or build individually:
cd backend && npm run build
cd frontend && npm run build
```

## Environment Setup

### Backend Environment (.env)
```env
NODE_ENV=production
PORT=5000
MONGODB_URI=mongodb://localhost:27017/mithai-wala-prod
JWT_SECRET=your-super-secret-jwt-key-change-in-production
JWT_EXPIRES_IN=7d
BCRYPT_ROUNDS=12
```

### Frontend Environment (.env)
```env
VITE_API_URL=http://localhost:5000/api
```

## Database Setup

### Local MongoDB
```bash
# Install MongoDB locally
# Windows: Download from mongodb.com
# macOS: brew install mongodb-community
# Linux: sudo apt-get install mongodb

# Start MongoDB service
mongod

# Seed the database
cd backend && npm run seed
```

### MongoDB Atlas (Cloud)
1. Create account at mongodb.com/atlas
2. Create new cluster
3. Get connection string
4. Update MONGODB_URI in .env

## Production Deployment

### Option 1: Traditional Server
```bash
# 1. Clone repository
git clone <your-repo-url>
cd mithai-wala

# 2. Install dependencies
cd backend && npm install --production
cd ../frontend && npm install

# 3. Build applications
npm run build

# 4. Start production server
cd backend && npm start
```

### Option 2: Docker Deployment
```dockerfile
# Dockerfile for backend
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install --production
COPY . .
RUN npm run build
EXPOSE 5000
CMD ["npm", "start"]
```

### Option 3: Cloud Platforms

#### Heroku
```bash
# Install Heroku CLI
npm install -g heroku

# Login and create app
heroku login
heroku create mithai-wala-api

# Set environment variables
heroku config:set NODE_ENV=production
heroku config:set MONGODB_URI=<your-mongodb-uri>
heroku config:set JWT_SECRET=<your-jwt-secret>

# Deploy
git push heroku main
```

#### Vercel (Frontend)
```bash
# Install Vercel CLI
npm install -g vercel

# Deploy frontend
cd frontend
vercel --prod
```

#### Netlify (Frontend)
```bash
# Build and deploy
cd frontend
npm run build
# Upload dist/ folder to Netlify
```

## Performance Optimization

### Backend Optimizations
- Enable gzip compression
- Use PM2 for process management
- Implement Redis caching
- Database indexing
- Connection pooling

### Frontend Optimizations
- Code splitting
- Lazy loading
- Image optimization
- Bundle analysis
- CDN deployment

## Monitoring & Logging

### Production Monitoring
```bash
# Install PM2 for process management
npm install -g pm2

# Start with PM2
pm2 start backend/dist/server.js --name mithai-wala-api
pm2 startup
pm2 save
```

### Health Checks
```javascript
// Add to backend/src/app.ts
app.get('/health', (req, res) => {
  res.status(200).json({
    status: 'OK',
    timestamp: new Date().toISOString(),
    uptime: process.uptime()
  });
});
```

## Security Checklist

- [ ] Environment variables secured
- [ ] HTTPS enabled
- [ ] CORS properly configured
- [ ] Rate limiting enabled
- [ ] Input validation implemented
- [ ] JWT secrets rotated
- [ ] Database access restricted
- [ ] Error messages sanitized

## Backup Strategy

### Database Backup
```bash
# MongoDB backup
mongodump --uri="mongodb://localhost:27017/mithai-wala-prod" --out=./backup

# Restore
mongorestore --uri="mongodb://localhost:27017/mithai-wala-prod" ./backup/mithai-wala-prod
```

### Automated Backups
```bash
# Cron job for daily backups
0 2 * * * /usr/bin/mongodump --uri="mongodb://localhost:27017/mithai-wala-prod" --out=/backups/$(date +\%Y\%m\%d)
```

## Troubleshooting

### Common Issues

#### Port Already in Use
```bash
# Find process using port
netstat -ano | findstr :5000
# Kill process
taskkill /PID <process-id> /F
```

#### MongoDB Connection Issues
```bash
# Check MongoDB status
systemctl status mongod

# Restart MongoDB
systemctl restart mongod
```

#### Build Failures
```bash
# Clear node_modules and reinstall
rm -rf node_modules package-lock.json
npm install

# Clear build cache
npm run clean
npm run build
```

### Performance Issues
- Check database queries
- Monitor memory usage
- Analyze bundle size
- Review API response times

## Scaling Considerations

### Horizontal Scaling
- Load balancer setup
- Multiple server instances
- Database clustering
- CDN implementation

### Vertical Scaling
- Increase server resources
- Optimize database queries
- Implement caching layers
- Code optimization

## Maintenance

### Regular Tasks
- [ ] Update dependencies monthly
- [ ] Monitor security vulnerabilities
- [ ] Review error logs weekly
- [ ] Database maintenance
- [ ] Performance monitoring
- [ ] Backup verification

### Update Process
```bash
# Check for updates
npm outdated

# Update dependencies
npm update

# Test thoroughly
npm test
npm run build

# Deploy updates
git push origin main
```

---

**Need Help?** Contact the Mithai Wala development team for deployment assistance.