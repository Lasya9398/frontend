# Artificial Intelligence Enabled Smart Tourism Safety System

## Project Overview

A comprehensive full-stack web application that helps tourists travel safely and efficiently by providing real-time information about:
- Hotel availability and room capacity
- Crowd levels at tourist attractions
- Safety status at various locations
- Emergency alerts and notifications
- AI-driven smart recommendations

## Project Structure

```
smart-tourism-system/
├── backend/                          # Spring Boot Application
│   ├── src/main/java/com/tourism/
│   │   ├── SmartTourismApplication.java       # Main application class
│   │   ├── controller/                        # REST API endpoints
│   │   │   ├── AuthController.java
│   │   │   ├── HotelController.java
│   │   │   ├── TouristPlaceController.java
│   │   │   └── AlertController.java
│   │   ├── service/                           # Business logic layer
│   │   │   ├── UserService.java
│   │   │   ├── HotelService.java
│   │   │   ├── TouristPlaceService.java
│   │   │   └── AlertService.java
│   │   ├── repository/                        # Data access layer
│   │   │   ├── UserRepository.java
│   │   │   ├── HotelRepository.java
│   │   │   ├── TouristPlaceRepository.java
│   │   │   └── AlertRepository.java
│   │   ├── model/                             # Entity classes
│   │   │   ├── User.java
│   │   │   ├── Hotel.java
│   │   │   ├── TouristPlace.java
│   │   │   └── Alert.java
│   │   └── config/                            # Configuration classes
│   ├── src/main/resources/
│   │   └── application.properties             # Spring Boot configuration
│   └── build.gradle                           # Gradle build file
│
├── frontend/                         # React Application
│   ├── public/
│   │   └── index.html
│   ├── src/
│   │   ├── components/                        # Reusable components
│   │   │   ├── Navbar.js
│   │   │   └── ProtectedRoute.js
│   │   ├── pages/                             # Page components
│   │   │   ├── Login.js
│   │   │   ├── Register.js
│   │   │   ├── TouristDashboard.js
│   │   │   └── AdminDashboard.js
│   │   ├── services/
│   │   │   └── ApiService.js                  # API calls (Axios)
│   │   ├── utils/
│   │   │   └── helpers.js                     # Utility functions
│   │   ├── styles/                            # CSS files
│   │   │   ├── Auth.css
│   │   │   ├── Dashboard.css
│   │   │   └── Navbar.css
│   │   ├── App.js                             # Main app component
│   │   ├── App.css
│   │   ├── index.js
│   │   └── index.css
│   └── package.json
│
└── DATABASE_SCHEMA.sql                        # MySQL database schema
```

## Technology Stack

### Backend
- **Framework**: Spring Boot 3.1.0
- **Language**: Java 17
- **Database**: MySQL 8.0+
- **Build Tool**: Gradle
- **Architecture**: Layered (Controller → Service → Repository → Model)

### Frontend
- **Library**: React 18.2.0
- **Routing**: React Router v6
- **HTTP Client**: Axios
- **Styling**: CSS3
- **Charts**: Chart.js with react-chartjs-2

### Database
- **MySQL 8.0+** with JPA/Hibernate ORM

## Features

### User Management
- User Registration (Tourist role by default)
- User Login with validation
- Profile management
- Admin role for system administrators

### Hotel Management
- View all hotels with availability
- Filter hotels by city
- Display hotel amenities and safety ratings
- Check CCTV availability
- Room availability status (AVAILABLE, LIMITED, FULL)

### Tourist Places Management
- View all tourist attractions
- Real-time crowd level monitoring:
  - LOW: < 100 people
  - MEDIUM: 100-300 people
  - HIGH: > 300 people
- Safety status tracking (SAFE, MODERATE, ALERT)
- Display location information (address, coordinates)
- Place categorization (MONUMENT, BEACH, TEMPLE, etc.)

### Alert System
- Real-time emergency alerts
- Safety alerts for locations
- Crowd-related warnings
- Weather and information alerts
- Alert severity levels (LOW, MEDIUM, HIGH, CRITICAL)
- SOS emergency button for immediate help

### Admin Dashboard
- System statistics overview
- Hotel management (Create, Read, Update, Delete)
- Tourist place management
- Alert monitoring and management
- Crowd level updates
- Safety status management

### Tourist Dashboard
- View available hotels
- Browse tourist places
- Check crowd levels with color codes
- Monitor safety status
- View active alerts
- Emergency SOS button
- Filter locations by city

## API Endpoints

### Authentication APIs
```
POST   /api/auth/register       - Register new user
POST   /api/auth/login          - Login user
GET    /api/auth/profile/{id}   - Get user profile
```

### Hotel APIs
```
GET    /api/hotels              - Get all hotels
GET    /api/hotels/{id}         - Get hotel by ID
GET    /api/hotels/city/{city}  - Get hotels by city
GET    /api/hotels/available/list - Get available hotels
POST   /api/hotels              - Create new hotel (Admin)
PUT    /api/hotels/{id}         - Update hotel (Admin)
PATCH  /api/hotels/{id}/availability - Update availability (Admin)
DELETE /api/hotels/{id}         - Delete hotel (Admin)
```

### Tourist Place APIs
```
GET    /api/places              - Get all places
GET    /api/places/{id}         - Get place by ID
GET    /api/places/city/{city}  - Get places by city
GET    /api/places/crowd/{level} - Get places by crowd level
GET    /api/places/critical/list - Get high-risk places
POST   /api/places              - Create new place (Admin)
PUT    /api/places/{id}         - Update place (Admin)
PATCH  /api/places/{id}/crowd   - Update crowd count (Admin)
PATCH  /api/places/{id}/safety  - Update safety status (Admin)
DELETE /api/places/{id}         - Delete place (Admin)
```

### Alert APIs
```
GET    /api/alerts              - Get all alerts
GET    /api/alerts/{id}         - Get alert by ID
GET    /api/alerts/active/list  - Get active alerts
GET    /api/alerts/severity/{severity} - Get alerts by severity
POST   /api/alerts              - Create alert (Admin)
POST   /api/alerts/emergency    - Create emergency alert (SOS)
POST   /api/alerts/safety       - Create safety alert
POST   /api/alerts/crowd        - Create crowd alert
PATCH  /api/alerts/{id}/close   - Close alert
DELETE /api/alerts/{id}         - Delete alert
```

## Sample API Requests & Responses

### Register User
**Request:**
```bash
curl -X POST http://localhost:8080/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe",
    "email": "john@example.com",
    "password": "securepass123"
  }'
```

**Response:**
```json
{
  "success": true,
  "message": "User registered successfully",
  "userId": 1,
  "email": "john@example.com"
}
```

### Login User
**Request:**
```bash
curl -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "john@example.com",
    "password": "securepass123"
  }'
```

**Response:**
```json
{
  "success": true,
  "message": "Login successful",
  "userId": 1,
  "name": "John Doe",
  "email": "john@example.com",
  "role": "TOURIST",
  "token": "jwt-token-1"
}
```

### Get All Hotels
**Request:**
```bash
curl -X GET http://localhost:8080/api/hotels
```

**Response:**
```json
{
  "success": true,
  "count": 5,
  "data": [
    {
      "id": 1,
      "name": "Grand Hotel Mumbai",
      "totalRooms": 100,
      "availableRooms": 25,
      "safetyRating": 4.8,
      "cctvAvailable": true,
      "address": "123 Marine Drive",
      "city": "Mumbai",
      "availabilityStatus": "LIMITED"
    }
  ]
}
```

### Get Tourist Places by City
**Request:**
```bash
curl -X GET http://localhost:8080/api/places/city/Mumbai
```

**Response:**
```json
{
  "success": true,
  "count": 2,
  "city": "Mumbai",
  "data": [
    {
      "id": 1,
      "name": "Gateway of India",
      "crowdCount": 450,
      "crowdLevel": "HIGH",
      "safetyStatus": "MODERATE",
      "address": "Waterfront",
      "city": "Mumbai",
      "type": "MONUMENT",
      "latitude": 18.9596,
      "longitude": 72.8295
    }
  ]
}
```

### Create Emergency Alert
**Request:**
```bash
curl -X POST http://localhost:8080/api/alerts/emergency \
  -H "Content-Type: application/json" \
  -d '{
    "message": "Emergency assistance needed",
    "location": "Gateway of India, Mumbai"
  }'
```

**Response:**
```json
{
  "success": true,
  "message": "Emergency alert created successfully",
  "data": {
    "id": 15,
    "message": "Emergency assistance needed",
    "type": "EMERGENCY",
    "severity": "CRITICAL",
    "location": "Gateway of India, Mumbai",
    "timestamp": "2024-03-24T15:30:00",
    "isActive": true
  }
}
```

### Update Place Crowd Count (Admin)
**Request:**
```bash
curl -X PATCH http://localhost:8080/api/places/1/crowd \
  -H "Content-Type: application/json" \
  -d '{
    "crowdCount": 320
  }'
```

**Response:**
```json
{
  "success": true,
  "message": "Crowd count updated successfully",
  "crowdCount": 320
}
```

## Installation & Setup

### Prerequisites
- **Java 17+** installed
- **Node.js 16+** and npm installed
- **MySQL 8.0+** server running
- **Gradle** (included with wrapper)

### Backend Setup

1. **Navigate to backend directory:**
   ```bash
   cd backend
   ```

2. **Create MySQL Database:**
   ```bash
   mysql -u root -p < DATABASE_SCHEMA.sql
   ```
   Or run the SQL file manually in your MySQL client.

3. **Update Application Properties:**
   Edit `src/main/resources/application.properties`:
   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/smart_tourism_db
   spring.datasource.username=root
   spring.datasource.password=your_password
   ```

4. **Build and Run:**
   ```bash
   # Using Gradle wrapper
   ./gradlew clean build
   ./gradlew bootRun
   ```
   
   The backend will start at `http://localhost:8080`

### Frontend Setup

1. **Navigate to frontend directory:**
   ```bash
   cd frontend
   ```

2. **Install Dependencies:**
   ```bash
   npm install
   ```

3. **Start Development Server:**
   ```bash
   npm start
   ```
   
   The frontend will open at `http://localhost:3000`

4. **Build for Production:**
   ```bash
   npm run build
   ```

## Usage

### Tourist User Flow
1. Register/Login at `http://localhost:3000`
2. View available hotels filtered by city
3. Check tourist places with crowd levels
4. Monitor safety status of locations
5. Use SOS button for emergencies
6. View active alerts

### Admin User Flow
1. Login with admin credentials
2. Access Admin Dashboard
3. Add/Edit/Delete hotels and tourist places
4. Update crowd counts and safety status
5. Monitor all alerts in the system
6. View system statistics

## Testing the Application

### Sample Credentials
- **Tourist Account:**
  - Email: `tourist1@example.com`
  - Password: `password123`

- **Admin Account:**
  - Email: `admin@example.com`
  - Password: `password123`

### Testing with cURL
See the "Sample API Requests & Responses" section above for example API calls.

## Key Features Implemented

✓ Layered Architecture (Controller-Service-Repository-Model)
✓ JPA/Hibernate ORM with Spring Data
✓ RESTful API design
✓ Exception handling
✓ Data validation
✓ SQL database with relationships
✓ React components with hooks
✓ React Router navigation
✓ Axios HTTP client
✓ Local storage for user session
✓ Protected routes with authentication
✓ Responsive UI design
✓ Color-coded status indicators
✓ Real-time data filtering

## Crowd Level Logic

```
Crowd Count < 100        → LOW (Green)
Crowd Count 100-300      → MEDIUM (Yellow)
Crowd Count > 300        → HIGH (Red)
```

## Safety Status Logic

```
SAFE     → All clear, no issues (Green)
MODERATE → Minor concerns, proceed with caution (Yellow)
ALERT    → Critical safety issues, avoid area (Red)
```

## Hotel Availability Logic

```
Available Rooms = 0           → FULL (Red)
Available Rooms < Total/2     → LIMITED (Yellow)
Available Rooms >= Total/2    → AVAILABLE (Green)
```

## Database Relationships

```
Users (1) ──→ (Many) Alerts
Hotels (1) ──→ (Many) Bookings (Future)
Tourist Places (1) ──→ (Many) Alerts
```

## Future Enhancements

- JWT Token-based authentication
- Real-time notifications WebSocket
- Mobile app using React Native
- AI/ML prediction models for crowd analysis
- Weather integration APIs
- Google Maps integration
- Payment gateway integration
- User ratings and reviews
- Booking system
- Email notifications
- SMS alerts

## Security Considerations

- Implement JWT authentication
- Add password encryption (BCrypt)
- Input validation and sanitization
- CORS configuration
- Rate limiting on APIs
- SQL injection prevention
- XSS protection

## Performance Optimization

- Database indexing on frequently searched columns
- Pagination for large datasets
- Caching strategies
- Lazy loading in React
- API response optimization

## Troubleshooting

### Backend Issues
1. **Port 8080 already in use:**
   ```bash
   # Change port in application.properties:
   server.port=8081
   ```

2. **Database connection failed:**
   - Verify MySQL is running
   - Check database credentials in application.properties
   - Ensure database exists: `smart_tourism_db`

3. **Gradle build fails:**
   ```bash
   ./gradlew clean
   ./gradlew build --stacktrace
   ```

### Frontend Issues
1. **CORS error:**
   - Backend has CORS enabled for localhost:3000
   - Verify `@CrossOrigin` annotations in controllers

2. **API calls failing:**
   - Verify backend is running on port 8080
   - Check API_BASE_URL in ApiService.js
   - Check browser console for errors

3. **Build issues:**
   ```bash
   rm -rf node_modules package-lock.json
   npm install
   npm start
   ```

## License

This project is provided as-is for educational purposes.

## Support

For issues or questions, please refer to the documentation or create an issue in the repository.

---

**Project Version:** 1.0.0  
**Last Updated:** March 2024
