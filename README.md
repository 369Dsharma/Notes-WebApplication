# 📝 Full Stack Notes App

A modern, responsive MERN stack notes application with JWT authentication, Google OAuth, and real-time search capabilities.

## ✨ Features

- 🔐 **Secure Authentication**: JWT-based login/signup with Google OAuth support
- �� **Notes Management**: Create, read, update, delete, and pin notes
- 🏷️ **Tag System**: Organize notes with custom tags
- 🔍 **Smart Search**: Search through notes by title and content
- 📱 **Responsive Design**: Mobile-first design that works on all devices
- 🎨 **Modern UI**: Clean, intuitive interface with smooth animations
- 📧 **Email Verification**: OTP-based email verification system
- 🔒 **Secure**: Protected routes and token-based access

## 🛠️ Tech Stack

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **MongoDB** - Database
- **Mongoose** - ODM for MongoDB
- **JWT** - Authentication
- **Google OAuth** - Social login
- **SendGrid** - Email service
- **Nodemon** - Development server

### Frontend
- **React 19** - UI library
- **Vite** - Build tool
- **Tailwind CSS** - Styling framework
- **React Router** - Navigation
- **Axios** - HTTP client
- **React Modal** - Modal components
- **React Icons** - Icon library
- **Moment.js** - Date formatting

## 🚀 Quick Start

### Prerequisites
- Node.js (v18 or higher)
- MongoDB Atlas account
- Google OAuth credentials (optional)
- SendGrid account (optional)

### 1. Clone the Repository
```bash
git clone <your-repository-url>
cd Full-Stack-NotesApp
```

### 2. Backend Setup
```bash
cd Backend

# Install dependencies
npm install

# Create .env file
cp .env.example .env
# Edit .env with your configuration

# Start development server
npm start
```

### 3. Frontend Setup
```bash
cd frontend

# Install dependencies
npm install


# Start development server
npm run dev
```

### 4. Access the Application
- **Frontend**: http://localhost:5173
- **Backend**: http://localhost:8080

## ⚙️ Environment Configuration

### Backend (.env)
Create a `.env` file in the `Backend` directory:

```env
# MongoDB Connection
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/database

# JWT Configuration
ACCESS_TOKEN_SECRET=your_super_secret_jwt_key_here

# Google OAuth (Optional)
GOOGLE_CLIENT_ID=your_google_oauth_client_id

# SendGrid Email (Optional)
SENDGRID_API_KEY=your_sendgrid_api_key
SENDGRID_FROM=your_verified_sender_email@domain.com
```

### Frontend (.env)
Create a `.env` file in the `frontend` directory:

```env
# Backend API URL
VITE_API_URL=http://localhost:8080
```
## �� API Endpoints

### Authentication
- `POST /create-account` - User registration
- `POST /login` - User login
- `POST /auth/google` - Google OAuth login
- `POST /send-otp` - Send OTP for verification
- `POST /verify-otp` - Verify OTP

### Notes
- `GET /get-user` - Get user information
- `POST /add-note` - Create new note
- `GET /get-all-notes/` - Get all user notes
- `PUT /edit-note/:noteId` - Update note
- `DELETE /delete-note/:noteId` - Delete note
- `PUT //update-note-pinned/:noteId` - Pin/unpin note
- `GET /search-notes/` - Search notes