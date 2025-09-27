# 📚 Librasy Zen - Library Management System

A modern, full-stack library management system built with React, Node.js, and MongoDB. Features include user authentication, book management, QR code generation, image uploads, email notifications, and automated penalty systems.

![Librasy Zen](https://img.shields.io/badge/Librasy-Zen-blue?style=for-the-badge&logo=book)
![React](https://img.shields.io/badge/React-18.3.1-blue?style=flat&logo=react)
![Node.js](https://img.shields.io/badge/Node.js-Express-green?style=flat&logo=node.js)
![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-green?style=flat&logo=mongodb)

## ✨ Features

### 🔐 Authentication & Authorization
- **JWT-based authentication** with secure token management
- **Role-based access control** (Admin/Student)
- **Protected routes** with automatic redirects
- **Secure password hashing** with bcrypt

### 📖 Book Management
- **Complete CRUD operations** for books
- **Advanced search and filtering**
- **Book categorization** and metadata
- **ISBN validation** and management
- **Book availability tracking**

### 📱 QR Code System
- **Automatic QR code generation** for all books
- **Cloudinary integration** for QR code storage
- **Mobile-friendly QR scanning**
- **Book metadata embedded** in QR codes
- **Download and copy functionality**

### 🖼️ Image Management
- **Cloudinary integration** for book cover images
- **Automatic image optimization** and resizing
- **Drag & drop upload interface**
- **CDN delivery** for fast image loading
- **Secure image storage**

### 📧 Notification System
- **Email notifications** for book issues
- **Due date reminders** (1 day before)
- **Overdue notifications** with penalty calculations
- **Automated cron jobs** for scheduled tasks
- **Real-time frontend notifications**

### 💰 Penalty Management
- **Automatic fine calculation** (₹50/day for overdue books)
- **Real-time penalty updates**
- **Payment tracking** and history
- **Overdue book management**

### 🎨 Modern UI/UX
- **Responsive design** for all devices
- **Dark/Light theme support**
- **Beautiful animations** and transitions
- **Accessible components** with ARIA support
- **Mobile-first approach**

## 🚀 Quick Start

### Prerequisites
- **Node.js** (v16 or higher)
- **MongoDB** (Atlas or local)
- **Cloudinary account** (for image storage)
- **Email service** (Gmail recommended)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd librasy-zen-design-final
   ```

2. **Install frontend dependencies**
   ```bash
   npm install
   ```

3. **Install backend dependencies**
   ```bash
   cd backend
   npm install
   ```

4. **Set up environment variables**
   
   **Backend (.env)**:
   ```env
   # Database
   MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/librasy-zen
   
   # JWT
   JWT_SECRET=your-super-secret-jwt-key-change-this-in-production
   JWT_EXPIRE=7d
   
   # Server
   PORT=5000
   NODE_ENV=development
   
   # Cloudinary (for images and QR codes)
   CLOUDINARY_CLOUD_NAME=your-cloud-name
   CLOUDINARY_API_KEY=your-api-key
   CLOUDINARY_API_SECRET=your-api-secret
   
   # Email (for notifications)
   EMAIL_USER=your-email@gmail.com
   EMAIL_PASS=your-app-password
   ```
   
   **Frontend (.env)**:
   ```env
   VITE_API_URL=http://localhost:5000/api
   ```

5. **Run setup script**
   ```bash
   cd backend
   npm run setup
   ```

6. **Create admin user**
   ```bash
   npm run create-admin
   ```

### Development

1. **Start backend server**
   ```bash
   cd backend
   npm run dev
   ```

2. **Start frontend server** (in new terminal)
   ```bash
   npm run dev
   ```

3. **Access the application**
   - Frontend: http://localhost:5173
   - Backend API: http://localhost:5000

## 🏗️ Project Structure

```
librasy-zen-design-final/
├── backend/                    # Backend API
│   ├── config/                # Database and service configurations
│   │   ├── cloudinary.js      # Cloudinary setup
│   │   └── database.js        # MongoDB connection
│   ├── middleware/            # Custom middleware
│   │   ├── auth.js           # Authentication middleware
│   │   └── upload.js         # File upload middleware
│   ├── models/               # Database models
│   │   ├── Book.js           # Book schema
│   │   ├── Issue.js          # Book issue schema
│   │   └── User.js           # User schema
│   ├── routes/               # API routes
│   │   ├── auth.js           # Authentication routes
│   │   ├── books.js          # Book management routes
│   │   ├── issues.js         # Book issue routes
│   │   ├── qr.js             # QR code routes
│   │   └── upload.js         # File upload routes
│   ├── services/             # Business logic services
│   │   ├── cronService.js    # Scheduled tasks
│   │   ├── emailService.js   # Email notifications
│   │   ├── notificationService.js # Notification logic
│   │   └── qrService.js      # QR code generation
│   ├── server.js             # Main server file
│   └── package.json          # Backend dependencies
├── src/                      # Frontend React app
│   ├── components/           # Reusable components
│   │   ├── ui/              # shadcn/ui components
│   │   ├── AddBookDialog.tsx # Book creation dialog
│   │   ├── AdminDashboard.tsx # Admin interface
│   │   ├── AuthForm.tsx     # Authentication forms
│   │   ├── QRCodeModal.tsx  # QR code display
│   │   ├── QRScanner.tsx    # QR code scanner
│   │   └── ...              # Other components
│   ├── hooks/               # Custom React hooks
│   ├── pages/               # Page components
│   ├── services/            # API services
│   └── lib/                 # Utility functions
├── public/                  # Static assets
└── package.json            # Frontend dependencies
```

## 🔧 Configuration

### Cloudinary Setup
1. Create a [Cloudinary account](https://cloudinary.com)
2. Get your credentials from the dashboard
3. Add them to your backend `.env` file
4. Images and QR codes will be automatically uploaded

### Email Setup (Gmail)
1. Enable 2-Factor Authentication on your Gmail
2. Generate an App Password:
   - Google Account → Security → 2-Step Verification → App passwords
   - Generate password for "Mail"
3. Use the app password in your `.env` file

### MongoDB Setup
- **Atlas (Recommended)**: Create a cluster and get connection string
- **Local**: Install MongoDB and use `mongodb://localhost:27017/librasy-zen`

## 📱 Usage

### Admin Features
- **Dashboard**: Overview of library statistics
- **Book Management**: Add, edit, delete books
- **User Management**: View and manage students
- **QR Code Generation**: Generate QR codes for books
- **Issue Management**: Track book issues and returns
- **Notification Management**: Send manual notifications

### Student Features
- **Book Catalog**: Browse available books
- **Search & Filter**: Find books by title, author, category
- **My Books**: View issued books and due dates
- **Notifications**: View fines and reminders
- **QR Scanning**: Scan QR codes for book details

## 🛠️ API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/me` - Get current user
- `POST /api/auth/logout` - Logout user

### Books
- `GET /api/books` - Get all books
- `POST /api/books` - Create new book
- `GET /api/books/:id` - Get book by ID
- `PUT /api/books/:id` - Update book
- `DELETE /api/books/:id` - Delete book

### Issues
- `GET /api/issues` - Get all issues (admin)
- `POST /api/issues` - Issue book to student
- `PUT /api/issues/:id/return` - Return book
- `GET /api/issues/my-books` - Get student's books
- `GET /api/issues/notifications` - Get notifications

### QR Codes
- `POST /api/qr/generate/:bookId` - Generate QR for book
- `POST /api/qr/generate-all` - Generate QR for all books
- `GET /api/qr/book/:bookId` - Get book QR code

### Upload
- `POST /api/upload/image` - Upload image to Cloudinary
- `DELETE /api/upload/image/:publicId` - Delete image

## 🧪 Testing

### Manual Testing
1. **Authentication**: Register/login with different roles
2. **Book Management**: Add, edit, delete books
3. **QR Codes**: Generate and scan QR codes
4. **Image Upload**: Upload book cover images
5. **Notifications**: Issue books and check email notifications
6. **Penalties**: Test overdue book penalty calculations

### Test Scripts
```bash
# Test email functionality
cd backend
node test-email.js

# Test QR code generation
node test-simple-qr.js

# Test book issuing
node test-issue-book.cjs
```

## 🚀 Deployment

### Frontend (Vercel/Netlify)
1. Build the project: `npm run build`
2. Deploy the `dist` folder
3. Set environment variables in deployment platform

### Backend (Railway/Heroku)
1. Set all environment variables
2. Deploy the backend folder
3. Ensure MongoDB and Cloudinary are accessible

### Environment Variables for Production
```env
NODE_ENV=production
MONGODB_URI=your-production-mongodb-uri
JWT_SECRET=your-production-jwt-secret
CLOUDINARY_CLOUD_NAME=your-cloudinary-name
CLOUDINARY_API_KEY=your-cloudinary-key
CLOUDINARY_API_SECRET=your-cloudinary-secret
EMAIL_USER=your-production-email
EMAIL_PASS=your-production-email-password
```

## 🔍 Troubleshooting

### Common Issues

**Backend won't start:**
- Check MongoDB connection string
- Verify all environment variables are set
- Ensure port 5000 is available

**Frontend can't connect to backend:**
- Verify backend is running on port 5000
- Check CORS configuration
- Verify API URL in frontend environment

**Images not uploading:**
- Check Cloudinary credentials
- Verify file size (max 5MB)
- Check file type (images only)

**Emails not sending:**
- Verify email credentials
- Check if using app password (not regular password)
- Test with a simple email first

**QR codes not generating:**
- Check Cloudinary configuration
- Verify book data is complete
- Check server logs for errors

### Debug Commands
```bash
# Check backend logs
cd backend && npm run dev

# Test database connection
cd backend && node -e "require('./config/database.js')"

# Test email service
cd backend && node test-email.js
```

## 📊 Features Status

### ✅ Completed
- [x] User authentication and authorization
- [x] Book management (CRUD operations)
- [x] QR code generation and scanning
- [x] Image upload with Cloudinary
- [x] Email notification system
- [x] Automated penalty calculations
- [x] Responsive UI with modern design
- [x] Role-based access control
- [x] Book issuing and returning
- [x] Search and filtering
- [x] Admin dashboard
- [x] Student catalog

### 🔄 In Progress
- [ ] Advanced reporting and analytics
- [ ] Bulk book import/export
- [ ] Mobile app development
- [ ] Advanced search with filters
- [ ] Book reservation system

### 📋 Planned
- [ ] Multi-library support
- [ ] Advanced user roles
- [ ] Integration with external libraries
- [ ] Advanced notification preferences
- [ ] Payment gateway integration

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature-name`
3. Commit changes: `git commit -am 'Add feature'`
4. Push to branch: `git push origin feature-name`
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

If you encounter any issues:

1. Check the [troubleshooting section](#-troubleshooting)
2. Review the setup guides in the documentation
3. Check server logs for error messages
4. Verify all environment variables are set correctly
5. Ensure all services (MongoDB, Cloudinary, Email) are properly configured

## 🎉 Acknowledgments

- **shadcn/ui** for beautiful UI components
- **Cloudinary** for image and QR code storage
- **MongoDB Atlas** for database hosting
- **React** and **Node.js** communities for excellent documentation

---

**Librasy Zen** - Modern Library Management Made Simple 🚀📚