# Microsoft Entra ID Authentication Project - Complete Architecture Guide

## 🏗️ Architecture Overview

This document provides a comprehensive overview of the Microsoft Entra ID authentication project architecture, including all components, their interactions, and the complete approach to building a secure, role-based CRUD application.

## 📋 Table of Contents

1. [System Architecture](#system-architecture)
2. [Technology Stack](#technology-stack)
3. [Project Structure](#project-structure)
4. [Authentication Flow](#authentication-flow)
5. [API Architecture](#api-architecture)
6. [Database Design](#database-design)
7. [Security Model](#security-model)
8. [Deployment Architecture](#deployment-architecture)
9. [Development Workflow](#development-workflow)
10. [Testing Strategy](#testing-strategy)

## 🎯 System Architecture

### High-Level Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                           Microsoft Entra ID                                   │
│                         (Identity Provider)                                    │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐                │
│  │   App Roles     │  │   Users         │  │   Permissions   │                │
│  │   • Admin       │  │   • User1       │  │   • Read        │                │
│  │   • User        │  │   • User2       │  │   • Create      │                │
│  └─────────────────┘  └─────────────────┘  │   • Update      │                │
│                                            │   • Delete      │                │
│                                            └─────────────────┘                │
└─────────────────────┬───────────────────────────────────────────────────────────┘
                      │ OAuth 2.0 / OpenID Connect
                      │ JWT Tokens
        ┌─────────────┼─────────────┐
        │             │             │
┌───────▼──────┐ ┌───▼────┐ ┌──────▼──────┐
│   Blazor     │ │  WPF   │ │  Core API   │
│  Web App     │ │ Desktop│ │             │
│              │ │   App  │ │             │
│ • SSO Login  │ │• MSAL  │ │• JWT        │
│ • Token Mgmt │ │• Token │ │  Validation │
│ • CRUD UI    │ │• CRUD  │ │• Role       │
│ • Role-Based │ │  UI    │ │  Checking   │
│   Access     │ │• Role- │ │• CRUD       │
│              │ │  Based │ │  Operations │
│              │ │  Access│ │• Repository │
└──────────────┘ └────────┘ │   Pattern   │
                            │• Dapper     │
                            │  ORM        │
                            └──────┬──────┘
                                   │ SQL Queries
                            ┌──────▼──────┐
                            │ SQL Server  │
                            │ Database    │
                            │             │
                            │ • Values    │
                            │   Table     │
                            │ • Audit     │
                            │   Fields    │
                            │ • Soft      │
                            │   Delete    │
                            └─────────────┘
```

### Component Interactions

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Client Apps   │    │   Core API      │    │   Database      │
│                 │    │                 │    │                 │
│ ┌─────────────┐ │    │ ┌─────────────┐ │    │ ┌─────────────┐ │
│ │ Auth        │◄┼────┼►│ Auth        │ │    │ │ Values      │ │
│ │ Service     │ │    │ │ Middleware  │ │    │ │ Table       │ │
│ └─────────────┘ │    │ └─────────────┘ │    │ └─────────────┘ │
│                 │    │                 │    │                 │
│ ┌─────────────┐ │    │ ┌─────────────┐ │    │                 │
│ │ API         │◄┼────┼►│ CRUD        │◄┼────┼─────────────────┘
│ │ Service     │ │    │ │ Endpoints   │ │    │
│ └─────────────┘ │    │ └─────────────┘ │    │
│                 │    │                 │    │
│ ┌─────────────┐ │    │ ┌─────────────┐ │    │
│ │ UI          │ │    │ ┌─────────────┐ │    │
│ │ Components  │ │    │ │ Repository  │ │    │
│ └─────────────┘ │    │ │ Layer       │ │    │
└─────────────────┘    │ └─────────────┘ │    │
                       │                 │    │
                       │ ┌─────────────┐ │    │
                       │ │ DAL         │ │    │
                       │ │ (Dapper)    │ │    │
                       │ └─────────────┘ │    │
                       └─────────────────┘    │
```

## 🛠️ Technology Stack

### Backend Technologies
- **.NET 8.0**: Latest framework with minimal APIs
- **Microsoft Entra ID**: Enterprise identity and access management
- **JWT Bearer Authentication**: Token-based security
- **Dapper ORM**: High-performance data access
- **SQL Server**: Relational database
- **Swagger/OpenAPI**: API documentation and testing

### Frontend Technologies
- **Blazor Server**: Server-side web application
- **WPF**: Windows desktop application
- **MSAL.NET**: Microsoft Authentication Library
- **Bootstrap**: UI framework for web app
- **HttpClient**: API communication

### Development & Deployment
- **Visual Studio 2022**: Development environment
- **Azure App Service**: Web API hosting
- **Azure Static Web Apps**: Blazor app hosting
- **Azure SQL Database**: Production database
- **Azure CLI**: Deployment automation

## 📁 Project Structure

### Solution Architecture
```
ProjectName.sln
├── ProjectName.Core.API/              # Web API Project
│   ├── Controllers/                   # API Controllers (if using MVC)
│   ├── Program.cs                     # Application entry point
│   ├── appsettings.json              # Configuration
│   └── Scripts/                      # Database scripts
│       └── CreateDatabase.sql        # Database setup
│
├── ProjectName.Common.Entities/       # Shared Data Models
│   ├── Value.cs                      # Main entity model
│   ├── CreateValueRequest.cs         # DTOs
│   └── UpdateValueRequest.cs         # DTOs
│
├── ProjectName.Common.Services/       # Shared Services
│   ├── IApiService.cs                # API service interface
│   └── ApiService.cs                 # API service implementation
│
├── ProjectName.Core.DAL/              # Data Access Layer
│   ├── DatabaseConnection.cs         # Database connection management
│   └── IDatabaseConnection.cs        # Connection interface
│
├── ProjectName.Core.Repository/       # Repository Pattern
│   ├── IValuesRepository.cs          # Repository interface
│   └── ValuesRepository.cs           # Repository implementation
│
└── ProjectName.Client.Blazor/         # Blazor Web Application
    ├── Pages/                        # Blazor pages
    ├── Components/                   # Reusable components
    ├── Services/                     # Client services
    └── wwwroot/                      # Static files
```

### Dependency Graph
```
┌─────────────────────────┐
│   Client Applications   │
│                         │
│ ┌─────────────────────┐ │
│ │ Blazor Web App      │ │
│ │ WPF Desktop App     │ │
│ └─────────────────────┘ │
└─────────┬───────────────┘
          │ References
          ▼
┌─────────────────────────┐
│   Common Libraries      │
│                         │
│ ┌─────────────────────┐ │
│ │ Common.Entities     │ │
│ │ Common.Services     │ │
│ └─────────────────────┘ │
└─────────┬───────────────┘
          │ References
          ▼
┌─────────────────────────┐
│   Core API              │
│                         │
│ ┌─────────────────────┐ │
│ │ Web API             │ │
│ │ Authentication      │ │
│ │ Authorization       │ │
│ └─────────────────────┘ │
└─────────┬───────────────┘
          │ References
          ▼
┌─────────────────────────┐
│   Data Layer            │
│                         │
│ ┌─────────────────────┐ │
│ │ Repository          │ │
│ │ DAL (Dapper)        │ │
│ └─────────────────────┘ │
└─────────┬───────────────┘
          │ References
          ▼
┌─────────────────────────┐
│   Database              │
│                         │
│ ┌─────────────────────┐ │
│ │ SQL Server          │ │
│ │ Values Table        │ │
│ └─────────────────────┘ │
└─────────────────────────┘
```

## 🔐 Authentication Flow

### Microsoft Entra ID Configuration

```
┌─────────────────────────────────────────────────────────────┐
│                Entra ID App Registrations                  │
│                                                             │
│ ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│ │   Core API      │  │   Blazor App    │  │   WPF App       │
│ │                 │  │                 │  │                 │
│ │ • Client ID     │  │ • Client ID     │  │ • Client ID     │
│ │ • Client Secret │  │ • Redirect URI  │  │ • Redirect URI  │
│ │ • API Scopes    │  │ • API Perms     │  │ • API Perms     │
│ │ • App Roles     │  │ • Client Secret │  │ • Public Client │
│ │   - Admin       │  │                 │  │                 │
│ │   - User        │  │                 │  │                 │
│ └─────────────────┘  └─────────────────┘  └─────────────────┘
└─────────────────────────────────────────────────────────────┘
```

### Authentication Sequence

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   Client    │    │   Entra ID  │    │   Core API  │    │  Database   │
│   App       │    │             │    │             │    │             │
└──────┬──────┘    └──────┬──────┘    └──────┬──────┘    └──────┬──────┘
       │                  │                  │                  │
       │ 1. Login Request │                  │                  │
       ├─────────────────►│                  │                  │
       │                  │                  │                  │
       │ 2. Redirect to   │                  │                  │
       │    Entra ID      │                  │                  │
       │◄─────────────────┤                  │                  │
       │                  │                  │                  │
       │ 3. User          │                  │                  │
       │    Authentication│                  │                  │
       │                  │                  │                  │
       │ 4. Authorization │                  │                  │
       │    Code          │                  │                  │
       │◄─────────────────┤                  │                  │
       │                  │                  │                  │
       │ 5. Exchange for  │                  │                  │
       │    Access Token  │                  │                  │
       ├─────────────────►│                  │                  │
       │                  │                  │                  │
       │ 6. Access Token  │                  │                  │
       │◄─────────────────┤                  │                  │
       │                  │                  │                  │
       │ 7. API Request   │                  │                  │
       │    with Token    │                  │                  │
       ├────────────────────────────────────►│                  │
       │                  │                  │                  │
       │                  │ 8. Validate Token│                  │
       │                  │◄─────────────────┤                  │
       │                  │                  │                  │
       │                  │ 9. Token Valid   │                  │
       │                  ├─────────────────►│                  │
       │                  │                  │                  │
       │                  │10. CRUD Operation│                  │
       │                  │                  ├─────────────────►│
       │                  │                  │                  │
       │                  │11. Data Response │                  │
       │                  │                  │◄─────────────────┤
       │                  │                  │                  │
       │12. API Response  │                  │                  │
       │◄────────────────────────────────────┤                  │
       │                  │                  │                  │
```

### Token Structure

```json
{
  "header": {
    "alg": "RS256",
    "typ": "JWT"
  },
  "payload": {
    "aud": "api://your-api-client-id",
    "iss": "https://login.microsoftonline.com/your-tenant-id/v2.0",
    "sub": "user-object-id",
    "oid": "user-object-id",
    "tid": "tenant-id",
    "preferred_username": "user@domain.com",
    "name": "User Name",
    "roles": ["Admin", "User"],
    "scp": "EntraApi.Read",
    "exp": 1234567890,
    "iat": 1234567890
  }
}
```

## 🌐 API Architecture

### Endpoint Categories

```
┌─────────────────────────────────────────────────────────────┐
│                    Core API Endpoints                      │
│                                                             │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │              Anonymous Endpoints                        │ │
│ │                                                         │ │
│ │ GET  /api/anonymous/health                              │ │
│ │ GET  /api/anonymous/values                              │ │
│ │ GET  /api/anonymous/values/{id}                         │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                             │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │              Secured Endpoints                          │ │
│ │                                                         │ │
│ │ GET  /api/values                                        │ │
│ │ GET  /api/values/{id}                                   │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                             │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │              User Role Endpoints                        │ │
│ │                                                         │ │
│ │ POST /api/values                                        │ │
│ │ PUT  /api/values/{id}                                   │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                             │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │              Admin Role Endpoints                       │ │
│ │                                                         │ │
│ │ DELETE /api/values/{id}                                 │ │
│ │ GET    /api/admin/userinfo                              │ │
│ └─────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

### API Layer Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Request Pipeline                        │
│                                                             │
│ ┌─────────────┐  ┌─────────────┐  ┌─────────────┐          │
│ │   Client    │  │   Middleware│  │   Endpoint  │          │
│ │   Request   │► │   Pipeline  │► │   Handler   │          │
│ └─────────────┘  └─────────────┘  └─────────────┘          │
│                       │                    │               │
│                       ▼                    ▼               │
│              ┌─────────────┐      ┌─────────────┐          │
│              │ CORS        │      │ Validation  │          │
│              │ HTTPS       │      │ Authorization│          │
│              │ Auth        │      │ Business    │          │
│              │ Logging     │      │ Logic       │          │
│              └─────────────┘      └─────────────┘          │
│                                         │                  │
│                                         ▼                  │
│                                ┌─────────────┐             │
│                                │ Repository  │             │
│                                │ Layer       │             │
│                                └─────────────┘             │
│                                         │                  │
│                                         ▼                  │
│                                ┌─────────────┐             │
│                                │ DAL (Dapper)│             │
│                                │ Layer       │             │
│                                └─────────────┘             │
└─────────────────────────────────────────────────────────────┘
```

## 🗄️ Database Design

### Entity Relationship Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                    Values Table                            │
│                                                             │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ Column Name    │ Data Type      │ Constraints          │ │
│ ├─────────────────────────────────────────────────────────┤ │
│ │ Id             │ int            │ PRIMARY KEY, IDENTITY│ │
│ │ Name           │ nvarchar(255)  │ NOT NULL             │ │
│ │ Description    │ nvarchar(max)  │ NOT NULL             │ │
│ │ CreatedDate    │ datetime2      │ NOT NULL             │ │
│ │ ModifiedDate   │ datetime2      │ NULL                 │ │
│ │ CreatedBy      │ nvarchar(255)  │ NOT NULL             │ │
│ │ ModifiedBy     │ nvarchar(255)  │ NULL                 │ │
│ │ IsActive       │ bit            │ NOT NULL, DEFAULT 1  │ │
│ └─────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

### Data Flow Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Data Access Layers                      │
│                                                             │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │                API Layer                                │ │
│ │                                                         │ │
│ │ ┌─────────────────────────────────────────────────────┐ │ │
│ │ │ Endpoint Handlers                                   │ │ │
│ │ │ • Validation                                        │ │ │
│ │ │ • Authorization                                     │ │ │
│ │ │ • Business Logic                                    │ │ │
│ │ └─────────────────────────────────────────────────────┘ │ │
│ └─────────────────────────────────────────────────────────┘ │
│                               │                             │
│                               ▼                             │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │              Repository Layer                           │ │
│ │                                                         │ │
│ │ ┌─────────────────────────────────────────────────────┐ │ │
│ │ │ IValuesRepository                                   │ │ │
│ │ │ • GetAllAsync()                                     │ │ │
│ │ │ • GetByIdAsync(id)                                  │ │ │
│ │ │ • CreateAsync(request, user)                        │ │ │
│ │ │ • UpdateAsync(request, user)                        │ │ │
│ │ │ • DeleteAsync(id)                                   │ │ │
│ │ │ • ExistsAsync(id)                                   │ │ │
│ │ └─────────────────────────────────────────────────────┘ │ │
│ └─────────────────────────────────────────────────────────┘ │
│                               │                             │
│                               ▼                             │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │                DAL Layer                                │ │
│ │                                                         │ │
│ │ ┌─────────────────────────────────────────────────────┐ │ │
│ │ │ DatabaseConnection                                  │ │ │
│ │ │ • Connection Management                             │ │ │
│ │ │ • Connection String                                 │ │ │
│ │ └─────────────────────────────────────────────────────┘ │ │
│ │                                                         │ │
│ │ ┌─────────────────────────────────────────────────────┐ │ │
│ │ │ Dapper ORM                                          │ │ │
│ │ │ • SQL Query Execution                               │ │ │
│ │ │ • Parameter Binding                                 │ │ │
│ │ │ • Object Mapping                                    │ │ │
│ │ └─────────────────────────────────────────────────────┘ │ │
│ └─────────────────────────────────────────────────────────┘ │
│                               │                             │
│                               ▼                             │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │                Database Layer                           │ │
│ │                                                         │ │
│ │ ┌─────────────────────────────────────────────────────┐ │ │
│ │ │ SQL Server Database                                 │ │ │
│ │ │ • Values Table                                      │ │ │
│ │ │ • Indexes                                           │ │ │
│ │ │ • Constraints                                       │ │ │
│ │ └─────────────────────────────────────────────────────┘ │ │
│ └─────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

## 🔒 Security Model

### Security Layers

```
┌─────────────────────────────────────────────────────────────┐
│                    Security Architecture                   │
│                                                             │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │                Transport Security                       │ │
│ │                                                         │ │
│ │ • HTTPS Everywhere                                      │ │
│ │ • TLS 1.2+                                              │ │
│ │ • Certificate Validation                                │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                             │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │                Authentication                           │ │
│ │                                                         │ │
│ │ • Microsoft Entra ID                                    │ │
│ │ • OAuth 2.0 / OpenID Connect                           │ │
│ │ • JWT Token Validation                                  │ │
│ │ • Token Expiration                                      │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                             │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │                Authorization                            │ │
│ │                                                         │ │
│ │ • Role-Based Access Control (RBAC)                     │ │
│ │ • Claims-Based Authorization                           │ │
│ │ • Policy-Based Authorization                           │ │
│ │ • Endpoint-Level Security                              │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                             │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │                Data Security                            │ │
│ │                                                         │ │
│ │ • Input Validation                                      │ │
│ │ • SQL Injection Prevention                              │ │
│ │ • Parameterized Queries                                 │ │
│ │ • Audit Logging                                         │ │
│ └─────────────────────────────────────────────────────────┘ │
```

### Role-Based Access Control Matrix

```
┌─────────────────────────────────────────────────────────────┐
│                    RBAC Matrix                             │
│                                                             │
│ ┌─────────────┬─────────────┬─────────────┬─────────────┐   │
│ │   Action    │  Anonymous  │    User     │    Admin    │   │
│ ├─────────────┼─────────────┼─────────────┼─────────────┤   │
│ │ Read Values │      ✓      │      ✓      │      ✓      │   │
│ │ Create      │      ✗      │      ✓      │      ✓      │   │
│ │ Update      │      ✗      │      ✓      │      ✓      │   │
│ │ Delete      │      ✗      │      ✗      │      ✓      │   │
│ │ Admin Info  │      ✗      │      ✗      │      ✓      │   │
│ └─────────────┴─────────────┴─────────────┴─────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### Security Policies

```csharp
// Authorization Policies
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("AdminOnly", policy => 
        policy.RequireRole("Admin"));
    
    options.AddPolicy("UserOrAdmin", policy => 
        policy.RequireRole("User", "Admin"));
});

// Endpoint Authorization
app.MapGet("/api/values", handler)
   .RequireAuthorization();

app.MapPost("/api/values", handler)
   .RequireAuthorization("UserOrAdmin");

app.MapDelete("/api/values/{id}", handler)
   .RequireAuthorization("AdminOnly");
```

## 🚀 Deployment Architecture

### Azure Deployment Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                    Azure Cloud Environment                 │
│                                                             │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │                Azure App Service                        │ │
│ │                                                         │ │
│ │ ┌─────────────────────────────────────────────────────┐ │ │
│ │ │ Core API                                           │ │ │
│ │ │ • .NET 8.0                                         │ │ │
│ │ │ • Authentication                                   │ │ │
│ │ │ • CRUD Endpoints                                   │ │ │
│ │ │ • Swagger UI                                       │ │ │
│ │ └─────────────────────────────────────────────────────┘ │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                             │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │              Azure Static Web Apps                     │ │
│ │                                                         │ │
│ │ ┌─────────────────────────────────────────────────────┐ │ │
│ │ │ Blazor Web Application                             │ │ │
│ │ │ • Server-Side Blazor                               │ │ │
│ │ │ • Authentication UI                                │ │ │
│ │ │ • CRUD Interface                                   │ │ │
│ │ │ • Role-Based Access                                │ │ │
│ │ └─────────────────────────────────────────────────────┘ │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                             │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │              Azure SQL Database                        │ │
│ │                                                         │ │
│ │ ┌─────────────────────────────────────────────────────┐ │ │
│ │ │ Production Database                                 │ │ │
│ │ │ • Values Table                                      │ │ │
│ │ │ • Backup & Recovery                                 │ │ │
│ │ │ • Performance Monitoring                            │ │ │
│ │ └─────────────────────────────────────────────────────┘ │ │
│ └─────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

### Deployment Pipeline

```
┌─────────────────────────────────────────────────────────────┐
│                    CI/CD Pipeline                          │
│                                                             │
│ ┌─────────────┐  ┌─────────────┐  ┌─────────────┐          │
│ │   Source    │  │   Build     │  │   Deploy    │          │
│ │   Control   │► │   Process   │► │   Process   │          │
│ │   (Git)     │  │             │  │             │          │
│ └─────────────┘  └─────────────┘  └─────────────┘          │
│       │                │                │                 │
│       ▼                ▼                ▼                 │
│ ┌─────────────┐  ┌─────────────┐  ┌─────────────┐          │
│ │ Code        │  │ .NET Build  │  │ Azure       │          │
│ │ Repository  │  │ Unit Tests  │  │ App Service │          │
│ │             │  │ Package     │  │ Static Web  │          │
│ │             │  │ Creation    │  │ Apps        │          │
│ └─────────────┘  └─────────────┘  └─────────────┘          │
└─────────────────────────────────────────────────────────────┘
```

## 🔄 Development Workflow

### Development Process

```
┌─────────────────────────────────────────────────────────────┐
│                    Development Workflow                    │
│                                                             │
│ 1. Setup & Configuration                                    │
│    ┌─────────────────────────────────────────────────────┐  │
│    │ • Install .NET 8.0 SDK                             │  │
│    │ • Configure Entra ID                                │  │
│    │ • Setup SQL Server                                  │  │
│    │ • Clone Repository                                  │  │
│    └─────────────────────────────────────────────────────┘  │
│                                                             │
│ 2. Backend Development                                      │
│    ┌─────────────────────────────────────────────────────┐  │
│    │ • Create Entity Models                              │  │
│    │ • Implement Repository Pattern                      │  │
│    │ • Build API Endpoints                               │  │
│    │ • Configure Authentication                          │  │
│    └─────────────────────────────────────────────────────┘  │
│                                                             │
│ 3. Frontend Development                                     │
│    ┌─────────────────────────────────────────────────────┐  │
│    │ • Create Blazor Components                          │  │
│    │ • Implement Authentication Flow                     │  │
│    │ • Build CRUD Interface                              │  │
│    │ • Add Role-Based Access                             │  │
│    └─────────────────────────────────────────────────────┘  │
│                                                             │
│ 4. Testing & Validation                                     │
│    ┌─────────────────────────────────────────────────────┐  │
│    │ • Unit Testing                                      │  │
│    │ • Integration Testing                               │  │
│    │ • Authentication Testing                            │  │
│    │ • Role-Based Testing                                │  │
│    └─────────────────────────────────────────────────────┘  │
│                                                             │
│ 5. Deployment                                               │
│    ┌─────────────────────────────────────────────────────┐  │
│    │ • Azure App Service                                 │  │
│    │ • Azure Static Web Apps                             │  │
│    │ • Azure SQL Database                                │  │
│    │ • Production Configuration                          │  │
│    └─────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### Local Development Environment

```
┌─────────────────────────────────────────────────────────────┐
│                Local Development Setup                     │
│                                                             │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ Developer Machine                                       │ │
│ │                                                         │ │
│ │ ┌─────────────────────────────────────────────────────┐ │ │
│ │ │ Visual Studio 2022                                 │ │ │
│ │ │ • .NET 8.0 SDK                                     │ │ │
│ │ │ • Azure Tools                                      │ │ │
│ │ │ • SQL Server Tools                                 │ │ │
│ │ └─────────────────────────────────────────────────────┘ │ │
│ │                                                         │ │
│ │ ┌─────────────────────────────────────────────────────┐ │ │
│ │ │ Local Services                                      │ │ │
│ │ │ • SQL Server Express                               │ │ │
│ │ │ • LocalDB                                          │ │ │
│ │ │ • IIS Express                                      │ │ │
│ │ └─────────────────────────────────────────────────────┘ │ │
│ │                                                         │ │
│ │ ┌─────────────────────────────────────────────────────┐ │ │
│ │ │ Development Tools                                   │ │ │
│ │ │ • Azure CLI                                         │ │ │
│ │ │ • Git                                               │ │ │
│ │ │ • Postman/Insomnia                                  │ │ │
│ │ └─────────────────────────────────────────────────────┘ │ │
│ └─────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

## 🧪 Testing Strategy

### Testing Pyramid

```
┌─────────────────────────────────────────────────────────────┐
│                    Testing Strategy                        │
│                                                             │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │                End-to-End Tests                         │ │
│ │                                                         │ │
│ │ • Complete User Flows                                  │ │
│ │ • Cross-Application Testing                             │ │
│ │ • Authentication Integration                            │ │
│ │ • Role-Based Access Testing                             │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                             │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │                Integration Tests                        │ │
│ │                                                         │ │
│ │ • API Endpoint Testing                                 │ │
│ │ • Database Integration                                  │ │
│ │ • Authentication Flow                                   │ │
│ │ • Repository Layer Testing                              │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                             │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │                Unit Tests                               │ │
│ │                                                         │ │
│ │ • Business Logic Testing                               │ │
│ │ • Repository Testing                                   │ │
│ │ • Service Testing                                      │ │
│ │ • Component Testing                                    │ │
│ └─────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

### Test Coverage Areas

```
┌─────────────────────────────────────────────────────────────┐
│                    Test Coverage Matrix                   │
│                                                             │
│ ┌─────────────┬─────────────┬─────────────┬─────────────┐   │
│ │   Layer     │ Unit Tests  │Integration  │  E2E Tests  │   │
│ ├─────────────┼─────────────┼─────────────┼─────────────┤   │
│ │ API         │      ✓      │      ✓      │      ✓      │   │
│ │ Repository  │      ✓      │      ✓      │      -      │   │
│ │ DAL         │      ✓      │      ✓      │      -      │   │
│ │ Blazor      │      ✓      │      -      │      ✓      │   │
│ │ WPF         │      ✓      │      -      │      ✓      │   │
│ │ Auth        │      ✓      │      ✓      │      ✓      │   │
│ │ Database    │      -      │      ✓      │      ✓      │   │
│ └─────────────┴─────────────┴─────────────┴─────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

## 📊 Monitoring & Observability

### Application Monitoring

```
┌─────────────────────────────────────────────────────────────┐
│                Monitoring Architecture                     │
│                                                             │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │              Application Insights                       │ │
│ │                                                         │ │
│ │ • Performance Monitoring                                │ │
│ │ • Error Tracking                                        │ │
│ │ • User Analytics                                        │ │
│ │ • Dependency Tracking                                   │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                             │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │              Azure Monitor                              │ │
│ │                                                         │ │
│ │ • Infrastructure Monitoring                             │ │
│ │ • Resource Utilization                                  │ │
│ │ • Cost Tracking                                         │ │
│ │ • Alert Configuration                                   │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                             │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │              Custom Logging                             │ │
│ │                                                         │ │
│ │ • Authentication Events                                 │ │
│ │ • CRUD Operations                                       │ │
│ │ • Security Events                                       │ │
│ │ • Business Logic Events                                 │ │
│ └─────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

## 🎯 Key Benefits of This Architecture

### Scalability
- **Microservices Ready**: Clean separation of concerns
- **Horizontal Scaling**: API and database can scale independently
- **Cloud Native**: Built for Azure cloud deployment

### Security
- **Zero Trust**: Authentication required for all operations
- **Role-Based Access**: Granular permission control
- **Audit Trail**: Complete logging of all operations

### Maintainability
- **Clean Architecture**: Well-defined layers and dependencies
- **Repository Pattern**: Easy to test and modify data access
- **Dependency Injection**: Loose coupling between components

### Developer Experience
- **Modern Technologies**: Latest .NET 8.0 and Azure services
- **Comprehensive Documentation**: Step-by-step guides
- **Testing Strategy**: Multiple levels of testing coverage

## 🚀 Getting Started

### Prerequisites
1. **.NET 8.0 SDK** - Latest framework
2. **Visual Studio 2022** - Development environment
3. **Azure Subscription** - Cloud deployment
4. **SQL Server** - Local development database

### Quick Start
1. **Follow [Entra ID Setup](01-entra-setup.md)** - Configure authentication
2. **Follow [Core API Guide](02-core-api.md)** - Build the backend
3. **Follow [Blazor Setup](03-blazor-client.md)** - Create web application
4. **Follow [WPF Setup](04-wpf-client.md)** - Build desktop application
5. **Follow [Deployment Guide](05-deployment.md)** - Deploy to Azure
6. **Follow [Testing Guide](06-testing.md)** - Validate everything

## 📚 Additional Resources

- [Microsoft Entra ID Documentation](https://docs.microsoft.com/en-us/azure/active-directory/)
- [.NET 8.0 Documentation](https://docs.microsoft.com/en-us/dotnet/core/)
- [Blazor Documentation](https://docs.microsoft.com/en-us/aspnet/core/blazor/)
- [Dapper Documentation](https://github.com/DapperLib/Dapper)
- [Azure App Service Documentation](https://docs.microsoft.com/en-us/azure/app-service/)

---

This architecture provides a solid foundation for building secure, scalable, and maintainable applications with Microsoft Entra ID authentication and role-based access control. The modular design allows for easy extension and modification as requirements evolve.
