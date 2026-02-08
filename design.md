# JanConnect - System Design Document

## Table of Contents
1. [System Architecture](#1-system-architecture)
2. [Database Design](#2-database-design)
3. [API Design](#3-api-design)
4. [UI/UX Design](#4-uiux-design)
5. [AI/ML Architecture](#5-aiml-architecture)
6. [Security Design](#6-security-design)
7. [Scalability Design](#7-scalability-design)
8. [Integration Design](#8-integration-design)

## 1. System Architecture

### 1.1 High-Level Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Web Client    │    │  Mobile Client  │    │  Admin Panel    │
│   (React.js)    │    │   (Future)      │    │   (React.js)    │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         └───────────────────────┼───────────────────────┘
                                 │
                    ┌─────────────────┐
                    │   Load Balancer │
                    │    (Nginx)      │
                    └─────────────────┘
                                 │
                    ┌─────────────────┐
                    │   API Gateway   │
                    │  (Express.js)   │
                    └─────────────────┘
                                 │
         ┌───────────────────────┼───────────────────────┐
         │                       │                       │
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│  Auth Service   │    │ Complaint Svc   │    │  Analytics Svc  │
│   (Node.js)     │    │   (Node.js)     │    │   (Node.js)     │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         └───────────────────────┼───────────────────────┘
                                 │
                    ┌─────────────────┐
                    │     MySQL       │
                    │   Database      │
                    └─────────────────┘
                                 │
         ┌───────────────────────┼───────────────────────┐
         │                       │                       │
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   AI/ML Engine  │    │  File Storage   │    │  Cache Layer    │
│  (Python/Flask) │    │ (Firebase/S3)   │    │    (Redis)      │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

### 1.2 Microservices Architecture

#### Core Services:
1. **Authentication Service**: User management, JWT tokens, role-based access
2. **Complaint Service**: Complaint CRUD, status tracking, categorization
3. **Voting Service**: Public voting, sentiment analysis, priority calculation
4. **Analytics Service**: GPI calculation, budget tracking, performance metrics
5. **Notification Service**: Email/SMS alerts, real-time updates
6. **Scheme Service**: Government scheme recommendations, eligibility matching
7. **AI Service**: NLP processing, image analysis, predictive analytics

### 1.3 Technology Stack Distribution

```
Frontend Layer:
├── React.js (UI Components)
├── Chart.js (Data Visualization)
├── Material-UI (Design System)
└── PWA (Progressive Web App)

Backend Layer:
├── Node.js + Express.js (API Server)
├── TypeScript (Type Safety)
├── JWT (Authentication)
└── Multer (File Upload)

Data Layer:
├── MySQL (Primary Database)
├── Redis (Caching)
└── Firebase/S3 (File Storage)

AI/ML Layer:
├── Python Flask (ML API)
├── TensorFlow (Deep Learning)
├── OpenCV (Computer Vision)
└── Scikit-learn (Analytics)
```

## 2. Database Design

### 2.1 Entity Relationship Diagram

```
Users                    Municipal_Bodies
├── user_id (PK)        ├── body_id (PK)
├── email               ├── name
├── phone               ├── state
├── name                ├── city
├── address             ├── type
├── ward_id (FK)        └── contact_info
├── role
└── created_at          Wards
                        ├── ward_id (PK)
Complaints              ├── ward_number
├── complaint_id (PK)   ├── body_id (FK)
├── user_id (FK)        ├── nagar_sevak_id (FK)
├── ward_id (FK)        └── boundaries
├── category
├── description         Nagar_Sevaks
├── location_lat        ├── sevak_id (PK)
├── location_lng        ├── name
├── status              ├── ward_id (FK)
├── priority            ├── contact
├── created_at          ├── gpi_score
└── resolved_at         └── tenure_start

Votes                   Schemes
├── vote_id (PK)        ├── scheme_id (PK)
├── complaint_id (FK)   ├── name
├── user_id (FK)        ├── description
├── vote_type           ├── eligibility_criteria
├── comment             ├── category
└── created_at          └── application_link

Budget_Allocations      Complaint_Media
├── allocation_id (PK)  ├── media_id (PK)
├── ward_id (FK)        ├── complaint_id (FK)
├── category            ├── file_url
├── allocated_amount    ├── file_type
├── utilized_amount     └── upload_time
├── fiscal_year
└── project_status
```

### 2.2 Key Database Tables

#### Users Table
```sql
CREATE TABLE users (
    user_id INT PRIMARY KEY AUTO_INCREMENT,
    email VARCHAR(255) UNIQUE NOT NULL,
    phone VARCHAR(15) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    name VARCHAR(255) NOT NULL,
    address TEXT,
    ward_id INT,
    role ENUM('citizen', 'nagar_sevak', 'admin') DEFAULT 'citizen',
    income_category ENUM('bpl', 'apl', 'middle', 'high'),
    occupation VARCHAR(100),
    gender ENUM('male', 'female', 'other'),
    category ENUM('general', 'obc', 'sc', 'st'),
    is_verified BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (ward_id) REFERENCES wards(ward_id)
);
```

#### Complaints Table
```sql
CREATE TABLE complaints (
    complaint_id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    ward_id INT NOT NULL,
    category ENUM('roads', 'garbage', 'water_supply', 'street_lights', 'drainage') NOT NULL,
    title VARCHAR(255) NOT NULL,
    description TEXT NOT NULL,
    location_lat DECIMAL(10, 8),
    location_lng DECIMAL(11, 8),
    address TEXT,
    status ENUM('submitted', 'in_progress', 'resolved', 'rejected') DEFAULT 'submitted',
    priority ENUM('low', 'medium', 'high', 'critical') DEFAULT 'medium',
    assigned_to INT,
    resolution_description TEXT,
    citizen_confirmation BOOLEAN DEFAULT FALSE,
    public_votes_support INT DEFAULT 0,
    public_votes_reject INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    resolved_at TIMESTAMP NULL,
    FOREIGN KEY (user_id) REFERENCES users(user_id),
    FOREIGN KEY (ward_id) REFERENCES wards(ward_id),
    FOREIGN KEY (assigned_to) REFERENCES users(user_id)
);
```

### 2.3 Multi-Municipal Scalability Design

```sql
-- Dynamic municipal body mapping
CREATE TABLE municipal_bodies (
    body_id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255) NOT NULL,
    state VARCHAR(100) NOT NULL,
    city VARCHAR(100) NOT NULL,
    type ENUM('corporation', 'council', 'panchayat') NOT NULL,
    contact_info JSON,
    api_endpoints JSON,
    is_active BOOLEAN DEFAULT TRUE
);

-- Flexible ward structure
CREATE TABLE wards (
    ward_id INT PRIMARY KEY AUTO_INCREMENT,
    ward_number VARCHAR(50) NOT NULL,
    body_id INT NOT NULL,
    nagar_sevak_id INT,
    boundaries JSON, -- GeoJSON format
    population INT,
    area_sqkm DECIMAL(10, 4),
    FOREIGN KEY (body_id) REFERENCES municipal_bodies(body_id)
);
```

## 3. API Design

### 3.1 RESTful API Structure

#### Base URL: `https://api.janconnect.gov.in/v1`

#### Authentication Endpoints
```
POST   /auth/register          - User registration
POST   /auth/login             - User login
POST   /auth/verify-otp        - OTP verification
POST   /auth/refresh-token     - Token refresh
POST   /auth/logout            - User logout
```

#### Complaint Management APIs
```
GET    /complaints             - List complaints (with filters)
POST   /complaints             - Create new complaint
GET    /complaints/{id}        - Get complaint details
PUT    /complaints/{id}        - Update complaint
DELETE /complaints/{id}        - Delete complaint
POST   /complaints/{id}/media  - Upload media files
PUT    /complaints/{id}/resolve - Mark complaint as resolved
```

#### Voting System APIs
```
POST   /complaints/{id}/vote   - Cast vote on complaint
GET    /complaints/{id}/votes  - Get voting statistics
POST   /complaints/{id}/comment - Add comment
GET    /complaints/{id}/comments - Get comments
```

#### Analytics APIs
```
GET    /analytics/gpi/{ward_id}     - Get GPI score for ward
GET    /analytics/budget/{ward_id}  - Get budget utilization
GET    /analytics/performance       - Performance metrics
GET    /analytics/trends           - Complaint trends
```

### 3.2 API Response Format

```json
{
  "success": true,
  "data": {
    // Response data
  },
  "message": "Operation successful",
  "timestamp": "2026-02-07T10:30:00Z",
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 150,
    "hasNext": true
  }
}
```

### 3.3 Error Response Format

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input data",
    "details": [
      {
        "field": "email",
        "message": "Invalid email format"
      }
    ]
  },
  "timestamp": "2026-02-07T10:30:00Z"
}
```

## 4. UI/UX Design

### 4.1 Design System

#### Color Palette
```css
:root {
  --primary-blue: #1976D2;
  --secondary-green: #388E3C;
  --accent-orange: #F57C00;
  --error-red: #D32F2F;
  --warning-amber: #FFA000;
  --success-green: #689F38;
  --neutral-gray: #757575;
  --background-light: #FAFAFA;
  --text-primary: #212121;
  --text-secondary: #757575;
}
```

#### Typography
```css
.heading-1 { font: 700 2rem/1.2 'Inter', sans-serif; }
.heading-2 { font: 600 1.5rem/1.3 'Inter', sans-serif; }
.body-text { font: 400 1rem/1.5 'Inter', sans-serif; }
.caption { font: 400 0.875rem/1.4 'Inter', sans-serif; }
```

### 4.2 Component Library

#### Core Components
1. **Header Navigation**
   - Logo and branding
   - User profile dropdown
   - Notification bell
   - Language selector

2. **Complaint Card**
   - Status indicator
   - Category badge
   - Location pin
   - Vote buttons
   - Action menu

3. **Dashboard Widgets**
   - KPI cards
   - Chart containers
   - Progress bars
   - Status indicators

### 4.3 Page Layouts

#### Citizen Dashboard
```
┌─────────────────────────────────────────────────────┐
│ Header Navigation                                   │
├─────────────────────────────────────────────────────┤
│ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐    │
│ │ My Complaints│ │ New Issues  │ │ Resolved    │    │
│ │     15       │ │     8       │ │     7       │    │
│ └─────────────┘ └─────────────┘ └─────────────┘    │
├─────────────────────────────────────────────────────┤
│ ┌─────────────────────────────────────────────────┐ │
│ │           Recent Complaints                     │ │
│ │ ┌─────────────────────────────────────────────┐ │ │
│ │ │ Road Pothole - Ward 15    [In Progress]     │ │ │
│ │ │ 📍 MG Road, Pune          👍 12  👎 2      │ │ │
│ │ └─────────────────────────────────────────────┘ │ │
│ └─────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────┘
```

#### Nagar Sevak Dashboard
```
┌─────────────────────────────────────────────────────┐
│ Ward 15 Dashboard - Rajesh Kumar (GPI: 8.2/10)     │
├─────────────────────────────────────────────────────┤
│ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐    │
│ │ Pending     │ │ In Progress │ │ Budget Used │    │
│ │     23      │ │     12      │ │    78%      │    │
│ └─────────────┘ └─────────────┘ └─────────────┘    │
├─────────────────────────────────────────────────────┤
│ ┌─────────────────────────────────────────────────┐ │
│ │           Priority Complaints                   │ │
│ │ ┌─────────────────────────────────────────────┐ │ │
│ │ │ 🔴 Water Leakage - Critical                 │ │ │
│ │ │ 📍 Sector 12, Block A     👍 45  👎 3      │ │ │
│ │ └─────────────────────────────────────────────┘ │ │
│ └─────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────┘
```

### 4.4 Mobile-First Design

#### Responsive Breakpoints
```css
/* Mobile First */
.container { max-width: 100%; }

/* Tablet */
@media (min-width: 768px) {
  .container { max-width: 750px; }
}

/* Desktop */
@media (min-width: 1024px) {
  .container { max-width: 1200px; }
}
```

## 5. AI/ML Architecture

### 5.1 AI Service Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   NLP Engine    │    │  Computer Vision│    │  Analytics ML   │
│                 │    │     Engine      │    │     Engine      │
├─────────────────┤    ├─────────────────┤    ├─────────────────┤
│ • Text Classify │    │ • Image Analysis│    │ • GPI Calculation│
│ • Sentiment     │    │ • Before/After  │    │ • Trend Analysis│
│ • Priority      │    │ • Issue Detection│    │ • Predictions   │
│ • Auto-tag      │    │ • Quality Check │    │ • Recommendations│
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         └───────────────────────┼───────────────────────┘
                                 │
                    ┌─────────────────┐
                    │   ML Pipeline   │
                    │   Orchestrator  │
                    └─────────────────┘
```

### 5.2 Machine Learning Models

#### Complaint Classification Model
```python
# Text Classification Pipeline
class ComplaintClassifier:
    def __init__(self):
        self.vectorizer = TfidfVectorizer(max_features=5000)
        self.classifier = RandomForestClassifier(n_estimators=100)
        self.categories = ['roads', 'garbage', 'water_supply', 'street_lights', 'drainage']
    
    def preprocess_text(self, text):
        # Text cleaning and preprocessing
        return cleaned_text
    
    def predict_category(self, complaint_text):
        # Return category and confidence score
        return category, confidence
```

#### GPI Calculation Algorithm
```python
class GPICalculator:
    def calculate_gpi(self, nagar_sevak_id, time_period):
        metrics = {
            'resolution_rate': self.get_resolution_rate(nagar_sevak_id),
            'avg_resolution_time': self.get_avg_resolution_time(nagar_sevak_id),
            'public_sentiment': self.get_public_sentiment(nagar_sevak_id),
            'budget_utilization': self.get_budget_utilization(nagar_sevak_id),
            'project_completion': self.get_project_completion(nagar_sevak_id)
        }
        
        # Weighted scoring algorithm
        weights = {
            'resolution_rate': 0.25,
            'avg_resolution_time': 0.20,
            'public_sentiment': 0.20,
            'budget_utilization': 0.20,
            'project_completion': 0.15
        }
        
        gpi_score = sum(metrics[key] * weights[key] for key in metrics)
        return min(10.0, max(0.0, gpi_score))
```

### 5.3 Computer Vision Pipeline

```python
class ImageAnalyzer:
    def __init__(self):
        self.model = cv2.dnn.readNet('issue_detection_model.weights')
    
    def detect_issues(self, image_path):
        # Detect potholes, garbage, broken lights, etc.
        return detected_issues
    
    def compare_before_after(self, before_img, after_img):
        # Calculate similarity and improvement score
        return improvement_score, confidence
```

## 6. Security Design

### 6.1 Authentication & Authorization

#### JWT Token Structure
```json
{
  "header": {
    "alg": "HS256",
    "typ": "JWT"
  },
  "payload": {
    "user_id": 12345,
    "email": "user@example.com",
    "role": "citizen",
    "ward_id": 15,
    "permissions": ["create_complaint", "vote", "comment"],
    "exp": 1640995200,
    "iat": 1640908800
  }
}
```

#### Role-Based Access Control (RBAC)
```javascript
const permissions = {
  citizen: [
    'create_complaint',
    'view_own_complaints',
    'vote_on_complaints',
    'comment_on_complaints',
    'view_schemes'
  ],
  nagar_sevak: [
    'view_ward_complaints',
    'update_complaint_status',
    'upload_resolution_proof',
    'view_ward_analytics',
    'manage_budget_info'
  ],
  admin: [
    'view_all_complaints',
    'manage_users',
    'system_configuration',
    'view_system_analytics',
    'manage_municipal_data'
  ]
};
```

### 6.2 Data Security

#### Encryption Standards
- **Data at Rest**: AES-256 encryption for sensitive data
- **Data in Transit**: TLS 1.3 for all API communications
- **File Storage**: Encrypted storage with access controls
- **Database**: Column-level encryption for PII data

#### Security Headers
```javascript
app.use((req, res, next) => {
  res.setHeader('X-Content-Type-Options', 'nosniff');
  res.setHeader('X-Frame-Options', 'DENY');
  res.setHeader('X-XSS-Protection', '1; mode=block');
  res.setHeader('Strict-Transport-Security', 'max-age=31536000');
  res.setHeader('Content-Security-Policy', "default-src 'self'");
  next();
});
```

## 7. Scalability Design

### 7.1 Horizontal Scaling Strategy

#### Load Balancing Configuration
```nginx
upstream janconnect_backend {
    server backend1:3000 weight=3;
    server backend2:3000 weight=3;
    server backend3:3000 weight=2;
    server backend4:3000 backup;
}

server {
    listen 80;
    server_name api.janconnect.gov.in;
    
    location / {
        proxy_pass http://janconnect_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

#### Database Scaling
```sql
-- Read Replicas Configuration
CREATE REPLICA mysql_read_replica_1 OF mysql_master;
CREATE REPLICA mysql_read_replica_2 OF mysql_master;

-- Sharding Strategy (by municipal body)
CREATE TABLE complaints_mumbai LIKE complaints;
CREATE TABLE complaints_pune LIKE complaints;
CREATE TABLE complaints_delhi LIKE complaints;
```

### 7.2 Caching Strategy

#### Redis Caching Layers
```javascript
// Cache frequently accessed data
const cacheKeys = {
  user_profile: 'user:{user_id}',
  ward_complaints: 'ward:{ward_id}:complaints',
  gpi_scores: 'gpi:{ward_id}:{month}',
  scheme_recommendations: 'schemes:{user_id}'
};

// Cache TTL settings
const cacheTTL = {
  user_profile: 3600,      // 1 hour
  ward_complaints: 300,    // 5 minutes
  gpi_scores: 86400,       // 24 hours
  scheme_recommendations: 7200  // 2 hours
};
```

### 7.3 CDN Configuration

```javascript
// Static asset optimization
const cdnConfig = {
  images: 'https://cdn.janconnect.gov.in/images/',
  videos: 'https://cdn.janconnect.gov.in/videos/',
  documents: 'https://cdn.janconnect.gov.in/docs/',
  static: 'https://cdn.janconnect.gov.in/static/'
};
```

## 8. Integration Design

### 8.1 Municipal Corporation APIs

#### Standardized Integration Interface
```javascript
class MunicipalIntegration {
  constructor(corporationConfig) {
    this.baseURL = corporationConfig.apiEndpoint;
    this.authToken = corporationConfig.authToken;
    this.corporationType = corporationConfig.type;
  }
  
  async syncComplaintData(complaint) {
    // Standardized complaint sync across different municipal systems
    return await this.post('/complaints', this.transformComplaint(complaint));
  }
  
  async getBudgetData(wardId, fiscalYear) {
    // Fetch budget information from municipal systems
    return await this.get(`/budget/${wardId}/${fiscalYear}`);
  }
}
```

### 8.2 Government Scheme Integration

#### Scheme Database Sync
```javascript
class SchemeIntegrator {
  async syncCentralSchemes() {
    // Sync with central government scheme database
    const schemes = await this.fetchFromAPI('https://api.india.gov.in/schemes');
    return this.processSchemes(schemes);
  }
  
  async syncStateSchemes(stateCode) {
    // Sync with state government databases
    const stateAPI = this.getStateAPI(stateCode);
    return await this.fetchFromAPI(stateAPI);
  }
}
```

### 8.3 Third-Party Service Integration

#### Google Maps Integration
```javascript
class LocationService {
  constructor(apiKey) {
    this.apiKey = apiKey;
    this.geocoder = new google.maps.Geocoder();
  }
  
  async reverseGeocode(lat, lng) {
    // Convert coordinates to address
    return new Promise((resolve, reject) => {
      this.geocoder.geocode({
        location: { lat, lng }
      }, (results, status) => {
        if (status === 'OK') {
          resolve(this.parseAddress(results[0]));
        } else {
          reject(new Error('Geocoding failed'));
        }
      });
    });
  }
}
```

### 8.4 Notification Integration

#### Multi-Channel Notification System
```javascript
class NotificationService {
  constructor() {
    this.emailService = new EmailService();
    this.smsService = new SMSService();
    this.pushService = new PushNotificationService();
  }
  
  async sendComplaintUpdate(userId, complaintId, status) {
    const user = await this.getUserPreferences(userId);
    const message = this.generateMessage(complaintId, status);
    
    if (user.emailNotifications) {
      await this.emailService.send(user.email, message);
    }
    
    if (user.smsNotifications) {
      await this.smsService.send(user.phone, message);
    }
    
    if (user.pushNotifications) {
      await this.pushService.send(user.deviceToken, message);
    }
  }
}
```

---

**Document Version**: 1.0  
**Last Updated**: February 7, 2026  
**Prepared for**: JanConnect Hackathon Project