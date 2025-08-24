# Chat App - Go Backend

A real-time chat application backend built with Go.

## 🚀 Current Status

This project currently provides a basic HTTP server foundation that will be extended into a full-featured chat application.

## ✨ Features

### Current
- Basic HTTP server setup
- Simple request handling
- Lightweight and fast

### Planned
- Real-time messaging with WebSockets
- User authentication and authorization
- Multiple chat rooms/channels
- Message persistence
- File sharing capabilities
- User presence indicators
- Message history
- RESTful API endpoints

## 🛠 Technology Stack

- **Language**: Go 1.25.0
- **Web Framework**: Native net/http package
- **Future additions**: WebSocket support, Database integration

## 📋 Prerequisites

- Go 1.25.0 or later
- Git (for cloning the repository)

## 🏃‍♂️ Quick Start

### 1. Clone the repository
```bash
git clone <repository-url>
cd chatapp
```

### 2. Install dependencies
```bash
go mod tidy
```

### 3. Run the server
```bash
go run main.go
```

### 4. Test the server
Open your browser and navigate to `http://localhost:8080`

You should see: "Hello, Go Backend!"

## 🔧 Development

### Project Structure
```
chatapp/
├── go.mod          # Go module definition
├── main.go         # Main application entry point
└── README.md       # Project documentation
```

### Running in Development Mode
```bash
# Run with auto-reload (install air first: go install github.com/cosmtrek/air@latest)
air

# Or run normally
go run main.go
```

### Building for Production
```bash
# Build binary
go build -o chatapp main.go

# Run the binary
./chatapp
```

## 🌐 API Endpoints

### Current Endpoints
- `GET /` - Basic health check endpoint

### Planned Endpoints
- `POST /api/auth/login` - User authentication
- `POST /api/auth/register` - User registration
- `GET /api/rooms` - Get available chat rooms
- `POST /api/rooms` - Create new chat room
- `GET /api/rooms/:id/messages` - Get room messages
- `WebSocket /ws` - Real-time messaging

## 🔒 Environment Variables

Create a `.env` file in the root directory:

```env
PORT=8080
JWT_SECRET=your-secret-key
DB_CONNECTION_STRING=your-database-url
```

## 🧪 Testing

```bash
# Run tests
go test ./...

# Run tests with coverage
go test -cover ./...
```

## 📝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🤝 Support

If you have any questions or need help, please open an issue on GitHub.

## 🗺 Roadmap

- [ ] WebSocket integration for real-time messaging
- [ ] User authentication system
- [ ] Database integration (PostgreSQL/MongoDB)
- [ ] Chat rooms/channels functionality
- [ ] File upload and sharing
- [ ] Message encryption
- [ ] Mobile app development
- [ ] Docker containerization
- [ ] CI/CD pipeline setup

---

**Note**: This is an active development project. Features and APIs may change as the application evolves.
