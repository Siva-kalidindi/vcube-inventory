# SmartPulse Inventory: AI-Powered Smart Inventory and Supply Chain Management System

VCUBE Hack Quest 1.0

---

## Project Overview

SmartPulse Inventory is a full-stack, enterprise-grade inventory and supply chain management platform designed to optimize warehouse operations, streamline procurement, and prevent stockouts. The application bridges traditional operational workflows with artificial intelligence by combining real-time inventory monitoring with predictive demand forecasting, budget-constrained purchase order recommendations, and natural language inventory analytics.

Built with a Spring Boot 3 backend and a modern React 18 single-page application, the platform connects to a cloud-hosted MySQL database and integrates with OpenAI through Spring AI. If external AI endpoints are unavailable, the platform automatically switches to built-in algorithmic and statistical fallback engines, guaranteeing uninterrupted operational continuity.

---

## Key Features

### 1. Authentication and Access Control
* Stateless authentication using JSON Web Tokens (JWT) signed with HMAC-SHA512.
* User registration and login with encrypted password storage using BCrypt.
* Role-based access control supporting `ADMIN`, `MANAGER`, and `STAFF` roles.
* Global Axios request and response interceptors with automatic session termination on HTTP 401.

### 2. Operational Command Dashboard
* Real-time metric cards tracking Total Products, Active Suppliers, Total Purchase Orders, and Low-Stock Alerts.
* Low-stock metric card highlighted in red with visual pulse alerts when items breach safety margins.
* Stock Level Distribution Bar Chart comparing on-hand quantity against configured reorder thresholds.
* Low-Stock Urgent Alert Banner displaying critical shortage items with one-click purchase order dispatch.
* Real-time warehouse movement feed displaying the latest stock inflows and outflows.

### 3. Product Catalog Management
* Full CRUD operations for inventory items, including SKU, category, price, quantity, and reorder levels.
* Instant low-stock status indicators for items where on-hand quantity is less than or equal to the reorder level.
* Real-time search by product name, SKU, or category, combined with category dropdown filtering.
* Modal dialog for product creation with automatic supplier entity association.
* Protected deletion actions with user confirmation.

### 4. Supplier and Vendor Directory
* Centralized vendor management containing company names, contact emails, phone numbers, and physical logistics addresses.
* Search and filtering by company name, contact details, or location.
* Direct entity relationship linking products and purchase orders to registered suppliers.

### 5. Procurement and Purchase Order Lifecycle
* Creation and tracking of supplier purchase orders with total monetary allocation and justification notes.
* Comprehensive lifecycle status tracking across `PENDING`, `APPROVED`, `RECEIVED`, and `CANCELLED`.
* Inline status updater allowing procurement teams to advance orders through fulfillment stages.

### 6. Warehouse Stock Movements
* Instantaneous Stock-In (shipment receiving) and Stock-Out (order dispatch/write-off) recording.
* Transactional database execution ensuring inventory quantities update atomically.
* Comprehensive transaction history tracking movement type, quantity, reference notes, and timestamps.

### 7. AI Intelligence and Predictive Analytics Hub
* **Natural Language Analytics Chat**: Conversational interface enabling operators to ask operational questions in plain English and receive real-time answers derived from live warehouse data.
* **Demand Forecasting**: SKU selection with configurable horizon windows (7, 15, 30, 60 days), visual demand projection area charts, and safety stock replenishment recommendations.
* **Budget Capital Allocator**: Mathematical optimization engine allocating a specified procurement budget across critical low-stock items based on priority ranking.
* **Warehouse Stock Health and Cost Optimization**: One-click audit assessing dead stock, holding costs, buffer threshold anomalies, and working capital reallocation.
* **Resilient Dual-Mode AI Execution**: Connects to OpenAI via Spring AI, with automatic fallback to deterministic regression algorithms if cloud connectivity is interrupted.

---

## Technology Stack

### Frontend
* **Core Framework**: React 18.3.1
* **Build Tool and Dev Server**: Vite 6.0.7
* **Routing**: React Router DOM 6.28.0
* **Styling**: Tailwind CSS 3.4.17, PostCSS 8.4.49, Autoprefixer 10.4.20
* **Data Visualization**: Recharts 2.15.0
* **Icons**: Lucide React 0.469.0
* **HTTP Client**: Axios 1.7.9
* **Typography**: Plus Jakarta Sans, JetBrains Mono

### Backend
* **Language and Runtime**: Java 17
* **Framework**: Spring Boot 3.3.6
* **Web**: Spring Web (RESTful API architecture)
* **Data Access and ORM**: Spring Data JPA, Hibernate ORM 6.5
* **Security**: Spring Security 6.3, BCrypt Password Encoder
* **Authentication Tokens**: JJWT (Java JWT) 0.12.6 (API, Implementation, and Jackson serializer)
* **AI Integration**: Spring AI 1.0.0-M4 (OpenAI Starter)
* **Build Tool**: Apache Maven 3.9+
* **Validation**: Jakarta Validation API (Spring Boot Starter Validation)

### Database and Infrastructure
* **Database**: MySQL 8.0 (Managed Aiven Cloud MySQL with SSL/TLS encryption)
* **Database Driver**: MySQL Connector/J 8.3.0
* **Development Tools**: Spring Boot DevTools, macOS zsh shell automation

---

## Project Architecture

```
+-----------------------------------------------------------------------------------+
|                                  CLIENT TIER                                      |
|                                                                                   |
|   React 18 Single Page Application (Vite Dev Server: http://localhost:5173)       |
|   - Auth Context (JWT Storage in LocalStorage)                                    |
|   - Axios HTTP Client with Bearer Token Interceptors                              |
|   - Responsive Tailwind UI & Recharts Visualization Engine                        |
+-----------------------------------------------------------------------------------+
                                         |
                                         | HTTP / REST (JSON)
                                         | Headers: Authorization: Bearer <token>
                                         v
+-----------------------------------------------------------------------------------+
|                                  SERVER TIER                                      |
|                                                                                   |
|   Spring Boot 3 Application (Port: 8080)                                          |
|                                                                                   |
|   [Security Filter Chain]                                                         |
|   - CorsConfig: Allows localhost:5173, localhost:3000                             |
|   - JwtAuthFilter: Validates HMAC-SHA512 token and sets SecurityContext           |
|                                                                                   |
|   [REST Controllers]                                                              |
|   - AuthController            (/api/auth/**)                                      |
|   - DashboardController       (/api/dashboard/**)                                 |
|   - ProductController         (/api/products/**)                                  |
|   - SupplierController        (/api/suppliers/**)                                 |
|   - PurchaseOrderController   (/api/purchase-orders/**)                           |
|   - StockController           (/api/stock-transactions/**)                        |
|   - AiController              (/api/ai/**)                                        |
|                                                                                   |
|   [Service Layer]                                                                 |
|   - UserService, ProductService, SupplierService, StockService                    |
|   - PurchaseOrderService, DashboardService, AiService                             |
|                                                                                   |
|   [Exception Handling]                                                            |
|   - GlobalExceptionHandler: Catches RuntimeException (400) and Exception (500)    |
+-----------------------------------------------------------------------------------+
           |                                                      |
           | Spring Data JPA / JDBC (SSL)                         | Spring AI ChatClient
           v                                                      v
+-------------------------------+              +------------------------------------+
|         DATABASE TIER         |              |              AI ENGINE             |
|                               |              |                                    |
|   Aiven Cloud MySQL 8.0       |              |   OpenAI API (gpt-3.5-turbo)       |
|   - users                     |              |   - Demand Forecasting             |
|   - suppliers                 |              |   - Stock Optimization             |
|   - products                  |              |   - Purchase Order Recommendation  |
|   - purchase_orders           |              |   - Natural Language Query         |
|   - stock_transactions        |              |                                    |
|                               |              |   [Fallback: Algorithmic Heuristic]|
+-------------------------------+              +------------------------------------+
```

---

## Project Folder Structure

```
Inventory-Pravallika/
|-- backend/                                # Spring Boot 3 Java backend service
|   |-- src/
|   |   |-- main/
|   |   |   |-- java/com/vcube/inventory/
|   |   |   |   |-- InventoryApplication.java       # Application entry point
|   |   |   |   |-- config/
|   |   |   |   |   |-- CorsConfig.java             # Cross-Origin Resource Sharing configuration
|   |   |   |   |   |-- SecurityConfig.java         # Spring Security filter chain and rules
|   |   |   |   |-- controller/
|   |   |   |   |   |-- AiController.java           # Endpoints for AI forecasting and analysis
|   |   |   |   |   |-- AuthController.java         # User registration and authentication
|   |   |   |   |   |-- DashboardController.java    # Executive KPI summary data
|   |   |   |   |   |-- ProductController.java      # Product catalog and low-stock endpoints
|   |   |   |   |   |-- PurchaseOrderController.java# Procurement order management
|   |   |   |   |   |-- StockController.java        # Stock-in/stock-out transaction recording
|   |   |   |   |   |-- SupplierController.java     # Supplier directory endpoints
|   |   |   |   |-- dto/
|   |   |   |   |   |-- AiRequest.java              # Payload for AI query, forecast, and budget
|   |   |   |   |   |-- AiResponse.java             # Standard wrapper for AI-generated text
|   |   |   |   |   |-- AuthRequest.java            # Credentials payload for login
|   |   |   |   |   |-- AuthResponse.java           # Authentication token and user metadata
|   |   |   |   |   |-- DashboardSummary.java       # Aggregated metric counts and recent activity
|   |   |   |   |   |-- RegisterRequest.java        # Registration details payload
|   |   |   |   |-- entity/
|   |   |   |   |   |-- Product.java                # JPA entity mapping 'products' table
|   |   |   |   |   |-- PurchaseOrder.java          # JPA entity mapping 'purchase_orders' table
|   |   |   |   |   |-- StockTransaction.java       # JPA entity mapping 'stock_transactions' table
|   |   |   |   |   |-- Supplier.java               # JPA entity mapping 'suppliers' table
|   |   |   |   |   |-- User.java                   # JPA entity mapping 'users' table
|   |   |   |   |-- exception/
|   |   |   |   |   |-- GlobalExceptionHandler.java # RestControllerAdvice handling runtime errors
|   |   |   |   |-- repository/
|   |   |   |   |   |-- ProductRepository.java      # JPA repository with low-stock queries
|   |   |   |   |   |-- PurchaseOrderRepository.java# JPA queries for orders by supplier and status
|   |   |   |   |   |-- StockTransactionRepository.java # JPA queries for historical movements
|   |   |   |   |   |-- SupplierRepository.java     # JPA repository for suppliers
|   |   |   |   |   |-- UserRepository.java         # JPA queries for email lookup and exists check
|   |   |   |   |-- security/
|   |   |   |   |   |-- JwtAuthFilter.java          # OncePerRequestFilter parsing Bearer tokens
|   |   |   |   |   |-- JwtUtil.java                # Token generation, claims parsing, validation
|   |   |   |   |-- service/
|   |   |   |       |-- AiService.java              # OpenAI integration with deterministic fallbacks
|   |   |   |       |-- DashboardService.java       # Aggregates KPI counts and transactions
|   |   |   |       |-- ProductService.java         # Product management business logic
|   |   |   |       |-- PurchaseOrderService.java   # Order creation and status workflow
|   |   |   |       |-- StockService.java           # Atomic inventory adjustment logic
|   |   |   |       |-- SupplierService.java        # Supplier management business logic
|   |   |   |       |-- UserService.java            # Authentication and registration services
|   |   |   |-- resources/
|   |   |       |-- application.yml                 # Database, JWT, and Spring AI configuration
|   |   |       |-- data.sql                        # Seed data for suppliers, products, and movements
|   |-- pom.xml                                     # Maven project definition and dependencies
|-- frontend/                               # React 18 single-page application
|   |-- src/
|   |   |-- api/
|   |   |   |-- ai.js                               # API calls for AI features
|   |   |   |-- client.js                           # Axios instance with auth interceptor
|   |   |   |-- dashboard.js                        # API calls for dashboard metrics
|   |   |   |-- orders.js                           # API calls for purchase orders and stock adjustments
|   |   |   |-- products.js                         # API calls for products
|   |   |   |-- suppliers.js                        # API calls for suppliers
|   |   |-- components/
|   |   |   |-- MetricCard.jsx                      # KPI stat cards with colored accents
|   |   |   |-- Modal.jsx                           # Reusable animated modal dialog
|   |   |   |-- Navbar.jsx                          # Top navigation header with status pill
|   |   |   |-- ProtectedRoute.jsx                  # Route guard enforcing authentication
|   |   |   |-- Sidebar.jsx                         # Main navigation sidebar with user role badge
|   |   |-- context/
|   |   |   |-- AuthContext.jsx                     # Authentication state and login/logout handlers
|   |   |-- pages/
|   |   |   |-- AiHub.jsx                           # 4-tab AI intelligence hub interface
|   |   |   |-- Dashboard.jsx                       # Home dashboard with charts and alert banner
|   |   |   |-- Login.jsx                           # Sign-in view with demo autofill chips
|   |   |   |-- Orders.jsx                          # Purchase orders and stock movements log
|   |   |   |-- Products.jsx                        # Product catalog data table and modal
|   |   |   |-- Register.jsx                        # Account creation view
|   |   |   |-- Suppliers.jsx                       # Supplier directory view
|   |   |-- App.jsx                                 # Router definition and layout wrapper
|   |   |-- index.css                               # Tailwind directives and custom scrollbars
|   |   |-- main.jsx                                # React DOM rendering root
|   |-- index.html                                  # HTML template with Google Fonts
|   |-- package.json                                # Node.js dependencies and scripts
|   |-- postcss.config.js                           # PostCSS configuration
|   |-- tailwind.config.js                          # Tailwind theme customizations
|   |-- vite.config.js                              # Vite build and proxy settings
|-- docs/
|   |-- FRONTEND_TEAM_PROMPT.md                     # Architecture specification and API contracts
|-- .gitignore                                      # Git ignore rules
|-- FIX-MY-REPO.sh                                  # macOS Git repair script
|-- FIX-MY-REPO.bat                                 # Windows Git repair script
|-- GET-LATEST.sh                                   # macOS repository synchronization script
|-- GET-LATEST.bat                                  # Windows repository synchronization script
|-- RUN-BACKEND.sh                                  # macOS backend launch script
|-- RUN-BACKEND.bat                                 # Windows backend launch script
|-- SAVE-MY-WORK.sh                                 # macOS commit and push script
|-- SAVE-MY-WORK.bat                                # Windows commit and push script
|-- README.md                                       # Comprehensive project documentation
```

---

## Prerequisites

Before setting up the project, ensure the following software is installed on your operating system:

1. **Java Development Kit (JDK)**: Version 17 or higher.
   * Verify installation:
     ```bash
     java -version
     ```
2. **Node.js and npm**: Node.js version 18.0.0 or higher, with npm 9.0.0 or higher.
   * Verify installation:
     ```bash
     node -v
     npm -v
     ```
3. **Apache Maven**: Version 3.9.0 or higher (required to build the backend).
   * Verify installation:
     ```bash
     mvn -version
     ```
4. **Git**: Version 2.30 or higher.
   * Verify installation:
     ```bash
     git --version
     ```

---

## Installation and Setup

### Step 1: Clone the Repository
Open a terminal and clone the repository to your local machine:
```bash
git clone https://github.com/your-username/Inventory-Pravallika.git
cd Inventory-Pravallika
```

### Step 2: Configure Java Environment (macOS)
If Java 17 or Java 21 is installed but not linked in your current terminal session, export the `JAVA_HOME` variable:
```bash
export JAVA_HOME=$(/usr/libexec/java_home -v 17 2>/dev/null || echo "$HOME/Library/Java/JavaVirtualMachines/openjdk-21.0.2/Contents/Home")
export PATH="$JAVA_HOME/bin:$PATH"
```

### Step 3: Install Frontend Dependencies
Navigate to the `frontend` directory and install the required Node packages:
```bash
cd frontend
npm install
cd ..
```

### Step 4: Verify Backend Dependencies
Navigate to the `backend` directory and compile the Java sources to confirm that all Maven dependencies resolve correctly:
```bash
cd backend
mvn clean compile
cd ..
```

---

## Configuration

### Backend Configuration (`backend/src/main/resources/application.yml`)

The backend is pre-configured to connect to an Aiven Cloud MySQL database with automatic schema updating:

```yaml
spring:
  application:
    name: inventory-backend

  datasource:
    url: jdbc:mysql://mysql-380c5520-vcube-inventory-management.d.aivencloud.com:24689/defaultdb?sslMode=REQUIRED
    username: avnadmin
    password: AVNS_jLHo56Iw3IyQk2SWmJq
    driver-class-name: com.mysql.cj.jdbc.Driver

  jpa:
    hibernate:
      ddl-auto: update
    show-sql: true
    properties:
      hibernate:
        dialect: org.hibernate.dialect.MySQLDialect
        format_sql: true

  sql:
    init:
      mode: never

  ai:
    openai:
      api-key: ${OPENAI_API_KEY:sk-proj-default-fallback-key}
      chat:
        options:
          model: gpt-3.5-turbo
          temperature: 0.7

jwt:
  secret: vcube-hack-quest-2026-super-secret-key-that-is-at-least-256-bits-long-for-hs256
  expiration: 86400000

server:
  port: 8080
```

#### Environment Variables (Optional Overrides)
* `OPENAI_API_KEY`: Supply your personal OpenAI API key if you want live cloud responses instead of the built-in algorithmic fallback.
* `PORT`: Change the default server listening port (default: `8080`).

### Frontend Configuration

The frontend API client is configured in `frontend/src/api/client.js`:
* `baseURL`: Defaults to `http://localhost:8080/api`.
* Custom API URL: Can be overridden by creating a `frontend/.env` file:
  ```env
  VITE_API_URL=http://localhost:8080/api
  ```
* Vite Dev Proxy (`frontend/vite.config.js`): Maps `/api` requests to `http://127.0.0.1:8080` during local development.

---

## Database Setup

The application connects to database `defaultdb`. Hibernate generates and updates the schema automatically on startup using `spring.jpa.hibernate.ddl-auto: update`.

### Entity Relationship Model

1. **`users` Table**:
   * `id`: BIGINT, Primary Key, Auto-Increment
   * `name`: VARCHAR(255), Not Null
   * `email`: VARCHAR(255), Not Null, Unique
   * `password`: VARCHAR(255), Not Null (BCrypt hash)
   * `role`: VARCHAR(50), Enum (`ADMIN`, `MANAGER`, `STAFF`), Not Null
   * `created_at`: DATETIME

2. **`suppliers` Table**:
   * `id`: BIGINT, Primary Key, Auto-Increment
   * `name`: VARCHAR(255), Not Null
   * `email`: VARCHAR(255)
   * `phone`: VARCHAR(255)
   * `address`: TEXT
   * `created_at`: DATETIME

3. **`products` Table**:
   * `id`: BIGINT, Primary Key, Auto-Increment
   * `name`: VARCHAR(255), Not Null
   * `sku`: VARCHAR(255), Not Null, Unique
   * `category`: VARCHAR(255)
   * `price`: DECIMAL(10, 2), Not Null
   * `quantity`: INT, Default 0
   * `reorder_level`: INT, Default 10
   * `supplier_id`: BIGINT, Foreign Key referencing `suppliers(id)`
   * `created_at`: DATETIME

4. **`purchase_orders` Table**:
   * `id`: BIGINT, Primary Key, Auto-Increment
   * `supplier_id`: BIGINT, Foreign Key referencing `suppliers(id)`, Not Null
   * `status`: VARCHAR(50), Enum (`PENDING`, `APPROVED`, `RECEIVED`, `CANCELLED`)
   * `total_amount`: DECIMAL(12, 2)
   * `notes`: TEXT
   * `created_at`: DATETIME

5. **`stock_transactions` Table**:
   * `id`: BIGINT, Primary Key, Auto-Increment
   * `product_id`: BIGINT, Foreign Key referencing `products(id)`, Not Null
   * `type`: VARCHAR(50), Enum (`IN`, `OUT`), Not Null
   * `quantity`: INT, Not Null
   * `reference_order_id`: BIGINT, Foreign Key referencing `purchase_orders(id)`
   * `notes`: TEXT
   * `created_at`: DATETIME

### Seed Data
Initial reference data is available in `backend/src/main/resources/data.sql`. It includes three suppliers, ten initial products with pricing, and twelve historical stock transactions.

---

## API Documentation

All secured endpoints require the HTTP header:
`Authorization: Bearer <jwt_token>`

### 1. Authentication Endpoints

#### Register a New User
* **Method**: `POST`
* **URL**: `/api/auth/register`
* **Authentication**: None
* **Request Body**:
  ```json
  {
    "name": "Alice Johnson",
    "email": "alice@example.com",
    "password": "password123",
    "role": "ADMIN"
  }
  ```
* **Success Response (200 OK)**:
  ```json
  {
    "token": "eyJhbGciOiJIUzUxMiJ9...",
    "name": "Alice Johnson",
    "email": "alice@example.com",
    "role": "ADMIN"
  }
  ```

#### Authenticate User
* **Method**: `POST`
* **URL**: `/api/auth/login`
* **Authentication**: None
* **Request Body**:
  ```json
  {
    "email": "alice@example.com",
    "password": "password123"
  }
  ```
* **Success Response (200 OK)**:
  ```json
  {
    "token": "eyJhbGciOiJIUzUxMiJ9...",
    "name": "Alice Johnson",
    "email": "alice@example.com",
    "role": "ADMIN"
  }
  ```

---

### 2. Dashboard Endpoints

#### Get Executive KPI Summary
* **Method**: `GET`
* **URL**: `/api/dashboard/summary`
* **Authentication**: Bearer Token
* **Success Response (200 OK)**:
  ```json
  {
    "totalProducts": 10,
    "totalSuppliers": 3,
    "lowStockCount": 4,
    "totalOrders": 1,
    "recentTransactions": [
      {
        "id": 1,
        "product": {
          "id": 2,
          "name": "USB-C Hub",
          "sku": "UC-002",
          "price": 1299.00
        },
        "type": "IN",
        "quantity": 20,
        "notes": "Restocked",
        "createdAt": "2026-11-21T10:00:00"
      }
    ]
  }
  ```

---

### 3. Product Management Endpoints

#### Get All Products
* **Method**: `GET`
* **URL**: `/api/products`
* **Authentication**: Bearer Token
* **Success Response (200 OK)**: Array of product objects.

#### Get Product by ID
* **Method**: `GET`
* **URL**: `/api/products/{id}`
* **Authentication**: Bearer Token
* **Success Response (200 OK)**: Single product object.

#### Get Low-Stock Products
* **Method**: `GET`
* **URL**: `/api/products/low-stock`
* **Authentication**: Bearer Token
* **Success Response (200 OK)**: Array of products where `quantity < reorderLevel`.

#### Create New Product
* **Method**: `POST`
* **URL**: `/api/products`
* **Authentication**: Bearer Token
* **Request Body**:
  ```json
  {
    "name": "Mechanical Keyboard",
    "sku": "MK-003",
    "category": "Peripherals",
    "price": 2499.00,
    "quantity": 25,
    "reorderLevel": 10,
    "supplierId": 1
  }
  ```
* **Success Response (200 OK)**: Created product object with assigned `id`.

#### Update Product
* **Method**: `PUT`
* **URL**: `/api/products/{id}`
* **Authentication**: Bearer Token
* **Request Body**: Product fields to modify.
* **Success Response (200 OK)**: Updated product object.

#### Delete Product
* **Method**: `DELETE`
* **URL**: `/api/products/{id}`
* **Authentication**: Bearer Token
* **Success Response (204 No Content)**

---

### 4. Supplier Management Endpoints

#### Get All Suppliers
* **Method**: `GET`
* **URL**: `/api/suppliers`
* **Authentication**: Bearer Token
* **Success Response (200 OK)**: Array of supplier entities.

#### Create Supplier
* **Method**: `POST`
* **URL**: `/api/suppliers`
* **Authentication**: Bearer Token
* **Request Body**:
  ```json
  {
    "name": "Global Electronics",
    "email": "info@globalelec.com",
    "phone": "+91 9123456789",
    "address": "45 Park Street, Mumbai"
  }
  ```
* **Success Response (200 OK)**: Created supplier object.

#### Update Supplier
* **Method**: `PUT`
* **URL**: `/api/suppliers/{id}`
* **Authentication**: Bearer Token
* **Success Response (200 OK)**: Updated supplier object.

#### Delete Supplier
* **Method**: `DELETE`
* **URL**: `/api/suppliers/{id}`
* **Authentication**: Bearer Token
* **Success Response (204 No Content)**

---

### 5. Purchase Order Endpoints

#### Get All Purchase Orders
* **Method**: `GET`
* **URL**: `/api/purchase-orders`
* **Authentication**: Bearer Token
* **Success Response (200 OK)**: Array of purchase orders.

#### Create Purchase Order
* **Method**: `POST`
* **URL**: `/api/purchase-orders`
* **Authentication**: Bearer Token
* **Request Body**:
  ```json
  {
    "supplierId": 1,
    "totalAmount": 15000.00,
    "notes": "Q4 Peripheral Restock"
  }
  ```
* **Success Response (200 OK)**: Created purchase order with status `PENDING`.

#### Update Order Status
* **Method**: `PUT`
* **URL**: `/api/purchase-orders/{id}/status`
* **Authentication**: Bearer Token
* **Request Body**:
  ```json
  {
    "status": "APPROVED"
  }
  ```
* **Supported Status Values**: `PENDING`, `APPROVED`, `RECEIVED`, `CANCELLED`
* **Success Response (200 OK)**: Updated purchase order object.

---

### 6. Stock Transaction Endpoints

#### Record Stock Movement (In / Out)
* **Method**: `POST`
* **URL**: `/api/stock-transactions`
* **Authentication**: Bearer Token
* **Request Body**:
  ```json
  {
    "productId": 1,
    "type": "IN",
    "quantity": 25,
    "notes": "Received shipment batch #104"
  }
  ```
* **Success Response (200 OK)**: Transaction record. Automatically modifies on-hand product quantity.

#### Get Recent Transactions
* **Method**: `GET`
* **URL**: `/api/stock-transactions/recent?limit=10`
* **Authentication**: Bearer Token
* **Success Response (200 OK)**: Array of stock transactions ordered by `createdAt DESC`.

---

### 7. AI Intelligence Endpoints

#### Natural Language Analytics Query
* **Method**: `POST`
* **URL**: `/api/ai/query`
* **Authentication**: Bearer Token
* **Request Body**:
  ```json
  {
    "question": "Which products are running low?"
  }
  ```
* **Success Response (200 OK)**:
  ```json
  {
    "result": "[AI Inventory Analytics] Found 3 items requiring attention: 'USB-C Hub' (Qty: 8, Threshold: 15), '27\" Monitor' (Qty: 3, Threshold: 5)..."
  }
  ```

#### Demand Forecasting
* **Method**: `POST`
* **URL**: `/api/ai/demand-forecast`
* **Authentication**: Bearer Token
* **Request Body**:
  ```json
  {
    "productId": 2,
    "days": 30
  }
  ```
* **Success Response (200 OK)**:
  ```json
  {
    "result": "[AI Demand Forecast Analysis - Next 30 Days]\n• Product: USB-C Hub\n• Current Stock: 8 units\n• Projected Demand: ~16 units\n• Restock Status: CRITICAL RESTOCK REQUIRED..."
  }
  ```

#### Warehouse Stock Optimization Audit
* **Method**: `POST`
* **URL**: `/api/ai/stock-optimization`
* **Authentication**: Bearer Token
* **Request Body**: `{}`
* **Success Response (200 OK)**:
  ```json
  {
    "result": "[AI Stock Optimization & Supply Chain Health Report]\n• Total Products Monitored: 10\n• Critical Low-Stock Alerts: 4 products..."
  }
  ```

#### Purchase Order Recommendation by Budget
* **Method**: `POST`
* **URL**: `/api/ai/purchase-recommendation`
* **Authentication**: Bearer Token
* **Request Body**:
  ```json
  {
    "budget": 25000.00
  }
  ```
* **Success Response (200 OK)**:
  ```json
  {
    "result": "[AI Purchase Order Recommendation (Budget: $25,000.00)]\n• Priority 1: Order 22 units of 'USB-C Hub' -> Est: $28,578.00..."
  }
  ```

---

## How to Run

Run the backend and frontend in separate terminal windows.

### Terminal 1: Run the Backend

```bash
cd /Users/pravallika/Desktop/Inventory-Pravallika/backend

# Ensure Java 17+ is set
export JAVA_HOME=$(/usr/libexec/java_home -v 17 2>/dev/null || echo "$HOME/Library/Java/JavaVirtualMachines/openjdk-21.0.2/Contents/Home")
export PATH="$JAVA_HOME/bin:$PATH"

# Run Spring Boot
mvn spring-boot:run
```

*The backend service will start and listen on:*
`http://localhost:8080`

### Terminal 2: Run the Frontend

```bash
cd /Users/pravallika/Desktop/Inventory-Pravallika/frontend

# Start Vite development server
npm run dev
```

*The frontend application will start and listen on:*
`http://localhost:5173`

---

## Screenshots

Place application screenshots in `docs/screenshots/` to display them in this section:

### Command Center Dashboard
![Command Center Dashboard](docs/screenshots/dashboard.png)

### Inventory Catalog and Low-Stock Indicator
![Inventory Catalog](docs/screenshots/products.png)

### Purchase Orders and Stock Adjustments
![Purchase Orders](docs/screenshots/orders.png)

### AI Intelligence Hub and Demand Forecast
![AI Intelligence Hub](docs/screenshots/ai-hub.png)

---

## Error Handling

The application implements a multi-layer error-handling architecture:

1. **Centralized REST Exception Handler (`GlobalExceptionHandler.java`)**:
   * Catches `RuntimeException` and returns `HTTP 400 Bad Request` with a structured payload:
     ```json
     {
       "error": "Email already registered",
       "timestamp": "2026-11-21T13:33:56.449383"
     }
     ```
   * Catches unhandled checked exceptions and returns `HTTP 500 Internal Server Error`:
     ```json
     {
       "error": "Something went wrong: <message>",
       "timestamp": "2026-11-21T13:34:14.435274"
     }
     ```

2. **Database Integrity Protections**:
   * Unique constraint enforcement on user emails and product SKU codes.
   * Foreign key integrity checks preventing orphaned records when referencing non-existent suppliers or products.

3. **Resilient AI Fallback Architecture (`AiService.java`)**:
   * Every AI method wraps the Spring AI `ChatClient` call in a `try-catch` block.
   * If OpenAI quota limits are exceeded, credentials are invalid, or network connectivity is interrupted, the service automatically executes local statistical algorithms (sales velocity analysis, stock-to-reorder delta calculations, and budget greed-allocation).
   * Users always receive actionable output without system crashes.

4. **Frontend Axios Interceptors (`frontend/src/api/client.js`)**:
   * Automatically intercepts 401 Unauthorized errors, removes stale JWT credentials from `localStorage`, and redirects the user to `/login?expired=1`.
   * Unwraps backend error messages (`response.data.error`) and displays them in toast alerts and notification banners.

---

## Future Enhancements

* **Multi-Warehouse Support**: Segregate inventory by physical warehouse locations and track transfer slips between facilities.
* **Barcode and QR Code Scanner**: Integrate camera-based scanning in the React frontend to expedite goods receiving and cycle counts.
* **Automated Supplier Email Triggers**: Dispatch automated PDF purchase orders directly to supplier email addresses when marked as `APPROVED`.
* **Advanced Machine Learning Forecasting**: Incorporate seasonal ARIMA or Prophet time-series models for cyclical inventory demand curves.
* **Granular Role Permissions**: Provide an administration panel to assign specific CRUD permissions to individual staff roles.

---

## Author

* **Developer**: Pravallika
* **Project**: VCUBE Hack Quest 1.0
* **Repository**: [Inventory-Pravallika](https://github.com/your-username/Inventory-Pravallika)
