# 🎓 Alumni Networking & Engagement Platform

A centralized web-based platform designed to manage alumni data, enhance networking and enable continuous engagement between alumni and the institution.

---

## 🚀 Features

* 🔐 Secure Authentication using Google OAuth 2.0
* 📊 Bulk Alumni Upload (CSV Support)
* 🤝 Mentorship System (Request & Connect)
* 📢 Events & Announcements
* 🧑‍💼 Admin Dashboard
* ⚡ Redis Caching for Faster Data Retrieval

---

## 🛠️ Tech Stack

* **Frontend:** React + Tailwind CSS
* **Backend:** Spring Boot
* **Database:** MySQL
* **Cache:** Redis
* **Authentication:** Google OAuth 2.0

---
##  COMPLETE SYSTEM FLOW (Comprehensive)
 
```mermaid
graph TD
    Start([👤 User Access]) --> OAuth{Google OAuth<br/>Login}
    OAuth -->|User Authenticates| Validate[Validate Token<br/>Spring Boot API]
    Validate --> RoleCheck{Check User<br/>Role}
    
    RoleCheck -->|Admin| AdminDash["🔐 Admin Dashboard<br/>Analytics & Management"]
    RoleCheck -->|Alumni| AlumniDash["👥 Alumni Dashboard<br/>Network & Engagement"]
    
    %% ADMIN FLOW
    AdminDash --> AdminOptions["Admin Functions"]
    AdminOptions --> CSV["📤 CSV Upload<br/>Alumni Records"]
    AdminOptions --> ManageAlumni["✏️ Manage Alumni<br/>Edit/Delete Records"]
    AdminOptions --> CreateEvents["📅 Create Events<br/>Networking Sessions"]
    AdminOptions --> Reports["📊 View Reports<br/>Analytics & Stats"]
    
    CSV --> ProcessCSV["Parse & Validate<br/>Check Duplicates"]
    ManageAlumni --> UpdateDB["Update MySQL<br/>Cache in Redis"]
    CreateEvents --> EventDB["Store Event<br/>Send Notifications"]
    Reports --> Analytics["Generate Reports<br/>User Engagement Metrics"]
    
    %% ALUMNI FLOW
    AlumniDash --> AlumniOptions["Alumni Functions"]
    AlumniOptions --> ViewProfile["👤 View Profile<br/>Personal Information"]
    AlumniOptions --> BrowseDir["🔍 Browse Directory<br/>Search Alumni"]
    AlumniOptions --> Mentorship["🤝 Mentorship<br/>Request/Mentor"]
    AlumniOptions --> Events["📅 Events<br/>RSVP & Participate"]
    AlumniOptions --> Community["💬 Community<br/>Posts & Comments"]
    
    ViewProfile --> ProfileDB["Fetch from Cache<br/>or Database"]
    BrowseDir --> SearchDB["Search with Filters<br/>Pagination"]
    Mentorship --> MentorDB["Create Request<br/>Send Notification"]
    Events --> EventReg["Register for Event<br/>Add to RSVP"]
    Community --> PostDB["Create/Read Posts<br/>Comments & Likes"]
    
    %% BACKEND LAYER
    ProcessCSV --> Backend["⚙️ Spring Boot Backend<br/>Business Logic & API"]
    UpdateDB --> Backend
    EventDB --> Backend
    Analytics --> Backend
    ProfileDB --> Backend
    SearchDB --> Backend
    MentorDB --> Backend
    EventReg --> Backend
    PostDB --> Backend
    
    %% DATA LAYER
    Backend --> Cache["💾 Redis Cache<br/>Session & Data Caching"]
    Backend --> Database["🗄️ MySQL Database<br/>Persistent Storage"]
    
    Cache --> Refresh["Fast Retrieval<br/>TTL Management"]
    Database --> CRUD["CREATE/READ/UPDATE<br/>DELETE Operations"]
    
    Refresh --> Response["📤 Response to<br/>Frontend"]
    CRUD --> Response
    
    Response --> FrontEnd["⚛️ React Frontend<br/>Render UI"]
    FrontEnd --> End([✅ User Views Data])
    
    style Start fill:#e1f5ff
    style OAuth fill:#fff3e0
    style Validate fill:#f3e5f5
    style RoleCheck fill:#ffebee
    style AdminDash fill:#e8f5e9
    style AlumniDash fill:#fce4ec
    style Backend fill:#ede7f6
    style Cache fill:#c8e6c9
    style Database fill:#ffcdd2
    style Response fill:#b3e5fc
    style FrontEnd fill:#fff9c4
    style End fill:#c8e6c9
```
 
---
## ⚙️ Project Setup

### 🔹 1. Clone Repository

```bash
git clone https://github.com/your-username/your-repo.git
cd your-repo
```

---

## 🔹 2. Backend Setup (Spring Boot)

### Requirements:

* Java 17+
* Maven
* MySQL
* Redis

---

## 🔹 3. Environment Variables Setup

Create a `.env` file in backend root:

```env
GOOGLE_CLIENT_ID=your_real_google_client_id
GOOGLE_CLIENT_SECRET=your_real_google_client_secret
GOOGLE_REDIRECT_URI=copy it from google client

SPRING_DATASOURCE_URL=jdbc:mysql://localhost:3306/alumni_db
SPRING_DATASOURCE_USERNAME=root
SPRING_DATASOURCE_PASSWORD=your_password

REDIS_HOST=localhost
REDIS_PORT=6379
```

---

## 🔹 4. application.properties Configuration

```properties
spring.security.oauth2.client.registration.google.client-id=${GOOGLE_CLIENT_ID}
spring.security.oauth2.client.registration.google.client-secret=${GOOGLE_CLIENT_SECRET}
spring.security.oauth2.client.registration.google.scope=openid,profile,email
spring.security.oauth2.client.registration.google.redirect-uri=${GOOGLE_REDIRECT_URI}

spring.datasource.url=${SPRING_DATASOURCE_URL}
spring.datasource.username=${SPRING_DATASOURCE_USERNAME}
spring.datasource.password=${SPRING_DATASOURCE_PASSWORD}

spring.redis.host=${REDIS_HOST}
spring.redis.port=${REDIS_PORT}

spring.cache.type=redis
```

---

## 🔹 5. Google OAuth Setup

1. Go to Google Cloud Console
2. Create OAuth Client ID
3. Select **Web Application**
4. Add Redirect URI : copy it from google console client



5. Copy Client ID & Secret → paste in `.env`

---

## 🔹 6. Run Backend

```bash
mvn spring-boot:run
```

---

## 🔹 7. Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

---

## ⚡ Redis Usage

Redis is used for caching frequently accessed data to improve performance.

### Use Cases:

* Alumni directory caching
* Dashboard statistics
* Frequently accessed profiles

### Benefits:

* ⚡ Faster response time
* 📉 Reduced database load
* 📈 Improved scalability

---

## 📂 CSV Upload Format

Upload alumni data in this format:

```csv
email,name,batchYear,department
user1@gmail.com,xyz,2020,ECE
```

---

## 🔐 Security Best Practices

* `.env` file is NOT pushed to GitHub
* `.env.example` contains only dummy values
* OAuth credentials are secured using environment variables

---

## 🧪 Test Google Login

Open in browser:

```bash
http://localhost:8080/oauth2/authorization/google
```

---

## 👨‍💻 User Roles

### 🔹 Admin

* Manage alumni data
* Upload CSV files
* Create and manage events
* Monitor user activity

### 🔹 Alumni

* View alumni directory
* Connect with other alumni
* Request mentorship
* Participate in events

---

## 📌 Future Enhancements

* AI-based mentorship matching
* Alumni job referral system
* Email/notification system
* Mobile application

---

## 📄 License

This project is developed for academic purposes.

---

## 🙌 Acknowledgement

Developed as a Final Year Project to improve alumni engagement and institutional connectivity.
