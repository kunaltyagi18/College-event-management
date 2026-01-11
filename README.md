# 🎓 College Event Management System

A full-stack web application for managing college events built with MERN Stack (MongoDB, Express.js, React.js, Node.js).

## 📋 Project Overview

This is a final year project that allows students to discover, register for, and organize campus events. The platform includes user authentication, event management, registration system, and a beautiful gallery showcase.

## ✨ Key Features

- 🔐 **User Authentication** - Secure login/signup with JWT
- 📅 **Event Management** - Create, update, and delete events
- 📝 **Event Registration** - Easy registration with form validation
- 🖼️ **Image Gallery** - Showcase events with dual image uploads
- ⭐ **Ratings & Reviews** - Rate and review attended events
- 🌓 **Dark Mode** - Complete dark theme support
- 📱 **Responsive Design** - Works on all devices
- 🔍 **Search & Filter** - Find events by category and keywords

## 🛠️ Tech Stack

**Frontend:**
- React.js
- Tailwind CSS
- React Router
- Axios

**Backend:**
- Node.js
- Express.js
- MongoDB
- JWT Authentication
- Multer (file uploads)

## 📁 Project Structure

```
College_event_management_Project/
├── Backend/
│   ├── controllers/      # Business logic
│   ├── models/          # Database schemas
│   ├── routes/          # API routes
│   ├── middleware/      # Auth & upload middleware
│   └── server.js        # Server entry point
│
└── Frontend/
    └── src/
        ├── components/  # Reusable components
        ├── pages/       # Page components
        ├── contexts/    # React contexts
        └── utils/       # API utilities
```

## 🚀 Installation & Setup

### Prerequisites
- Node.js (v14+)
- MongoDB
- npm or yarn

### Backend Setup

1. Navigate to Backend folder:
```bash
cd Backend
npm install
```

2. Create `.env` file:
```env
PORT=5000
MONGODB_URI=mongodb://localhost:xyz/college-events
JWT_SECRET=your_secret_key
CLIENT_URL=http://localhost:5173
```

3. Start the server:
```bash
npm start
```

### Frontend Setup

1. Navigate to Frontend folder:
```bash
cd Frontend
npm install
```

2. Create `.env` file:
```env
VITE_API_URL=http://localhost:5000/api
```

3. Start the development server:
```bash
npm run dev
```

4. Open browser at `http://localhost:5173`
   
------------NAVBAR-------------

### Home Page
Landing page with video background and feature highlights.

### Events Page
Browse all events with search and category filtering.

### Event Gallery
Showcase of past events with beautiful image grid.

### Dark Mode
Complete dark theme across all pages.

## 🔑 Main Functionalities

### For Students:
- Browse and search events
- Register for events
- View registration history
- Rate and review events
- Manage profile

### For Organizers:
- Create and manage events
- Upload event and gallery images
- View registrations
- Track attendance

### For Admin:
- Manage all events
- Approve feedback/reviews
- Handle contact inquiries

## 📊 Database Models

- **User** - Authentication and profile
- **Event** - Event details and information
- **Registration** - Event registrations
- **Feedback** - Ratings and reviews
- **Contact** - Contact form submissions

## 🌐 API Endpoints

```
Auth:        POST /api/auth/register, /login
Events:      GET/POST/PUT/DELETE /api/events
Registration: POST /api/registrations
User:        GET/PUT /api/users/profile
Feedback:    POST /api/feedback
```

## 👨‍💻 Author

**Your Name**
- Final Year Project - [Year]
- College/University Name
- Department of Computer Science

## 📝 License

This project is for educational purposes as part of final year project.

## 🙏 Acknowledgments

- Thanks to all professors and mentors
- MERN Stack community
- Open source contributors

---

**Note:** This is an academic project developed as part of final year curriculum.
