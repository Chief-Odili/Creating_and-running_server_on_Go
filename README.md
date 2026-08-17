# Creating and Running a Server on Go

A lightweight, high-performance HTTP backend server built using the Go programming language.

## 🚀 Features

- **Fast & Scalable:** Leverages Go's native net/http package and concurrency model.
- **RESTful API:** Clean routing infrastructure for standard backend operations.
- **Environment Driven:** Configuration managed via environment variables.

## 🛠️ Prerequisites

Before running this project, ensure you have the following installed:

- **Go** (version 1.20 or higher)
- **Git**

## 📦 Installation & Setup

1. **Clone the repository:**

   ```bash
   git clone git@github.com:Chief-Odili/Creating_and-running_server_on_Go.git
   cd Creating_and-running_server_on_Go
   ```

2. **Download dependencies:**
   ```bash
   go mod download
   ```

## ⚙️ Running the Server

To start the server locally in development mode, run:

```bash
go run main.go
```

The server should now be running locally at `http://localhost:8080` (or your configured port).

## 🛣️ API Endpoints

| Method | Endpoint | Description                    |
| :----- | :------- | :----------------------------- |
| `GET`  | `/`      | Health check / Welcome message |

## 🧪 Testing

To test your API endpoints using `curl`, open a new terminal window and run:

```bash
curl http://localhost:8080/
```

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.
