# Project Management System (Trello/Jira Clone)

A full-featured project management system built with NestJS, featuring real-time collaboration, task management, and team coordination.

## 🚀 Features

### Core Functionality
- **RESTful API** - Complete REST API for all operations
- **WebSocket Notifications** - Real-time updates using Socket.io
- **Real-time Collaboration** - Live updates across all connected clients
- **File Upload** - Task attachments and file management
- **Background Jobs** - Email notifications and reminders using job queues

### Entities & Data Model
- **Users** - User management and authentication
- **Boards** - Project boards for organizing work
- **Columns** - Board columns (e.g., To Do, In Progress, Done)
- **Tasks** - Individual tasks with details and assignments
- **Comments** - Task comments and discussions

## 🏗️ Architecture

This project demonstrates deep understanding of:
- **Data Modeling** - Complex entity relationships and associations
- **Real-time Systems** - WebSocket integration for live updates
- **Background Processing** - Asynchronous job processing
- **File Management** - Upload and storage handling
- **API Design** - RESTful principles and best practices

## 📋 Tech Stack

- **Framework**: NestJS
- **Database**: (To be configured)
- **Real-time**: Socket.io
- **File Upload**: Multer
- **Background Jobs**: Bull Queue / BullMQ
- **Authentication**: JWT / Passport
- **Email**: Nodemailer

## 🛠️ Installation

```bash
# Install dependencies
npm install

# Setup environment variables
cp .env.example .env

# Run database migrations
npm run migration:run

# Start development server
npm run start:dev
```

## 📁 Project Structure

```
src/
├── auth/           # Authentication module
├── users/          # User management
├── boards/         # Board management
├── columns/        # Column management
├── tasks/          # Task management
├── comments/       # Comment system
├── uploads/        # File upload handling
├── jobs/           # Background jobs
├── websocket/      # WebSocket gateway
└── common/         # Shared utilities
```

## 🔌 API Endpoints

### Authentication
- `POST /auth/register` - Register new user
- `POST /auth/login` - User login
- `POST /auth/refresh` - Refresh token

### Boards
- `GET /boards` - List all boards
- `POST /boards` - Create board
- `GET /boards/:id` - Get board details
- `PUT /boards/:id` - Update board
- `DELETE /boards/:id` - Delete board

### Columns
- `GET /boards/:boardId/columns` - List columns
- `POST /boards/:boardId/columns` - Create column
- `PUT /columns/:id` - Update column
- `DELETE /columns/:id` - Delete column

### Tasks
- `GET /columns/:columnId/tasks` - List tasks
- `POST /columns/:columnId/tasks` - Create task
- `GET /tasks/:id` - Get task details
- `PUT /tasks/:id` - Update task
- `DELETE /tasks/:id` - Delete task
- `POST /tasks/:id/move` - Move task to another column

### Comments
- `GET /tasks/:taskId/comments` - List comments
- `POST /tasks/:taskId/comments` - Create comment
- `PUT /comments/:id` - Update comment
- `DELETE /comments/:id` - Delete comment

### Attachments
- `POST /tasks/:taskId/attachments` - Upload attachment
- `GET /attachments/:id` - Download attachment
- `DELETE /attachments/:id` - Delete attachment

## 🔔 WebSocket Events

### Client → Server
- `join:board` - Join a board room
- `leave:board` - Leave a board room
- `task:create` - Create task (real-time)
- `task:update` - Update task (real-time)
- `task:move` - Move task (real-time)
- `comment:create` - Create comment (real-time)

### Server → Client
- `board:updated` - Board changes
- `column:created` - New column
- `column:updated` - Column changes
- `column:deleted` - Column removed
- `task:created` - New task
- `task:updated` - Task changes
- `task:moved` - Task moved
- `task:deleted` - Task removed
- `comment:created` - New comment
- `comment:updated` - Comment changes

## 📧 Background Jobs

- **Email Notifications** - Task assignments, mentions, updates
- **Reminders** - Scheduled task reminders
- **Reports** - Periodic board reports

## 🔐 Security

- JWT-based authentication
- Role-based access control (RBAC)
- Input validation and sanitization
- File upload security
- Rate limiting

## 🧪 Testing

```bash
# Unit tests
npm run test

# E2E tests
npm run test:e2e

# Test coverage
npm run test:cov
```

## 📝 Environment Variables

```env
# Database
DATABASE_URL=

# JWT
JWT_SECRET=
JWT_EXPIRES_IN=

# File Upload
MAX_FILE_SIZE=
UPLOAD_DEST=

# Email
SMTP_HOST=
SMTP_PORT=
SMTP_USER=
SMTP_PASS=

# Redis (for Bull Queue)
REDIS_HOST=
REDIS_PORT=
```

## 🚦 Getting Started

1. Clone the repository
2. Install dependencies
3. Configure environment variables
4. Run database migrations
5. Start the development server
6. Access the API at `http://localhost:3000`

## 📚 Documentation

API documentation available at `/api/docs` (Swagger)

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is licensed under the MIT License.

