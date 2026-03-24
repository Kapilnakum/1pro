# Quick Start Guide

## 5-Minute Setup

### Step 1: Start MongoDB
```bash
# Windows/Command Prompt
mongod

# macOS (Homebrew)
brew services start mongodb-community

# Linux/WSL
sudo systemctl start mongod
```

### Step 2: Start Backend Server
```bash
cd server
npm install
npm run dev
```
Expected output: `Server running on port 5000`

### Step 3: Start Frontend Server (New Terminal)
```bash
cd client
# Using Python 3
python -m http.server 3000

# Or using Node.js
npx http-server -p 3000
```

### Step 4: Open Browser
Navigate to `http://localhost:3000`

## Testing the Application

### Register a New User
1. Click "Register" (default page)
2. Enter test data:
   - First Name: John
   - Last Name: Doe
   - Email: john@example.com
   - Password: password123
   - Confirm: password123
3. Click "Register"
4. You'll be redirected to your profile

### Login
1. Go to "Login" page
2. Use the email and password from registration
3. Click "Login"
4. View your profile

### Edit Profile
1. On profile page, click "Edit Profile"
2. Update your information
3. Click "Save Changes"

### Logout
1. Click "Logout" button in navigation
2. You'll be redirected to login page

## API Examples (Using cURL)

### Register
```bash
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "firstName": "John",
    "lastName": "Doe",
    "email": "john@example.com",
    "password": "password123",
    "passwordConfirm": "password123"
  }'
```

### Login
```bash
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "john@example.com",
    "password": "password123"
  }'
```

### Get Profile (Replace TOKEN with actual token)
```bash
curl -X GET http://localhost:5000/api/auth/me \
  -H "Authorization: Bearer TOKEN"
```

### Update Profile
```bash
curl -X PUT http://localhost:5000/api/auth/updateprofile \
  -H "Authorization: Bearer TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "firstName": "Jane",
    "lastName": "Smith",
    "phoneNumber": "1234567890",
    "bio": "Updated bio"
  }'
```

### Logout
```bash
curl -X POST http://localhost:5000/api/auth/logout
```

## Troubleshooting

| Issue | Solution |
|-------|----------|
| MongoDB connection error | Ensure mongod service is running |
| Port 5000 already in use | Change PORT in .env or kill existing process |
| CORS errors | Verify client is on http://localhost:3000 |
| Token not working | Try logging in again to get fresh token |
| Cannot access profile | Check if token is stored in localStorage |

## Project Files Overview

### Backend Files
- `server.js` - Main application entry point
- `config/db.js` - MongoDB connection
- `models/User.js` - User schema and validation
- `controllers/authController.js` - Business logic
- `middleware/auth.js` - JWT verification
- `routes/auth.js` - API endpoints

### Frontend Files
- `index.html` - Registration form
- `login.html` - Login form
- `profile.html` - User profile page
- `register.js` - Registration logic
- `login.js` - Login logic
- `profile.js` - Profile management logic
- `styles.css` - Styling (responsive design)

## Next Steps

1. **Deployment**: Deploy to Heroku, AWS, or your preferred platform
2. **Database**: Use MongoDB Atlas for cloud database
3. **Security**: Update JWT_SECRET and SESSION_SECRET in production
4. **Features**: Add email verification, password reset, etc.
5. **Testing**: Run automated tests with Jest

## Environment Configuration

Edit `.env` file in server folder:
```
PORT=5000
MONGODB_URI=mongodb://localhost:27017/user-registration
JWT_SECRET=change_this_to_something_secure
JWT_EXPIRE=7d
SESSION_SECRET=change_this_to_something_secure
NODE_ENV=development
```

For production, use MongoDB Atlas:
```
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/database_name
NODE_ENV=production
```

Ready to go! 🚀
