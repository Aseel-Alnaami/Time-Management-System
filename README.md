
# Time Management System

A full-stack Time Management System built using ASP.NET Core Web API, Angular, Entity Framework Core, and SQL Server.

## Technologies

### Backend

- ASP.NET Core Web API
- Entity Framework Core – Code First
- SQL Server
- JWT Authentication
- BCrypt
- Swagger

### Frontend

- Angular
- TypeScript
- Reactive Forms
- Angular Routing
- API Integration

## Features

### Admin

- Login as Admin
- View customers
- Add customers
- Delete customers
- Cannot manage categories or actions

### Customer

- Login as Customer
- Manage their own categories
- Manage their own action items
- Cannot view another customer's data
- Cannot add or remove customers

## Project Structure

```text
Time-Management-System/
├── Backend/
├── Frontend/
└── README.md
```

## Backend Setup

1. Open the Backend folder:

```bash
cd Backend
```

2. Update the SQL Server connection string in `appsettings.json`.

3. Restore packages and create the database:

```bash
dotnet restore
dotnet ef database update
```

4. Run the API:

```bash
dotnet run
```

## Swagger

After running the backend, open:

```text
https://localhost:PORT/swagger
```

To test protected endpoints:

1. Log in through the login endpoint.
2. Copy the JWT token.
3. Click **Authorize** in Swagger.
4. Enter:

```text
 YOUR_TOKEN
```

## Frontend Setup

1. Open the Frontend folder:

```bash
cd Frontend
```

2. Install packages:

```bash
npm install
```

3. Run Angular:

```bash
ng serve
```

4. Open:

```text
http://localhost:4200
```

Make sure the API URL in Angular matches the backend URL.

## Database Migrations

The Entity Framework Core migration files are included in:

```text
Backend/Migrations
```

Use the following command to create the database:

```bash
dotnet ef database update
```

## Test Account

### Admin

```text
Email: aseelalnaami1@gmail.com
Password: 12345
```

The Admin can create a Customer account from the Customer Management page.

## Author

**Aseel Al-Naami**
