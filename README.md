# 📱 Social Media App

> A modern, full-stack social media platform with AI-powered caption generation and seamless image management.

[![Node.js](https://img.shields.io/badge/node-%3E%3D14-brightgreen)](https://nodejs.org/)
[![Express.js](https://img.shields.io/badge/express-5.2.1-blue)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/mongodb-connected-success)](https://www.mongodb.com/)
[![License](https://img.shields.io/badge/license-ISC-blue)](#license)

## 📋 Table of Contents

- [About](#about)
- [Features](#features)
- [Problems Solved](#problems-solved)
- [Tech Stack](#tech-stack)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [API Routes](#api-routes)
- [Contributing](#contributing)
- [License](#license)

## 🎯 About

Social Media App is a full-stack web application that allows users to share moments with AI-generated captions. Unlike traditional social media platforms where users manually write captions, this app leverages Google's Gemini AI to automatically generate witty, engaging captions for posted images. Posts are stored with secure authentication, and images are efficiently served through ImageKit's CDN infrastructure.

This project demonstrates best practices in modern web development including:
- Secure authentication with JWT and bcrypt
- Server-side image processing and optimization
- AI integration for enhanced user experience
- Session management with EJS templating
- RESTful API design principles

## ✨ Features

### 🔐 User Authentication
- **User Registration**: Create new accounts with email and username
- **Secure Login**: Password hashing with bcrypt and JWT token-based sessions
- **Session Management**: Persistent sessions using cookies and JWT tokens
- **Protected Routes**: Middleware-protected endpoints for authenticated users only

### 📸 Post Management
- **Create Posts**: Upload images with automatic AI caption generation
- **Update Posts**: Edit existing posts and captions
- **Delete Posts**: Remove posts with authorization checks
- **View Feed**: Browse all posts from community members

### 🤖 AI-Powered Features
- **Automatic Caption Generation**: Uses Google Gemini 2.5 Flash AI to generate Instagram-style captions
- **Smart Captions**: Includes emojis, hashtags, and witty content (under 50 words)
- **Context-Aware**: AI analyzes image content to create relevant captions

### 🖼️ Image Management
- **ImageKit CDN Integration**: Fast, optimized image delivery worldwide
- **Memory Storage**: Efficient in-memory file handling during upload
- **Image Optimization**: Automatic image compression and formatting

### 👤 User Profiles
- **Profile Management**: View user information and posted content
- **Avatar Support**: Default and custom user avatars
- **Post History**: Organized view of all user posts

## 🚀 Problems Solved

### 1. **Caption Writing Fatigue**
   - **Problem**: Users spend time manually crafting captions for social media posts
   - **Solution**: AI automatically generates engaging, platform-optimized captions with emojis and hashtags

### 2. **Image Storage Complexity**
   - **Problem**: Managing image uploads, storage, and CDN delivery is complex and expensive
   - **Solution**: ImageKit integration handles all image hosting, optimization, and global CDN distribution

### 3. **Security Vulnerabilities**
   - **Problem**: Plain-text passwords and insecure session management
   - **Solution**: Bcrypt password hashing and JWT-based authentication with secure cookie storage

### 4. **Scalability Issues**
   - **Problem**: Local file storage doesn't scale with user growth
   - **Solution**: CDN-based image storage ensures fast delivery and reduced server load

### 5. **User Experience Friction**
   - **Problem**: Complex authentication flows and slow image loading
   - **Solution**: Streamlined auth process and instant image loading through CDN

## 🛠️ Tech Stack

### Backend
- **Runtime**: Node.js
- **Framework**: Express.js 5.2.1
- **Database**: MongoDB with Mongoose 9.0.2
- **Authentication**: JWT (jsonwebtoken 9.0.3)
- **Password Security**: Bcrypt 6.0.0
- **Session Management**: express-session 1.18.2
- **Logging**: Morgan 1.10.1

### Frontend
- **Template Engine**: EJS 3.1.10
- **CSS**: Custom CSS styling
- **Client-Side**: Vanilla JavaScript

### External Services
- **AI**: Google Gemini 2.5 Flash (@google/genai 1.34.0)
- **Image CDN**: ImageKit 6.0.0
- **Configuration**: dotenv 17.2.3

### Development Tools
- **File Upload**: Multer 2.0.2
- **Dev Server**: Nodemon 3.1.11
- **Flash Messages**: connect-flash 0.1.1
- **Cookie Parser**: cookie-parser 1.4.7

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v14 or higher)
- **npm** (v6 or higher)
- **MongoDB** (local or Atlas cloud)
- **Git**

### Required API Keys
- Google AI Studio API Key (for Gemini)
- ImageKit Account (Public Key, Private Key, URL Endpoint)

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/sunny1074/Social-media-app.git
cd Social-media-app
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Create Environment File

Create a `.env` file in the root directory:

```env
# Server Configuration
PORT=8080

# Database
MONGO_URL=mongodb+srv://<username>:<password>@<cluster>.mongodb.net/social-media-app?retryWrites=true&w=majority

# JWT Configuration
JWT_SECRET=your_jwt_secret_key_here

# ImageKit Configuration
public_key=your_imagekit_public_key
private_key=your_imagekit_private_key
urlEndPoint=https://ik.imagekit.io/your_account_id

# Google AI Configuration
aiApiKey=your_google_ai_api_key
```

### 4. Start the Server

```bash
npm start
```

Or with automatic restart on file changes:

```bash
npx nodemon server.js
```

The app will be available at `http://localhost:8080`

## ⚙️ Configuration

### Environment Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `PORT` | Server port | 8080 |
| `MONGO_URL` | MongoDB connection string | `mongodb+srv://...` |
| `JWT_SECRET` | Secret key for JWT signing | `your_secret_key` |
| `public_key` | ImageKit public key | `your_public_key` |
| `private_key` | ImageKit private key | `your_private_key` |
| `urlEndPoint` | ImageKit URL endpoint | `https://ik.imagekit.io/...` |
| `aiApiKey` | Google Gemini API key | `your_api_key` |

### Setting Up External Services

#### MongoDB Setup
1. Create account at [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
2. Create a cluster and database
3. Get connection string and add to `.env`

#### Google AI Setup
1. Visit [Google AI Studio](https://aistudio.google.com)
2. Create API key
3. Add to `.env` as `aiApiKey`

#### ImageKit Setup
1. Sign up at [ImageKit.io](https://imagekit.io)
2. Get your Public Key, Private Key, and URL Endpoint
3. Add to `.env` file

## 📖 Usage

### 1. Register a New Account
- Navigate to `/user/register`
- Enter username, email, and password
- Credentials are validated and password is hashed with bcrypt

### 2. Login
- Go to `/user/login`
- Enter your email and password
- JWT token is created and stored in cookies

### 3. Create a Post
- Click "Create Post" on home page
- Select an image
- Submit the form
- AI automatically generates caption
- Post appears on your profile and home feed

### 4. Update a Post
- Navigate to your profile
- Click edit on any post
- Modify content and save

### 5. Delete a Post
- Go to your profile
- Click delete on post
- Post is removed from database

### 6. View Profile
- Click "Profile" in navigation
- See all your posts and user information

## 📁 Project Structure

```
Social-media-app/
├── public/                          # Static files
│   ├── css/
│   │   └── style.css               # Stylesheet
│   └── js/
│       └── script.js               # Client-side scripts
├── src/
│   ├── app.js                      # Express app configuration
│   ├── server.js                   # Entry point
│   ├── config/
│   │   └── config.js               # Environment configuration
│   ├── controllers/                # Route handlers
│   │   ├── auth.controller.js      # Index & About pages
│   │   ├── post.controller.js      # Post CRUD operations
│   │   └── user.controller.js      # Auth & Profile management
│   ├── db/
│   │   └── db.js                   # MongoDB connection
│   ├── middleware/
│   │   └── protected.js            # JWT authentication middleware
│   ├── models/                     # MongoDB schemas
│   │   ├── post.model.js           # Post schema
│   │   └── user.model.js           # User schema
│   ├── routes/                     # API routes
│   │   ├── auth.router.js          # Public routes
│   │   ├── post.routes.js          # Post endpoints
│   │   └── user.router.js          # User endpoints
│   ├── services/                   # External service integration
│   │   ├── ai.service.js           # Google Gemini AI
│   │   └── imagekit.service.js     # ImageKit CDN
│   └── views/                      # EJS templates
│       ├── home.ejs                # Home feed
│       ├── login.ejs               # Login page
│       ├── register.ejs            # Registration page
│       ├── createPost.ejs          # Post creation form
│       ├── postUpdate.ejs          # Post editing
│       ├── userProfile.ejs         # User profile page
│       ├── about.ejs               # About page
│       └── partial/                # Reusable components
│           ├── header.ejs
│           ├── footer.ejs
│           ├── post.ejs
│           └── tools.ejs
├── .env                            # Environment variables
├── package.json                    # Dependencies & scripts
└── README.md                       # This file
```

## 🔌 API Routes

### Authentication Routes (`/user`)
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|:-------------:|
| GET | `/login` | Show login form | ❌ |
| POST | `/login` | Process login | ❌ |
| GET | `/register` | Show registration form | ❌ |
| POST | `/register` | Create new user | ❌ |
| GET | `/profile` | View user profile | ✅ |
| GET | `/logout` | Logout user | ✅ |

### Post Routes (`/post`)
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|:-------------:|
| GET | `/createpost` | Show post creation form | ✅ |
| POST | `/createpost` | Create new post | ✅ |
| GET | `/update/:postId` | Show post update form | ✅ |
| POST | `/update/:postId` | Update post | ✅ |
| GET | `/delete/:postId` | Delete post | ✅ |

### Public Routes (`/`)
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|:-------------:|
| GET | `/` | Home feed | ❌ |
| GET | `/about` | About page | ❌ |

## 🔒 Security Features

- **Password Hashing**: Bcrypt with salt rounds
- **JWT Authentication**: Secure token-based sessions
- **Authorization Checks**: Users can only modify their own posts
- **Protected Routes**: Middleware validates JWT before accessing protected endpoints
- **Secure Cookies**: HTTPOnly cookies for token storage
- **Input Validation**: Server-side validation on all inputs
- **Environment Variables**: Sensitive credentials stored securely

## 🚦 Getting Started Quick Start

```bash
# 1. Clone repository
git clone https://github.com/sunny1074/Social-media-app.git
cd Social-media-app

# 2. Install dependencies
npm install

# 3. Set up environment variables
# Create .env with all required variables

# 4. Start application
npm start

# 5. Open browser
# Navigate to http://localhost:8080
```

## 📝 Sample User Flow

1. **Sign Up** → Provide username, email, password
2. **Login** → Receive JWT token in cookies
3. **Create Post** → Upload image → AI generates caption → Post created
4. **View Feed** → See all posts from all users
5. **Manage Posts** → Edit or delete your posts
6. **Logout** → Session cleared, token removed

## 🤝 Contributing

Contributions are welcome! Here's how to get started:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📋 License

This project is licensed under the ISC License - see the [package.json](package.json) file for details.

---

## 📧 Contact & Support

Created by [@sunny1074](https://github.com/sunny1074)

For support, email sunny@example.com or open an issue on GitHub.

## 🙏 Acknowledgments

- [Google Gemini AI](https://deepmind.google/technologies/gemini/) for AI caption generation
- [ImageKit](https://imagekit.io) for image optimization and CDN
- [Express.js](https://expressjs.com/) community
- [MongoDB](https://www.mongodb.com/) for reliable database

---

**Happy coding! 🚀**