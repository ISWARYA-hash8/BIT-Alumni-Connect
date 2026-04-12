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
