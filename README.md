# PulseMeet - Real-time Video Conferencing Application

A full-stack video conferencing application built with React, Node.js, Express, and Socket.io. Connect with people in real-time with HD video and audio. Features user authentication, meeting history, and responsive design.

**Perfect for online meetings, group discussions, and remote collaboration.**

## 🎯 Features

- **Real-time Video Conferencing**: Live video and audio streaming between users
- **User Authentication**: Secure user registration and login with bcrypt password hashing
- **Socket.io Integration**: Real-time bidirectional communication
- **Meet History**: Track and manage meeting sessions
- **Responsive UI**: Material-UI based responsive design
- **MongoDB Database**: Persistent user and meeting data storage

## 📋 Project Structure

```
├── backend/              # Express.js server
│   ├── src/
│   │   ├── app.js       # Main application entry
│   │   ├── controllers/ # Request handlers
│   │   │   ├── user.controller.js
│   │   │   └── socketManager.js
│   │   ├── models/      # MongoDB schemas
│   │   │   ├── user.model.js
│   │   │   └── meeting.model.js
│   │   └── routes/      # API routes
│   │       └── users.routes.js
│   └── package.json
│
└── frontend/            # React application
    ├── public/
    ├── src/
    │   ├── pages/       # React components
    │   │   ├── authentication.jsx
    │   │   ├── home.jsx
    │   │   ├── VideoMeet.jsx
    │   │   ├── history.jsx
    │   │   └── landing.jsx
    │   ├── contexts/    # React context
    │   │   └── AuthContext.jsx
    │   ├── utils/       # Utility functions
    │   └── styles/      # CSS modules
    └── package.json
```

## 🚀 Tech Stack

### Backend
- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: MongoDB with Mongoose
- **Real-time**: Socket.io
- **Security**: bcrypt for password hashing
- **CORS**: Cross-Origin Resource Sharing

### Frontend
- **Library**: React 18
- **UI Framework**: Material-UI (MUI)
- **HTTP Client**: Axios
- **Real-time**: Socket.io Client
- **Routing**: React Router v6

## 📦 Installation

### Prerequisites
- Node.js (v14+)
- MongoDB (local or Atlas)
- npm or yarn

### Backend Setup

```bash
cd backend
npm install

# Create .env file with your configuration
# MONGODB_URI=your_mongodb_connection_string
# PORT=5000

npm run dev  # Development with nodemon
# or
npm start    # Production
```

### Frontend Setup

```bash
cd frontend
npm install

# Start development server
npm start

# Build for production
npm run build
```

## 🔧 Environment Variables

### Backend (.env)
```env
MONGODB_URI=mongodb://localhost:27017/zoom-clone
PORT=5000
NODE_ENV=development
```

### Frontend (environment.js)
```javascript
const BACKEND_URL = 'http://localhost:5000';
```

## 📝 API Endpoints

### Authentication
- `POST /api/users/register` - Create new user
- `POST /api/users/login` - User login
- `GET /api/users/profile` - Get user profile

### Meetings
- `GET /api/meetings/history` - Get meeting history
- `POST /api/meetings` - Create new meeting
- `GET /api/meetings/:id` - Get meeting details

## 🎬 Usage

1. **Start Backend**:
   ```bash
   cd backend
   npm run dev
   ```

2. **Start Frontend**:
   ```bash
   cd frontend
   npm start
   ```

3. **Access Application**:
   Open browser and navigate to `http://localhost:3000`

4. **Sign Up/Login**:
   Create an account or login with existing credentials

5. **Start/Join Meeting**:
   Initiate a new meeting or join an existing one using meeting ID

## 🎓 Key Features Implementation

### Real-time Communication
- Socket.io events for meeting join/leave
- Live video stream coordination
- Message broadcasting

### User Management
- Secure authentication with JWT (if implemented)
- User profile management
- Session tracking

### Meeting Management
- Create/join meetings
- Track meeting history
- Meeting participants list

## 🔐 Security Features

- Password hashing with bcrypt
- CORS configuration
- Environment variable management
- Secure session handling

## 📈 Future Enhancements

- [ ] Screen sharing capability
- [ ] Recording meetings
- [ ] Chat functionality during meetings
- [ ] Meeting scheduling
- [ ] User presence indicators
- [ ] Notification system
- [ ] End-to-end encryption

## 🤝 Contributing

Feel free to fork this project and submit pull requests for any improvements.

## 📄 License

This project is licensed under the ISC License - see the LICENSE file for details.

## 👤 Author

**Anshun Andi**

## 🙏 Acknowledgments

- Socket.io for real-time communication
- MongoDB for database solutions
- Material-UI for component library
- Express.js for backend framework

---

**Status**: Active Development | **Version**: 1.0.0

