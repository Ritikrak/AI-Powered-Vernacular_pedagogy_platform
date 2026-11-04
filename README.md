# 🌍 AI-Powered Vernacular Pedagogy Platform

### Bridging the Language Gap in Education Through AI

An AI-powered multilingual learning platform built using the **MERN stack** to make education more accessible, inclusive, and effective for tribal and rural communities. The platform helps students understand educational concepts in their native languages by leveraging AI-powered translation, simplified explanations, and real-time classroom communication.

The initial focus is on supporting tribal languages such as **Santhali, Ho, Mundari, and Kurukh**, with Hindi and English as supporting languages.

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Problem Statement](#-problem-statement)
- [Our Solution](#-our-solution)
- [Key Features](#-key-features)
- [Technology Stack](#-technology-stack)
- [System Architecture](#-system-architecture)
- [Platform Workflow](#-platform-workflow)
- [Project Structure](#-project-structure)
- [Installation and Setup](#-installation-and-setup)
- [Environment Variables](#-environment-variables)
- [Running the Application](#-running-the-application)
- [Future Enhancements](#-future-enhancements)
- [Social Impact](#-social-impact)
- [Contributing](#-contributing)
- [License](#-license)

---

## 📖 Overview

Language barriers can make education difficult for students who speak tribal or regional languages at home but are taught primarily in Hindi or English at school.

The **AI-Powered Vernacular Pedagogy Platform** aims to bridge this gap by enabling teachers to communicate educational concepts in languages students understand. Using AI-assisted translation and multilingual learning tools, the platform supports a more inclusive classroom experience.

It is designed for:

- **Students:** Understand lessons in their mother tongue through accessible, simplified content.
- **Teachers:** Deliver lessons more effectively with multilingual teaching assistance.
- **Administrators:** Manage educational content, classroom activities, and learning resources.

The long-term vision is to promote mother-tongue-based learning and improve access to quality education in underserved communities.

## 🚨 Problem Statement

Students from tribal and rural communities often face educational challenges because of differences between their mother tongue and the language used in classrooms.

Major challenges include:

- Difficulty understanding textbooks written in unfamiliar languages.
- Limited availability of digital learning resources in tribal languages.
- Communication gaps between teachers and students.
- Reduced participation when students cannot comfortably express their doubts.
- Limited access to personalized and language-accessible learning tools.

These barriers can affect comprehension, classroom engagement, and academic confidence.

## 💡 Our Solution

We provide an AI-assisted educational platform that helps transform conventional teaching material into language-accessible learning experiences.

The platform aims to:

1. Translate educational content between supported languages.
2. Simplify complex explanations so students can understand concepts more easily.
3. Support real-time classroom communication and multilingual content delivery.
4. Provide a teacher dashboard for managing lessons and educational resources.
5. Offer a simple, student-friendly interface suitable for primary-school learners.
6. Expand access to digital education for tribal and rural communities.

## ✨ Key Features

### 🌐 1. AI-Powered Multilingual Translation

- Translate educational content between Hindi, English, and supported tribal languages.
- Make learning materials more accessible to students who prefer their mother tongue.
- Support language-aware educational content generation where the configured AI provider permits it.

### 🎙️ 2. Real-Time Classroom Translation

- Capture teacher speech through a microphone using speech-to-text services.
- Process recognized text through the server-side translation pipeline.
- Deliver translated text to connected student screens using Socket.IO.
- Help students follow classroom explanations in their preferred language.

*Real-time behavior depends on the speech recognition, translation, and connectivity services configured in the application.*

### 📚 3. Vernacular Learning Content Engine

- Organize educational content for multilingual learning.
- Support translated lessons and simplified explanations.
- Make language-accessible learning resources easier to reuse and manage.

### 👩‍🏫 4. Teacher Dashboard

- Manage classroom learning activities.
- Access lesson resources and translated content.
- Use teacher-oriented tools to prepare and deliver multilingual lessons.

### 🧑‍🎓 5. Student-Friendly Learning Interface

- Provide a clean, accessible interface with large controls and minimal text.
- Display translated classroom content clearly.
- Prioritize ease of use for young learners and first-time digital users.

### 🔄 6. Real-Time Communication

- Use Socket.IO for communication between connected classroom clients.
- Distribute classroom messages and translated content with low communication overhead.

### 🔐 7. Modular and Extensible Architecture

- Use a React frontend and Node.js/Express backend.
- Organize server-side APIs and data access.
- Allow future integration of additional languages, AI providers, and learning resources.

> **Note:** Feature availability depends on the modules and integrations enabled in the deployed version. Translation quality and support for individual tribal languages must be validated with native speakers and educators.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| MongoDB | NoSQL database for application data |
| Express.js | Backend API and server-side routing |
| React.js | Interactive frontend and dashboards |
| Node.js | Backend runtime |
| Socket.IO | Real-time classroom communication |
| AI / LLM APIs | Translation assistance and simplified explanations |
| Speech-to-Text API | Teacher speech recognition, when configured |
| Text-to-Speech API | Optional spoken learning support |
| REST APIs | Communication between frontend and backend |
| Git and GitHub | Version control and collaboration |

**Core stack:** MongoDB, Express.js, React.js, and Node.js (MERN).

## 🏗️ System Architecture

The platform follows a client-server architecture with AI services and real-time communication.

```mermaid
flowchart TD
    A[Teacher] --> B[Microphone / Lesson Input]
    B --> C[Speech-to-Text Service]
    C --> D[Node.js + Express Backend]
    D --> E[AI Translation / Simplification]
    E --> F[Socket.IO Server]
    F --> G[Student React Interface]
    D <--> H[(MongoDB)]
    I[Teacher Dashboard] <--> D
    J[Lesson Repository] <--> D
```

### Architecture Components

- **React frontend:** Provides the teacher dashboard, lesson repository, translation tools, and student interface.
- **Node.js and Express backend:** Processes requests and coordinates application services.
- **AI service layer:** Supports translation and educational text simplification.
- **Socket.IO:** Delivers real-time classroom updates to connected clients.
- **MongoDB:** Stores application data according to the configured data model.
- **Speech services:** Convert spoken classroom input into text when speech recognition is enabled.

## 🔄 Platform Workflow

1. The teacher provides lesson content or speaks through the classroom interface.
2. A configured speech-to-text service converts speech into text, if required.
3. The backend receives the text and identifies the requested target language.
4. The AI translation service processes the content.
5. The backend returns the translated or simplified content.
6. Socket.IO distributes classroom updates to connected student interfaces.
7. Students read the lesson in their selected language and follow the teacher's explanation.

## 📂 Project Structure

The exact structure may differ depending on your repository. A typical MERN layout is:

```text
vernacular-pedagogy-platform/
├── client/                 # React frontend
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   └── App.jsx
│   └── package.json
│
├── server/                 # Node.js + Express backend
│   ├── config/
│   ├── controllers/
│   ├── routes/
│   ├── models/
│   ├── middleware/
│   ├── services/
│   ├── app.js
│   ├── server.js
│   └── package.json
│
├── .gitignore
└── README.md
```

Adjust the directory names to match your actual repository.

## ⚙️ Installation and Setup

### Prerequisites

Install the following before running the project:

- [Node.js](https://nodejs.org/) and npm
- [MongoDB](https://www.mongodb.com/) or a MongoDB Atlas connection
- Git
- API credentials for the AI and speech services you choose to use

### 1. Clone the Repository

```bash
git clone https://github.com/Ritikrak/Vernacular_pedagogy_platform.git
cd Vernacular_pedagogy_platform
```

If the project is hosted in another repository or branch, use its corresponding URL and branch.

### 2. Install Dependencies

For a project with separate frontend and backend directories:

```bash
cd server
npm install

cd ../client
npm install
```

If your repository uses a different directory structure, run `npm install` in the directories containing the respective `package.json` files.

### 3. Configure Environment Variables

Create a `.env` file in the backend directory and configure the required variables.

Example:

```env
PORT=8000
MONGODB_URI=mongodb://127.0.0.1:27017/vernacular_classroom
GEMINI_API_KEY=your_gemini_api_key
CLIENT_URL=http://localhost:5173
```

The variable names must match those read by your application. Add any additional keys required by your configured speech, translation, or text-to-speech providers.

**Security:** Never commit API keys, database credentials, or other secrets to GitHub. Keep `.env` files out of version control.

### 4. Start the Backend

```bash
cd server
npm run dev
```

If the project does not define a `dev` script, use the start command specified in its `package.json`.

### 5. Start the Frontend

Open another terminal:

```bash
cd client
npm run dev
```

Open the local URL displayed by the frontend development server.

## 🔑 Environment Variables

| Variable | Description |
|---|---|
| `PORT` | Port used by the backend server |
| `MONGODB_URI` | MongoDB connection string |
| `GEMINI_API_KEY` | API key for Gemini, if used by the project |
| `CLIENT_URL` | Frontend origin for CORS configuration |

Additional variables may be necessary depending on your selected providers and application configuration.

## 🚀 Running the Application

Once the frontend and backend are running:

1. Open the application in your browser.
2. Navigate to the teacher or student interface.
3. Select the available source and target languages.
4. Enter lesson text or use the configured speech input.
5. Request translation or simplified educational content.
6. View the resulting content in the appropriate classroom interface.
7. Test real-time delivery with multiple connected clients if Socket.IO classroom features are enabled.

For development, check the browser console and backend logs if an API request, database connection, or AI integration fails.

## 🔮 Future Enhancements

- **More tribal languages:** Improve coverage of Santhali, Ho, Mundari, Kurukh, and other underserved languages.
- **Voice-based learning:** Add reliable text-to-speech and speech recognition for supported languages.
- **Offline-first learning:** Cache lessons and learning materials for low-connectivity areas.
- **Personalized learning:** Adapt explanations and exercises to individual student progress.
- **Interactive assessments:** Add quizzes, practice questions, and feedback in the learner's preferred language.
- **Teacher analytics:** Provide insights into lesson engagement and learning outcomes.
- **Community-verified translations:** Collaborate with native speakers and local educators to improve terminology and cultural accuracy.
- **Accessible mobile experience:** Optimize the platform for affordable Android devices and low-bandwidth networks.

## 🌱 Social Impact

The platform aims to contribute to more inclusive and equitable education by:

- Reducing language barriers in primary education.
- Supporting mother-tongue-based learning.
- Increasing access to educational resources in underserved communities.
- Helping teachers communicate concepts more effectively.
- Promoting the preservation and digital representation of tribal languages.

AI-generated translations should complement—not replace—teachers, native speakers, and local educational expertise. Community validation is essential for culturally appropriate and accurate learning material.

## 🤝 Contributing

Contributions, ideas, and feedback are welcome!

1. Fork the repository.
2. Create a feature branch.

   ```bash
   git checkout -b feature/your-feature-name
   ```

3. Make your changes and test them.
4. Commit your work.

   ```bash
   git commit -m "Add your feature description"
   ```

5. Push your branch and open a Pull Request.

When contributing language resources, please prioritize linguistic accuracy, community consent, and culturally appropriate educational content.

## 📄 License

No license has been specified here. Add a `LICENSE` file and update this section once you choose an appropriate open-source license.

---

## ❤️ Our Vision

**Education should not be limited by the language a student speaks.**

Through AI, vernacular learning, and inclusive technology, the AI-Powered Vernacular Pedagogy Platform aims to make quality education more accessible to tribal and rural learners—one language, one lesson, and one classroom at a time.

**Made with ❤️ for inclusive education and digital language accessibility.**
