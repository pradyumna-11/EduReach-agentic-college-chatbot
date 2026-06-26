# 🎓 EduReach – Agentic AI College Chatbot

EduReach is a full-stack AI-powered college assistance platform designed to simplify the admission journey for students. It combines an intelligent **Agentic RAG chatbot**, an **AI Voice Counselor**, and a modern college website into a single application, enabling students to instantly access accurate information about admissions, courses, fees, placements, faculty, and campus life.

Unlike traditional college websites that require users to navigate multiple pages or contact the admissions office, EduReach provides a conversational AI experience powered by **Google Gemini**, allowing students to receive contextual and up-to-date answers 24/7.

---

# 🚀 Features

## 🤖 Agentic RAG Chatbot

* AI-powered chatbot using Google Gemini.
* Agent autonomously searches the college knowledge base.
* Answers queries about:

  * Admissions
  * Courses
  * Fee Structure
  * Placements
  * Scholarships
  * Faculty
  * Campus Facilities
* Context-aware responses using Retrieval-Augmented Generation (RAG).

---

## 📞 AI Voice Counselor

Students can request a phone call from an AI counselor.

Features include:

* AI outbound phone calls
* Natural voice conversations
* Answers admission-related questions
* Real-time interaction powered by AI

---

## 🔐 Authentication

* User Registration
* User Login
* JWT Authentication
* Password Encryption
* Protected Routes
* Premium AI features accessible only to authenticated users

---

## 🌐 Responsive College Website

The platform includes:

* Hero Landing Page
* About College
* Achievements
* Courses
* Popular Mentors
* Student Life
* Campus Events
* Placement Statistics
* Hiring Partners
* Contact Section
* Responsive Design

---

## 🔒 Smart Content Gating

### Visitors

* View introductory college information
* Browse courses and mentors
* Chat feature locked
* Voice counselor locked
* Signup popup appears automatically

### Logged-in Students

* Unlimited AI Chat
* AI Voice Calls
* Student Life Section
* Campus Events
* Placement Insights
* Complete website access

---

# 🛠 Tech Stack

## Frontend

* React.js
* TypeScript
* HTML5
* CSS3
* JavaScript
* Axios
* React Router

## Backend

* Node.js
* Express.js

## Database

* MongoDB Atlas

## Authentication

* JWT
* BcryptJS

## Artificial Intelligence

* Google Gemini API
* Agentic AI
* Retrieval-Augmented Generation (RAG)
* Tool Calling

---

# 📂 Project Structure

```text
EduReach/
│
├── client/
│   ├── src/
│   ├── components/
│   ├── pages/
│   ├── context/
│   ├── services/
│   └── assets/
│
├── server/
│   ├── controllers/
│   ├── routes/
│   ├── middleware/
│   ├── models/
│   ├── services/
│   ├── config/
│   └── utils/
│
└── README.md
```

---

# ⚙️ Installation

## Clone Repository

```bash
git clone https://github.com/pradyumna-11/EduReach-agentic-college-chatbot.git
```

```bash
cd edureach
```

---

## Install Frontend

```bash
cd client
npm install
```

---

## Install Backend

```bash
cd server
npm install
```

---

## 🔑 Environment Variables

Create a `.env` file inside the `server` directory and add the following variables:

```env
# Server Configuration
PORT=5000
NODE_ENV=development

# Database
MONGODB_URI=your_mongodb_atlas_connection_string

# Authentication
JWT_SECRET=your_secure_jwt_secret
JWT_EXPIRES_IN=7d

# Frontend URL
CLIENT_URL=http://localhost:5173

# Google Gemini API
GOOGLE_API_KEY=your_google_gemini_api_key

# Vapi AI (Voice Agent)
VAPI_API_KEY=your_vapi_api_key
VAPI_PHONE_NUMBER_ID=your_vapi_phone_number_id
VAPI_ASSISTANT_ID=your_vapi_assistant_id
```

---

# ▶️ Run the Project

### Backend

```bash
npm run dev
```

### Frontend

```bash
npm run dev
```

---

# 📌 Core Functionalities

* Secure Authentication using JWT
* AI-powered College Chatbot
* Agentic RAG Search
* Google Gemini Integration
* AI Voice Counselor
* REST APIs
* MongoDB Integration
* Protected Routes
* Responsive UI
* Dynamic Homepage
* Content Gating
* Session-based Signup Popup

---

# 🤖 How the Agent Works

1. Student asks a question.
2. The AI agent understands the intent.
3. The agent searches the college knowledge base.
4. Relevant information is retrieved.
5. Google Gemini generates a contextual response.
6. The answer is returned to the student in real time.

---

# 📈 Future Enhancements

* Multi-language Support
* Admin Dashboard
* Analytics Dashboard
* College Knowledge Base Management
* Student Application Tracking
* Email Notifications
* Appointment Booking
* WhatsApp Integration
* Multi-college Support
* Live Human Handoff

---

# 📚 Learning Outcomes

* Full Stack MERN Development
* TypeScript Development
* REST API Design
* JWT Authentication
* MongoDB Atlas Integration
* AI Application Development
* Agentic AI Workflows
* Retrieval-Augmented Generation (RAG)
* Google Gemini API Integration
* Secure Backend Development
* Responsive UI Design

---

# 👨‍💻 Author

**Pradyumna Sikhakolli**

If you found this project useful, feel free to ⭐ the repository.
