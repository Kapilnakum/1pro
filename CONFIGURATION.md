# Configuration Guide

## Backend Configuration (.env)

### Development Setup
```
PORT=5000
MONGODB_URI=mongodb://localhost:27017/user-registration
JWT_SECRET=dev_jwt_secret_change_in_production
JWT_EXPIRE=7d
SESSION_SECRET=dev_session_secret_change_in_production
NODE_ENV=development
```

### Production Setup with MongoDB Atlas
```
PORT=5000
MONGODB_URI=mongodb+srv://username:password@cluster-name.mongodb.net/user-registration?retryWrites=true&w=majority
JWT_SECRET=generate_a_strong_random_secret_key_here
JWT_EXPIRE=7d
SESSION_SECRET=generate_another_strong_random_secret_key_here
NODE_ENV=production
```

### Generate Secure Secret Keys
```bash
# Using Node.js
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"

# Using OpenSSL
openssl rand -hex 32
```

## Frontend Configuration

API endpoint is set to `http://localhost:5000/api/auth` in:
- register.js
- login.js
- profile.js

To change for production, update `const API_URL` in each file.

### CORS Configuration
Current CORS allows:
- Origin: `http://localhost:3000`
- Credentials: `true`
- Methods: GET, POST, PUT, DELETE

### Update CORS for Production
In `server.js`, modify:
```javascript
app.use(
  cors({
    origin: 'https://yourdomain.com',
    credentials: true,
  })
);
```

## Database Configuration

### MongoDB Atlas Setup
1. Create account at https://www.mongodb.com/cloud/atlas
2. Create a cluster
3. Set IP whitelist (allow all: 0.0.0.0/0 for development only)
4. Create database user with password
5. Get connection string
6. Update MONGODB_URI in .env

### MongoDB Compass (Local Viewing)
1. Install MongoDB Compass
2. Connect to `mongodb://localhost:27017`
3. Browse user-registration database
4. View users collection

## Security Checklist

### Before Production Deployment
- [ ] Change JWT_SECRET to strong random key
- [ ] Change SESSION_SECRET to strong random key
- [ ] Set NODE_ENV=production
- [ ] Update CORS origin to your domain
- [ ] Use HTTPS with secure cookies
- [ ] Set secure=true in session cookie config
- [ ] Use MongoDB Atlas (not local)
- [ ] Enable user authentication for MongoDB
- [ ] Set up environment variables on hosting platform
- [ ] Configure firewall rules
- [ ] Enable rate limiting
- [ ] Set up monitoring and logging

## Deployment Platforms

### Heroku
```bash
# Install Heroku CLI
# Login: heroku login
# Create app: heroku create your-app-name
# Set env vars: heroku config:set KEY=VALUE
# Deploy: git push heroku main
```

### AWS Elastic Beanstalk
```bash
# Install AWS CLI and EB CLI
# Initialize: eb init
# Create environment: eb create
# Deploy: eb deploy
```

### DigitalOcean
- Create droplet with Node.js image
- Clone repository
- Install dependencies
- Use PM2 for process management
- Configure Nginx as reverse proxy

### Self-Hosted (VPS)
1. Install Node.js
2. Clone repository
3. Install dependencies
4. Use PM2 or systemd for process management
5. Configure Nginx/Apache as reverse proxy
6. Set up SSL certificate (Let's Encrypt)
7. Configure firewall

## Monitoring and Logging

### Suggested Tools
- **Monitoring**: New Relic, DataDog
- **Logging**: Winston, Morgan (already in use)
- **Error Tracking**: Sentry
- **Performance**: Lighthouse, GTmetrix

## Performance Optimization

### Backend
```javascript
// Enable compression in server.js
const compression = require('compression');
app.use(compression());

// Enable caching headers
app.use((req, res, next) => {
  res.header('Cache-Control', 'public, max-age=3600');
  next();
});
```

### Frontend
- Minify CSS and JavaScript
- Enable browser caching
- Use CDN for static assets
- Lazy load images

## Rate Limiting (Recommended Addition)

```bash
npm install express-rate-limit
```

Add to server.js:
```javascript
const rateLimit = require('express-rate-limit');

const limiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 100
});

app.use('/api/', limiter);
```

## Health Check Endpoint

Access `http://localhost:5000/api/health` to verify server is running.

## Useful Commands

```bash
# Backend
cd server
npm install          # Install dependencies
npm run dev          # Start with hot reload
npm test             # Run tests
npm start            # Production start

# Frontend (no build step needed)
python -m http.server 3000    # Python
npx http-server -p 3000       # Node.js
php -S localhost:3000         # PHP
```

## Troubleshooting Server Issues

```bash
# Check if port is in use
# Windows
netstat -ano | findstr :5000

# macOS/Linux
lsof -i :5000

# Kill process on port 5000
# Windows
taskkill /PID <PID> /F

# macOS/Linux
kill -9 <PID>
```
