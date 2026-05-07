# Electric Scooter Hiring System - Technical Documentation

## 1. Project Overview

### 1.1 Project Objectives
The Electric Scooter Hiring System is designed to provide a comprehensive platform for electric scooter rental services, enabling users to discover, book, and rent scooters through a web-based application. The system supports both customer-facing operations and administrative management functions.

Key objectives include:
- Enable seamless scooter discovery and booking for customers
- Provide secure payment processing for rental transactions
- Support station-based pickup and return operations
- Implement feedback and damage reporting mechanisms
- Offer administrative tools for fleet and revenue management
- Ensure responsive and accessible user interfaces

### 1.2 User Roles Definition
- **Customer**: End users who can register, browse scooters, make bookings, and provide feedback
- **Manager**: Administrative users with access to fleet management, user management, revenue analytics, and feedback resolution

### 1.3 Core Feature Summary
- User authentication and authorization (JWT-based)
- Scooter fleet management with real-time status tracking
- Online booking system with multiple hire periods (1 hour, 4 hours, 1 day, 1 week)
- Station-based pickup and return with map integration
- Payment processing with card storage capabilities
- Feedback and damage reporting system
- Administrative dashboard for operations management
- Revenue analytics and statistics reporting

### 1.4 System Boundaries and Constraints
- **Geographic Scope**: Station-based operations within defined service areas
- **User Base**: Individual customers and administrative staff
- **Technology Constraints**: Web-based application with responsive design
- **Business Rules**: Remote booking with station-based pickup/return model
- **Security Requirements**: Secure payment handling and user data protection

### 1.5 Project Positioning (educational/practice focus)
This project serves as an educational implementation demonstrating modern web application development practices, including full-stack TypeScript development, microservices architecture patterns, database design, and comprehensive testing strategies. It provides a practical foundation for understanding real-world software engineering challenges in the mobility-as-a-service domain.

## 2. Problem Domain Analysis

### 2.1 Comparison Table with Commercial Systems

| Aspect | This System | Commercial Systems (e.g., Lime, Bird) |
|--------|-------------|--------------------------------------|
| **Deployment Model** | Station-based pickup/return | Free-floating with geofencing |
| **Booking Method** | Remote booking + station collection | App-based unlock at location |
| **Payment Integration** | Simulated payment processing | Real payment gateways (Stripe, etc.) |
| **Fleet Management** | Manual status updates | IoT-enabled real-time tracking |
| **User Verification** | Email-based registration | Government ID verification |
| **Insurance Handling** | Acknowledgment-based | Integrated insurance providers |
| **Scalability Focus** | Educational demonstration | Production-grade concurrency |

### 2.2 Key Constraints
- **Station-Based Operations**: Users must pick up and return scooters at designated stations
- **Simulated Payments**: Payment processing is simulated for educational purposes
- **Limited IoT Integration**: No real-time GPS tracking or scooter telemetry
- **Manual Fleet Management**: Administrative staff manually update scooter statuses
- **Geographic Limitations**: Service areas defined by station locations only

### 2.3 Direct Impact on Architecture and Design
The station-based model influences:
- **Database Design**: Station-scooter relationships and booking station tracking
- **User Experience**: Map-based station discovery and navigation workflows
- **Business Logic**: Station availability validation and return station selection
- **API Design**: Station-centric endpoints for scooter availability and booking operations

## 3. Requirements Specification

### 3.1 Functional Requirements

| ID | Description | Priority |
|----|-------------|----------|
| FR-001 | User registration and authentication with JWT tokens | High |
| FR-002 | Scooter discovery with map-based visualization | High |
| FR-003 | Online booking with multiple hire periods | High |
| FR-004 | Station-based pickup and return operations | High |
| FR-005 | Payment processing with card storage | High |
| FR-006 | Feedback and damage reporting system | Medium |
| FR-007 | Administrative fleet management | High |
| FR-008 | Revenue analytics and reporting | Medium |
| FR-009 | User profile and booking history | Medium |
| FR-010 | Email notifications for booking confirmations | Low |

### 3.2 Non-Functional Requirements
- **Performance**: Page load times < 3 seconds, API response times < 500ms
- **Security**: JWT authentication, password encryption, input validation
- **Usability**: Responsive design supporting modern browsers and mobile devices
- **Reliability**: Database transactions for payment operations, error handling
- **Maintainability**: Modular architecture with TypeScript and comprehensive testing
- **Scalability**: Support for concurrent users with database indexing and connection pooling

### 3.3 Use Case Diagram

```mermaid
graph TD
    A[Customer] --> B[Register Account]
    A --> C[Login]
    A --> D[Browse Scooters]
    A --> E[Make Booking]
    A --> F[View Bookings]
    A --> G[Submit Feedback]
    A --> H[Manage Payment Methods]
    
    I[Manager] --> J[Login]
    I --> K[Manage Fleet]
    I --> L[View Analytics]
    I --> M[Manage Users]
    I --> N[Handle Feedback]
    I --> O[Configure Pricing]
    
    B --> P[User Management System]
    C --> P
    D --> Q[Scooter Management System]
    E --> R[Booking System]
    F --> R
    G --> S[Feedback System]
    H --> T[Payment System]
    
    J --> P
    K --> Q
    L --> U[Analytics System]
    M --> P
    N --> S
    O --> V[Pricing System]
```

**Explanation**: The use case diagram illustrates the primary interactions between customers and managers with the system. Customers focus on scooter rental operations, while managers handle administrative functions. All use cases are supported by corresponding backend systems with proper authentication and authorization controls.

### 3.4 Priority Distribution Statistics
- **High Priority (60%)**: Core booking and authentication features
- **Medium Priority (30%)**: Administrative and analytics features  
- **Low Priority (10%)**: Notification and advanced user features

## 4. System Modelling (UML)

### 4.1 Use Case Diagram
[Reference to 3.3]

### 4.2 Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                       Client Layer                          │
├─────────────────────────────────────────────────────────────┤
│  React Web Application      Mobile Responsive Design       │
└─────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────┐
│                   API Gateway Layer                         │
├─────────────────────────────────────────────────────────────┤
│          RESTful APIs      JWT Authentication               │
│          CORS Support      Request Validation               │
└─────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────┐
│                 Business Services Layer                     │
├──────────────┬──────────────┬──────────────┬──────────────┤
│  Auth        │  Booking     │  Scooter     │  Payment     │
│  Service     │  Service     │  Service     │  Service     │
└──────────────┴──────────────┴──────────────┴──────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────┐
│                 Data Access Layer                           │
├─────────────────────────────────────────────────────────────┤
│          Prisma ORM       PostgreSQL Database               │
└─────────────────────────────────────────────────────────────┘
```

### 4.3 Data Model / Class Diagram

```mermaid
erDiagram
    User ||--o{ Booking : creates
    User ||--o{ PaymentCard : owns
    User ||--o{ Feedback : submits
    User ||--o{ EmployeeBooking : performs
    
    Scooter ||--o{ Booking : "is rented in"
    Scooter ||--o{ Feedback : "has issues in"
    Scooter }o--|| Station : "belongs to"
    
    Station ||--o{ Booking : "pickup from"
    Station ||--o{ Booking : "return to"
    
    Booking ||--|| Payment : "has"
    Booking ||--o{ Feedback : "generates"
    Booking }o--|| EmployeeBooking : "created by"
    
    PaymentCard {
        string id PK
        string userId FK
        string lastFourDigits
        string encryptedCardNumber
        string expiryDate
        string cardHolder
        boolean isDefault
    }
    
    Feedback {
        string id PK
        string title
        string description
        FeedbackCategory category
        FeedbackPriority priority
        FeedbackStatus status
        string scooterId FK
        string bookingId FK
        string imageUrl
        string managerNotes
        float resolutionCost
        DamageType damageType
        string createdById FK
    }
```

**Relationship Description**:
- Users create bookings and can own multiple payment cards
- Scooters belong to stations and can have multiple bookings and feedback entries
- Bookings are associated with pickup and return stations
- Feedback can be linked to specific bookings and scooters
- Employee bookings track staff-assisted customer reservations

### 4.4 Key Sequence Diagrams

#### Create Booking Sequence
```mermaid
sequenceDiagram
    participant C as Customer
    participant F as Frontend
    participant A as Auth API
    participant B as Booking API
    participant P as Payment API
    participant DB as Database

    C->>F: Select scooter & hire period
    F->>A: Validate JWT token
    A-->>F: Token valid
    F->>B: POST /bookings (booking data)
    B->>DB: Create booking record
    DB-->>B: Booking created
    B-->>F: Booking created, redirect to payment
    F->>P: POST /payments (payment data)
    P->>DB: Create payment record
    DB-->>P: Payment processed
    P-->>F: Payment successful
    F-->>C: Booking confirmed
```

#### End Booking Sequence
```mermaid
sequenceDiagram
    participant C as Customer
    participant F as Frontend
    participant B as Booking API
    participant S as Scooter API
    participant DB as Database

    C->>F: Click "End Ride"
    F->>B: PUT /bookings/{id}/end
    B->>DB: Update booking status to COMPLETED
    B->>S: Update scooter status to AVAILABLE
    S->>DB: Update scooter record
    DB-->>S: Scooter updated
    DB-->>B: Booking updated
    B-->>F: Booking completed
    F->>C: Show completion confirmation
```

## 5. Architecture & Technology Decisions

### 5.1 Overall Architecture
The system follows a monolithic architecture with layered design:
- **Controller Layer**: Handles HTTP requests and responses
- **Service Layer**: Contains business logic and data processing
- **Prisma Layer**: Database ORM and query operations
- **Database Layer**: PostgreSQL for data persistence

### 5.2 Modular Design
Built with NestJS framework featuring:
- **Module-based organization**: Separate modules for auth, booking, scooter, payment, etc.
- **Dependency injection**: Clean separation of concerns
- **Decorator-based routing**: RESTful API design
- **Middleware integration**: Authentication, validation, and error handling

### 5.3 Technology Stack and Justification

| Component | Technology | Justification |
|-----------|------------|---------------|
| **Frontend** | React 18 + TypeScript | Component reusability, type safety, modern ecosystem |
| **Backend** | NestJS + TypeScript | Structured framework, dependency injection, scalability |
| **Database** | PostgreSQL | ACID compliance, complex queries, production-ready |
| **ORM** | Prisma | Type-safe database access, schema migrations, developer experience |
| **Authentication** | JWT + bcrypt | Stateless authentication, secure password hashing |
| **API Documentation** | Swagger/OpenAPI | Interactive API docs, client SDK generation |
| **Styling** | Tailwind CSS | Utility-first approach, responsive design, performance |
| **State Management** | React Query | Server state management, caching, synchronization |
| **Testing** | Jest + Vitest + Playwright | Unit, integration, and E2E testing coverage |

### 5.4 Key Design Trade-offs
**Remote Booking + Station-Based Pickup/Return**:
- **Rationale**: Balances user convenience with operational control
- **Benefits**: Enables advance planning, reduces no-show rates, simplifies fleet management
- **Trade-offs**: Requires station infrastructure, limits spontaneous usage compared to free-floating models
- **Implementation**: Booking creation separates reservation from actual scooter access, with status transitions managing the rental lifecycle

## 6. Data Model Details

### 6.1 Core Entity Field Tables

#### User Table
| Field | Type | Description |
|-------|------|-------------|
| id | String (UUID) | Primary key |
| email | String | Unique email address |
| passwordHash | String | Bcrypt hashed password |
| role | Role enum | CUSTOMER or MANAGER |
| userType | UserType enum | NORMAL, STUDENT, SENIOR, FREQUENT |
| insuranceAcknowledged | Boolean | Insurance disclaimer acknowledgment |

#### Scooter Table
| Field | Type | Description |
|-------|------|-------------|
| id | String (UUID) | Primary key |
| location | String | Current location description |
| status | ScooterStatus enum | AVAILABLE, UNAVAILABLE, RENTED |
| latitude | Float | GPS latitude coordinate |
| longitude | Float | GPS longitude coordinate |
| stationId | String (UUID) | Foreign key to Station |

#### Booking Table
| Field | Type | Description |
|-------|------|-------------|
| id | String (UUID) | Primary key |
| userId | String (UUID) | Foreign key to User |
| scooterId | String (UUID) | Foreign key to Scooter |
| pickupStationId | String (UUID) | Foreign key to Station |
| returnStationId | String (UUID) | Foreign key to Station |
| hireType | HireType enum | HOUR_1, HOUR_4, DAY_1, WEEK_1 |
| startTime | DateTime | Scheduled start time |
| endTime | DateTime | Scheduled end time |
| actualStartTime | DateTime | Actual ride start time |
| actualEndTime | DateTime | Actual ride end time |
| status | BookingStatus enum | PENDING_PAYMENT, CONFIRMED, IN_PROGRESS, COMPLETED |
| totalCost | Float | Total booking cost |

#### Payment Table
| Field | Type | Description |
|-------|------|-------------|
| id | String (UUID) | Primary key |
| bookingId | String (UUID) | Foreign key to Booking (unique) |
| amount | Float | Payment amount |
| status | String | Payment status |
| idempotencyKey | String | Idempotency key for duplicate prevention |

#### Station Table
| Field | Type | Description |
|-------|------|-------------|
| id | String (UUID) | Primary key |
| name | String | Station name |
| address | String | Station address |
| latitude | Float | GPS latitude |
| longitude | Float | GPS longitude |
| isActive | Boolean | Station active status |

#### Feedback Table
| Field | Type | Description |
|-------|------|-------------|
| id | String (UUID) | Primary key |
| title | String | Feedback title |
| description | String | Detailed description |
| category | FeedbackCategory enum | FAULT, DAMAGE, SUGGESTION |
| priority | FeedbackPriority enum | LOW, MEDIUM, HIGH, URGENT |
| status | FeedbackStatus enum | PENDING, RESOLVED, ESCALATED, CHARGEABLE |
| scooterId | String (UUID) | Foreign key to Scooter |
| bookingId | String (UUID) | Foreign key to Booking |
| resolutionCost | Float | Resolution cost for damages |

### 6.2 ER Diagram
[Reference to 4.3]

### 6.3 Data Consistency Constraints
- **Unique Constraints**: User email, Payment idempotency key
- **Foreign Key Constraints**: All relationship fields with CASCADE delete where appropriate
- **State Machine**: Booking status transitions (PENDING_PAYMENT → CONFIRMED → IN_PROGRESS → COMPLETED)
- **Business Rules**: Scooter status must be AVAILABLE for new bookings, insurance acknowledgment required for registration

## 7. Build, Run & Deployment

### 7.1 Environment Dependencies
- Node.js 18+
- npm 9+
- PostgreSQL 14+
- Docker (optional, for database containerization)

### 7.2 Build Commands
```bash
# Backend build
cd backend
npm run build

# Frontend build
cd frontend
npm run build
```

### 7.3 Run Commands (development mode)
```bash
# Start database (Docker)
docker compose up -d

# Backend development
cd backend
npm run start:dev

# Frontend development
cd frontend
npm run dev
```

### 7.4 Database Initialization
```bash
# Generate Prisma client
npx prisma generate

# Run migrations
npx prisma migrate dev

# Seed database
npm run seed
```

### 7.5 Test Commands
```bash
# Backend tests
cd backend
npm run test:cov

# Frontend tests
cd frontend
npm run test:coverage

# E2E tests
cd frontend
npm run test:e2e
```

### 7.6 Containerized Startup
```bash
# Start all services
docker compose up

# Or use setup script
bash scripts/setup.sh
```

## 8. Testing Strategy

### 8.1 Testing Levels
- **Unit Testing**: Individual functions and components (Jest/Vitest)
- **Integration Testing**: API endpoints and database operations
- **End-to-End Testing**: Complete user workflows (Playwright)

### 8.2 Coverage by Module
- **Backend**: 81.64% overall coverage (318 tests)
- **Frontend**: 81.86% API utilities, 82.78% general utilities (36 tests)
- **E2E**: 3 test suites covering rental workflows

### 8.3 Automation & Continuous Integration
- **GitHub Actions**: Automated CI pipeline for backend and frontend
- **Test Triggers**: Push to main branch, pull requests
- **Blocking Conditions**: All tests must pass, coverage thresholds met
- **Performance Testing**: Pagination load testing script included

### 8.4 Testing Evidence & Reports
- **Coverage Reports**: Generated via Jest and Vitest coverage tools
- **Test Results**: Console output and CI logs
- **Storage Location**: Local coverage reports, CI artifacts
- **Target Coverage**: Backend 80%+, Frontend 80%+ maintained

## 9. Development Workflow & Collaboration Standards

### 9.1 Branching Strategy
- **Main Branch**: Production-ready code
- **Feature Branches**: Feature development (feature/branch-name)
- **Sprint Branches**: Sprint-specific work (sprint4, etc.)
- **Pull Requests**: Required for all changes with code review

### 9.2 Code Review & Merge Rules
- **Review Requirements**: At least one approved review for merges
- **Automated Checks**: Tests must pass, linting clean
- **Merge Strategy**: Squash and merge for clean history
- **Conflict Resolution**: Rebase feature branches on main

### 9.3 Issue & Milestone Usage Standards
- **Issue Tracking**: GitHub Issues for bugs and features
- **Milestone Planning**: Sprint-based milestones
- **Label System**: Priority, type, and status labels
- **Backlog Management**: Complete traceability matrix maintained

### 9.4 Kanban Board State Transitions
- **Backlog**: Unplanned work
- **To Do**: Sprint-committed work
- **In Progress**: Active development
- **Review**: Code review pending
- **Done**: Completed and merged

## 10. User Guide

### 10.1 Customer Workflow
1. **Register**: Create account with email and password, acknowledge insurance
2. **Login**: Authenticate with credentials
3. **Browse**: View available scooters on map or list
4. **Book**: Select scooter, choose hire period, confirm booking
5. **Pay**: Enter payment details (simulated)
6. **Pickup**: Collect scooter from designated station
7. **Return**: Return scooter to station, confirm completion

### 10.2 Manager Workflow
1. **Login**: Access with manager credentials
2. **Dashboard**: View system overview and key metrics
3. **Fleet Management**: Update scooter statuses and locations
4. **User Management**: View user accounts and booking history
5. **Feedback Handling**: Review and resolve customer feedback
6. **Analytics**: Monitor revenue and usage statistics
7. **Pricing Configuration**: Adjust rental rates and discounts

### 10.3 Example UI Screenshots
[Placeholder: Screenshots would show login page, booking modal, map view, and admin dashboard]

## 11. Appendix

### Glossary
- **JWT**: JSON Web Token for authentication
- **Prisma**: Database ORM and migration tool
- **NestJS**: Node.js framework for scalable applications
- **Station-based**: Rental model requiring pickup/return at fixed locations

### Unimplemented Features Statement
- Real payment gateway integration (currently simulated)
- SMS/email notifications (basic email support implemented)
- Real-time GPS tracking (station-based location only)
- Mobile native applications (web responsive only)
- Advanced analytics (basic revenue reporting implemented)

### Known Limitations
- Single geographic region support
- Manual scooter status updates
- No real-time availability synchronization
- Simulated payment processing only