# 🧭 PathFinder AI

PathFinder AI is an **AI-powered roadmap generator** that helps users achieve their learning or career goals efficiently.  
Simply enter your **target objective**, **proficiency level**, and **number of days**, and PathFinder AI will generate a **personalized roadmap** with clear **deadlines**, **progress tracking**, and a **visual prerequisite graph** to guide your journey.

---

## 🚀 Features

### 🧩 Core Functionality
- **Goal-Based Roadmap Generation** – Generate a custom learning plan based on your goal, skill level, and duration.
- **AI-Powered Task Breakdown** – Automatically divides your goal into smaller, actionable milestones.
- **Deadline Scheduling** – Assigns realistic deadlines for each task.

### 📊 Tracking & Visualization
- **Progress Tracking** – Mark tasks as completed and monitor your progress.
- **Prerequisite Graph** – Visualize dependencies between concepts in a dynamic graph.
- **Dashboard Overview** – View all roadmaps and completion stats at a glance.

### ⚙️ Technical Overview
- **Frontend (React + Tailwind CSS)**
  - Responsive and clean user interface.
  - Dashboard for roadmaps and progress tracking.
  - API integration for dynamic roadmap generation.
- **Backend (Node.js + Express + MongoDB)**
  - RESTful APIs for roadmap management and tracking.
  - AI integration for generating structured roadmaps.
  - Secure and scalable MongoDB schema.

---

## 🏗️ Project Structure



PathFinder-AI/
│
├── frontend/              # React.js Frontend
│   ├── src/
│   ├── public/
│   └── package.json
│
├── backend/               # Node.js + Express Backend
│   ├── routes/
│   ├── models/
│   ├── controllers/
│   ├── server.js
│   └── package.json
│
└── README.md

````

---

## ⚡ Getting Started

### Prerequisites
- Node.js (>= 18.x)
- npm or yarn
- MongoDB (local or Atlas)

### 🔧 Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/PathFinder-AI.git
   cd PathFinder-AI
````

2. **Install dependencies**

   ```bash
   cd frontend
   npm install
   cd ../backend
   npm install
   ```

3. **Set up environment variables**
   In `backend/.env`:

   ```
   MONGO_URI=your_mongodb_connection_string
   PORT=5000
   OPENAI_API_KEY=your_openai_api_key
   ```

4. **Run the app**
   Open two terminals:

   ```bash
   # Run frontend
   cd frontend
   npm run dev

   # Run backend
   cd backend
   npm start
   ```

---

## 🧠 How It Works

1. **User Input**

   * Enter your goal (e.g., “Learn Web Development”)
   * Select proficiency (Beginner / Intermediate / Advanced)
   * Set duration (e.g., 30 days)

2. **AI Generation**

   * Backend uses AI to create a step-by-step roadmap with deadlines.

3. **Tracking**

   * Mark completed tasks and view progress percentage.

4. **Visualization**

   * See prerequisite relationships in a graph-based view.

---

## 🧩 Tech Stack

| Layer         | Technology             |
| ------------- | ---------------------- |
| Frontend      | React.js, Tailwind CSS |
| Backend       | Node.js, Express       |
| Database      | MongoDB                |
| AI Engine     | OpenAI API             |
| Visualization | D3.js / React Flow     |

---

## 🗓️ Example Use Case

**Goal:** Learn Full Stack Web Development
**Proficiency:** Beginner
**Duration:** 60 Days

Output includes:

* A 60-day structured roadmap (Frontend → Backend → Deployment)
* Automatic deadlines
* Prerequisite graph linking core concepts
* Real-time progress updates

---

## 🔮 Future Enhancements

* 📅 Calendar and email integration for reminders
* 🤖 Adaptive roadmap updates based on user pace
* 📱 Mobile version for quick access
* 🧩 Enhanced analytics for performance insights

---

## 🤝 Contributing

Contributions are welcome!

1. Fork this repository
2. Create your feature branch (`git checkout -b feature/new-feature`)
3. Commit your changes (`git commit -m "Add new feature"`)
4. Push to the branch (`git push origin feature/new-feature`)
5. Open a pull request

---

## 📜 License

This project is licensed under the **MIT License**.

---

## 👨‍💻 Author

**Yash Kumar**
MERN Stack Developer | Competitive Programmer

* 🌐 [GitHub](https://github.com/)
* 💼 [LinkedIn](https://linkedin.com/in/)

```
```
