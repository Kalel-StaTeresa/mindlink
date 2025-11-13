# 🧠 MindLink: Mental Health Support Hub  

**MindLink** is a web-based platform designed to promote emotional well-being among students by providing a safe and confidential space to **journal**, **track moods**, and **connect with peers or counselors**.  

> “Your mind matters — connect, express, and heal with MindLink.”  

---

## 🌟 Concept  

MindLink empowers students to take control of their mental health journey.  
The platform allows them to:  
- Express daily thoughts through journaling  
- Reflect on emotional patterns using a mood tracker  
- Reach out anonymously to trained peers or counselors for support  
- Access curated mental health resources and hotlines  

---

## ⚙️ Core Features  

### 🗓️ Daily Mood Tracker & Journal  
- Users can log their daily emotions with a simple mood scale and optional journal entry  
- Data visualized through interactive mood charts  

### 💬 Anonymous Chat  
- Confidential chat system connecting students with volunteer peers or counselors  
- Powered by **Laravel WebSockets** or **Firebase Realtime Database**  

### 📚 Resources Section  
- Curated articles, coping strategies, and hotline numbers for immediate help  

### 🛠️ Admin Dashboard  
- Manage user accounts, view anonymized platform activity, and update resources  

---

## 💻 Tech Stack  

| Layer | Technology |
|-------|-------------|
| **Backend** | Laravel (PHP 8+) |
| **Frontend** | Blade Templates / Bootstrap / Vue.js (optional) |
| **Real-time Chat** | Laravel WebSockets / Firebase |
| **Database** | MySQL |
| **Charts** | Chart.js / ApexCharts |
| **Authentication** | Laravel Breeze / Sanctum |
| **Hosting** | Laravel Forge / Shared Hosting |

---

## 🧩 System Modules  

1. **User Module**  
   - Register / Login  
   - Profile settings  
   - View personal mood history  

2. **Mood Tracker Module**  
   - Create, Read, Update, Delete (CRUD) mood entries  
   - Generate daily/weekly/monthly mood summaries  

3. **Journal Module**  
   - Write and store private journal entries  

4. **Chat Module**  
   - Anonymous real-time messaging  
   - Support role-based matching (peer / counselor)  

5. **Admin Module**  
   - Manage resources  
   - Moderate chat requests  
   - Generate activity reports  

---

## 🧠 Future Enhancements  
- AI-powered sentiment analysis for journal insights  
- Push notifications for daily check-ins  
- Group support rooms or wellness events  

---

## 🚀 Getting Started  

### Prerequisites  
- PHP 8.1+  
- Composer  
- Node.js & npm  
- MySQL  
