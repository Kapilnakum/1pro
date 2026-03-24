# User Registration System

A complete full-stack user registration, authentication, and profile management system built with Node.js, Express, MongoDB, and vanilla JavaScript.

## Features

- ✅ User Registration with validation
- ✅ Secure password hashing with bcryptjs
- ✅ User Login with JWT authentication
- ✅ Session management
- ✅ User Profile page with edit functionality
- ✅ Logout functionality
- ✅ Responsive design
- ✅ Client-side validation
- ✅ Server-side validation

## Tech Stack

### Backend
- **Node.js** - JavaScript runtime
- **Express.js** - Web application framework
- **MongoDB** - NoSQL database
- **Mongoose** - MongoDB object modeling
- **bcryptjs** - Password hashing
- **jsonwebtoken** - JWT authentication
- **express-session** - Session management
- **CORS** - Cross-Origin Resource Sharing

### Frontend
- **HTML5** - Markup
- **CSS3** - Styling and responsive design
- **Vanilla JavaScript** - Client-side logic

## Project Structure

```
project/
├── server/
│   ├── config/
│   │   └── db.js              # MongoDB connection
│   ├── controllers/
│   │   └── authController.js  # Authentication logic
│   ├── middleware/
│   │   └── auth.js            # JWT and session middleware
│   ├── models/
│   │   └── User.js            # User schema and methods
│   ├── routes/
│   │   └── auth.js            # Authentication routes
│   ├── .env                   # Environment variables
│   ├── .gitignore
│   ├── package.json
│   └── server.js              # Main server file
│
└── client/
    ├── index.html             # Registration page
    ├── login.html             # Login page
    ├── profile.html           # User profile page
    ├── styles.css             # Styling for all pages
    ├── register.js            # Registration logic
    ├── login.js               # Login logic
    └── profile.js             # Profile and logout logic
```

## Installation & Setup

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local or Atlas)
- npm or yarn

### Backend Setup

1. Navigate to the server directory:
   ```bash
   cd server
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a `.env` file with your configuration:
   ```
   PORT=5000
   MONGODB_URI=mongodb://localhost:27017/user-registration
   JWT_SECRET=your_jwt_secret_key_change_this_in_production
   JWT_EXPIRE=7d
   SESSION_SECRET=your_session_secret_key_change_this
   NODE_ENV=development
   ```

4. Start MongoDB service:
   ```bash
   # For Windows (if MongoDB is installed)
   mongod
   
   # For macOS (if using Homebrew)
   brew services start mongodb-community
   ```

5. Start the server:
   ```bash
   npm run dev
   ```
   Server will run on `http://localhost:5000`

### Frontend Setup

1. Navigate to the client directory:
   ```bash
   cd client
   ```

2. Start a local server (use any of the following):
   ```bash
   # Using Python 3
   python -m http.server 3000
   
   # Using Node.js http-server
   npx http-server -p 3000
   
   # Using PHP
   php -S localhost:3000
   ```

3. Open your browser and navigate to `http://localhost:3000`

## API Endpoints

### Authentication Routes

#### Register User
- **Endpoint**: `POST /api/auth/register`
- **Body**:
  ```json
  {
    "firstName": "John",
    "lastName": "Doe",
    "email": "john@example.com",
    "password": "password123",
    "passwordConfirm": "password123"
  }
  ```
- **Response**: User object with JWT token

#### Login User
- **Endpoint**: `POST /api/auth/login`
- **Body**:
  ```json
  {
    "email": "john@example.com",
    "password": "password123"
  }
  ```
- **Response**: User object with JWT token

#### Get Current User
- **Endpoint**: `GET /api/auth/me`
- **Headers**: `Authorization: Bearer <token>`
- **Response**: User profile information

#### Update Profile
- **Endpoint**: `PUT /api/auth/updateprofile`
- **Headers**: `Authorization: Bearer <token>`
- **Body**:
  ```json
  {
    "firstName": "John",
    "lastName": "Doe",
    "phoneNumber": "+1234567890",
    "bio": "User bio"
  }
  ```
- **Response**: Updated user object

#### Logout
- **Endpoint**: `POST /api/auth/logout`
- **Response**: Success message

## Usage

### Registration Flow
1. Navigate to `http://localhost:3000`
2. Fill in the registration form with:
   - First Name
   - Last Name
   - Email
   - Password (minimum 6 characters)
   - Confirm Password
3. Click "Register"
4. Upon success, you'll be redirected to the profile page

### Login Flow
1. Navigate to `http://localhost:3000/login.html`
2. Enter your email and password
3. Click "Login"
4. You'll be redirected to the profile page

### Profile Management
1. View your profile information
2. Click "Edit Profile" to modify your details
3. Update your information and click "Save Changes"
4. Click "Logout" to terminate your session

## Security Features

- **Password Hashing**: Passwords are hashed using bcryptjs with 10 salt rounds
- **JWT Tokens**: Secure token-based authentication with expiration
- **Session Management**: Server-side session storage
- **Input Validation**: Both client-side and server-side validation
- **CORS Configuration**: Restricted to specific origin
- **HTTPS Ready**: Secure cookie settings for production

## Data Validation

### Registration Validation
- First Name: Required, max 50 characters
- Last Name: Required, max 50 characters
- Email: Required, valid email format, unique in database
- Password: Required, minimum 6 characters
- Password Confirmation: Must match password

### Password Requirements
- Minimum 6 characters
- Hashed with bcryptjs before storage

## Testing

### Manual Testing
1. Test registration with valid/invalid data
2. Test login with correct/incorrect credentials
3. Test profile viewing and editing
4. Test logout functionality
5. Test session management across browser refresh

### Automated Testing (Future)
Unit tests and integration tests can be added using Jest or Mocha

## Production Deployment

Before deploying to production:

1. Change all secrets in `.env`
2. Set `NODE_ENV=production`
3. Configure CORS with your domain
4. Use MongoDB Atlas or a managed database
5. Enable HTTPS
6. Configure environment variables on your hosting platform

## Troubleshooting

### MongoDB Connection Error
- Ensure MongoDB service is running
- Check connection string in `.env`
- Verify network connectivity

### CORS Errors
- Check origin in CORS configuration
- Ensure client is running on `http://localhost:3000`

### Token Expired
- Login again to get a new token
- Check JWT_EXPIRE setting in `.env`

### Password Hashing Issues
- Ensure bcryptjs is installed
- Verify password comparison logic

## Future Enhancements

- [ ] Email verification
- [ ] Password reset functionality
- [ ] Two-factor authentication
- [ ] OAuth integration (Google, GitHub)
- [ ] Profile picture upload
- [ ] User dashboard
- [ ] Admin panel
- [ ] Activity logging
- [ ] User roles and permissions

## License

MIT

## Support

For issues and questions, please create an issue in the repository.
