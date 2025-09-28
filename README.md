# 🌧️ SnackStorm - Rainy Day Snacks & Drinks Community

A full-stack web application that brings together food enthusiasts to share their favorite rainy day snacks and drinks. Built with React frontend and Node.js/Express backend, featuring user authentication, social interactions, and a beautiful responsive design.

## ✨ Features

### 🔐 User Authentication
- Secure user registration and login
- JWT-based authentication with refresh tokens
- User profiles with customizable information
- Password validation and security measures

### 🍪 Snack & Drink Sharing
- Create posts for snacks or drinks with detailed information
- Upload images with drag-and-drop functionality
- Add tags, ingredients, and preparation details
- Weather-based categorization (rainy, cloudy, stormy)
- Difficulty levels and serving information

### 💬 Social Features
- Like and comment on posts
- Follow other users
- Search and filter posts by tags, type, or weather
- User profiles with post history
- Real-time notifications with toast messages

### 🎨 Modern UI/UX
- Responsive design with Tailwind CSS
- Beautiful gradient backgrounds and animations
- Mobile-first approach
- Intuitive navigation and user experience

## 🛠️ Tech Stack

### Frontend
- **React 18** - Modern UI library
- **React Router DOM** - Client-side routing
- **Tailwind CSS** - Utility-first CSS framework
- **React Icons** - Icon library
- **React Hot Toast** - Notification system
- **Axios** - HTTP client

### Backend
- **Node.js** - JavaScript runtime
- **Express.js** - Web framework
- **MongoDB** - NoSQL database
- **Mongoose** - MongoDB object modeling
- **JWT** - JSON Web Tokens for authentication
- **Bcryptjs** - Password hashing
- **Express Validator** - Input validation
- **CORS** - Cross-origin resource sharing

## 🚀 Quick Start

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local or cloud instance)
- Git

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd Snack-Storm
   ```

2. **Install backend dependencies**
   ```bash
   cd backend
   npm install
   ```

3. **Install frontend dependencies**
   ```bash
   cd ../frontend
   npm install
   ```

4. **Environment Setup**
   
   Create a `.env` file in the backend directory:
   ```env
   MONGODB_URI=mongodb://localhost:27017/snackstorm
   PORT=5000
   JWT_SECRET=your-super-secret-jwt-key
   NODE_ENV=development
   ```

5. **Start the application**
   
   **Terminal 1 - Backend:**
   ```bash
   cd backend
   npm run dev
   ```
   
   **Terminal 2 - Frontend:**
   ```bash
   cd frontend
   npm start
   ```

6. **Access the application**
   - Frontend: http://localhost:3000
   - Backend API: http://localhost:5000



## 🎯 Key Features Explained

### User Management
- Secure registration with email validation
- Password strength requirements
- Profile customization with bio and preferences
- Follow/unfollow system for social interaction

### Post Creation
- Rich form with image upload support
- Tag system for better categorization
- Weather-based filtering
- Ingredient lists and preparation details
- Difficulty and serving information

### Social Interactions
- Like system with real-time updates
- Comment functionality
- User following system
- Search and filter capabilities

## 🔧 Development

### Available Scripts

**Backend:**
- `npm start` - Start production server
- `npm run dev` - Start development server with nodemon

**Frontend:**
- `npm start` - Start development server
- `npm run build` - Build for production
- `npm test` - Run tests


------------------------------------------------------------------------------------------------------

**Happy Snacking! 🍪☕**
