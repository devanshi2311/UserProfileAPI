# UserProfile API

A RESTful API service for managing user profiles built with ASP.NET Core 8.0.

## Features

- CRUD operations for user management
- Token-based authentication middleware
- Request/Response logging
- Global exception handling
- Input validation for email and required fields

## Tech Stack

- **.NET 8.0** - ASP.NET Core Web API
- **C#** - Backend development
- **Minimal APIs** - Lightweight API framework

## Getting Started

### Prerequisites

- .NET 8.0 SDK or later
- Visual Studio 2022 / VS Code / Rider

### Installation

1. Clone the repository
```bash
git clone https://github.com/yourusername/UserProfileAPI.git
cd UserProfileAPI
```

2. Restore dependencies
```bash
dotnet restore
```

3. Run the application
```bash
dotnet run
```

The API will be available at `http://localhost:5055`

## API Endpoints

### Authentication
All endpoints require an Authorization header:
```
Authorization: Bearer valid-token
```

### Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/users` | Get all users |
| GET | `/api/users/{id}` | Get user by ID |
| POST | `/api/users` | Create a new user |
| PUT | `/api/users/{id}` | Update a user |
| DELETE | `/api/users/{id}` | Delete a user |
| GET | `/api/test-exception` | Test exception handling |

## Testing

### Using cURL

**Get all users:**
```bash
curl -X GET http://localhost:5055/api/users -H "Authorization: Bearer valid-token"
```

**Create a user:**
```bash
curl -X POST http://localhost:5055/api/users \
  -H "Authorization: Bearer valid-token" \
  -H "Content-Type: application/json" \
  -d '{"name":"John Doe","email":"john.doe@example.com"}'
```

**Update a user:**
```bash
curl -X PUT http://localhost:5055/api/users/1 \
  -H "Authorization: Bearer valid-token" \
  -H "Content-Type: application/json" \
  -d '{"name":"Jane Doe","email":"jane.doe@example.com"}'
```

**Delete a user:**
```bash
curl -X DELETE http://localhost:5055/api/users/1 -H "Authorization: Bearer valid-token"
```

## Project Structure

```
UserProfileAPI/
├── Program.cs              # Application entry point and API endpoints
├── appsettings.json        # Configuration settings
├── UserProfileAPI.csproj   # Project file
└── test-api.http          # HTTP test requests
```

## License

This project is for educational purposes.
