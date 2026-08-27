# 📝 Vibe Coding To-Do List

### An AI-assisted productivity workspace built with Google AI Studio

A modern, feature-rich productivity and task management web application created through **natural-language vibe coding with Google AI Studio**.

The project goes beyond a traditional To-Do list by combining task management, planning, productivity analytics, hydration tracking, reminders, Google authentication, cloud synchronization, Gmail integration, and Google Sheets synchronization into a single workspace.

---

## ✨ Overview

**Vibe Coding To-Do List** explores how far a complete application can be developed by describing requirements and desired behavior in natural language and allowing an AI coding environment to generate and refine the implementation.

The application provides a centralized workspace where users can:

* Create and manage tasks
* Organize tasks by priority and category
* Set due dates and notes
* Search, filter, and sort tasks
* Track productivity statistics
* Plan daily priorities
* Schedule tasks
* Monitor hydration
* Create quick doodles
* Synchronize tasks with Firebase Firestore
* Sign in with Google
* Send task reminders through Gmail
* Synchronize tasks with Google Sheets
* Work locally when not authenticated

The application is built as a React + TypeScript application using Vite, Firebase, Google APIs, Tailwind CSS, Motion, Lucide icons, and Recharts.

---

## 🎯 Project Goals

This project was created with three primary goals:

1. **Explore Vibe Coding**
   Build a functional application by communicating requirements through natural language rather than manually implementing every part of the application.

2. **Build a Real Productivity Application**
   Go beyond a simple CRUD demonstration and create a multi-feature productivity workspace.

3. **Explore AI-Assisted Software Development**
   Understand how AI-assisted development can be used for application architecture, UI development, feature implementation, integrations, debugging, and iterative refinement.

---

## 🚀 Key Features

### 📋 Task Management

* Create new tasks
* Edit task information
* Mark tasks as completed
* Delete tasks
* Add task notes
* Assign priorities
* Assign categories
* Set due dates
* Track completion dates
* Inline task editing
* Task ownership handling

---

### 🔎 Search, Filtering & Sorting

Manage large task lists with built-in organization tools.

**Search**

* Search tasks by text

**Filters**

* All tasks
* Completed tasks
* Pending tasks
* Category-based filtering

**Sorting**

* Newest first
* Oldest first
* Additional task-oriented sorting options

---

### 📊 Productivity Dashboard

The dashboard provides an overview of the user's productivity and planning activity.

It includes:

* Task statistics
* Completion information
* Priority overview
* Upcoming tasks
* Productivity indicators
* Daily planning information

---

### 📅 Planner

The planner provides a more structured way to manage upcoming work.

Tasks scheduled for today and tomorrow can be surfaced automatically, making it easier to focus on immediate priorities.

---

### ⭐ Top 3 Priorities

A dedicated productivity component helps users focus on their most important tasks instead of treating every task equally.

---

### ⏰ Scheduling & Reminders

Tasks can contain due dates and scheduling information.

The application can identify overdue tasks and provide reminder functionality.

Users can:

* Send a reminder for an individual task
* Send reminders for multiple overdue tasks
* Identify overdue incomplete tasks
* Send reminder emails through Gmail

---

### 📧 Gmail Integration

The application integrates with Gmail through Google's API and OAuth authorization.

This enables the application to send task reminder emails directly from the authenticated Google account.

Example use case:

> A task becomes overdue → the user selects the reminder option → Gmail authorization is obtained → an email reminder is sent to the task's configured email address.

---

### 📊 Google Sheets Synchronization

Tasks can also be synchronized with Google Sheets.

The application supports:

* Creating a dedicated spreadsheet
* Connecting the application to the spreadsheet
* Synchronizing existing tasks
* Adding newly created tasks to the spreadsheet
* Manually synchronizing all tasks
* Enabling/disabling synchronization
* Disconnecting the spreadsheet

This makes Google Sheets available as an additional task data and reporting surface.

---

### 🔐 Google Authentication

The application supports Google authentication through Firebase Authentication.

Authenticated users can access cloud-backed task management while unauthenticated users can continue using the application locally.

---

### ☁️ Firebase Firestore

Authenticated task data is synchronized with **Cloud Firestore**.

The application uses Firestore for:

* Tasks
* Hydration records
* User-associated data
* Real-time synchronization

Firestore listeners allow changes to be reflected in the application without requiring a manual refresh.

---

### 💾 Local Storage Fallback

The application is designed to remain useful even when a user is not signed in.

When unauthenticated:

* Tasks are stored in browser local storage
* Hydration records are stored locally
* The application can operate without cloud synchronization

When a user authenticates, locally created tasks can be migrated to the cloud.

This creates a useful **local-first → cloud-synchronized** experience.

---

### 💧 Hydration Tracker

The application includes a lightweight hydration tracking feature.

Users can record daily water intake and monitor hydration information alongside their productivity tasks.

Hydration information can be stored locally or synchronized with Firestore for authenticated users.

---

### 🎨 Doodle Pad

A built-in interactive doodle area allows users to create quick sketches or handwritten-style notes directly inside the productivity workspace.

This is useful for:

* Quick ideas
* Visual notes
* Brainstorming
* Simple sketches

---

### 📈 Reports & Analytics

The application includes a reports and analytics section designed to provide a higher-level view of productivity.

The project uses **Recharts** for data visualization.

Potential insights include:

* Task completion
* Task distribution
* Priority distribution
* Productivity trends
* Planning statistics

---

## 🧠 Vibe Coding Approach

The defining characteristic of this project is its development methodology.

Instead of treating AI as only a code-completion tool, the project uses **natural-language instructions as the primary development interface**.

The workflow can be summarized as:

```text
Idea
  ↓
Natural-language requirements
  ↓
Google AI Studio
  ↓
AI-generated implementation
  ↓
Run & test
  ↓
Identify issues
  ↓
Natural-language refinement
  ↓
Feature iteration
  ↓
Working application
```

This project demonstrates how AI-assisted development can be used for:

* UI generation
* Component creation
* Feature implementation
* Application logic
* API integrations
* Firebase integration
* Authentication
* Error handling
* Iterative debugging
* UX improvements

---

## 🏗️ Architecture

```text
┌───────────────────────────────────────────┐
│             React Frontend                │
│                                           │
│  Dashboard │ Planner │ Reports │ Tasks   │
│                                           │
│  Forms │ Filters │ Scheduler │ Analytics  │
└───────────────────┬───────────────────────┘
                    │
                    ▼
┌───────────────────────────────────────────┐
│          Application State & Logic        │
│                                           │
│  Task Management                          │
│  Filtering & Sorting                      │
│  Planning                                │
│  Hydration Tracking                       │
│  Reminder Management                      │
└───────────────┬───────────────┬───────────┘
                │               │
        ┌───────▼──────┐ ┌──────▼─────────┐
        │   Firebase   │ │ Google APIs    │
        │              │ │                │
        │ Auth         │ │ Gmail          │
        │ Firestore    │ │ Google Sheets  │
        └──────────────┘ └────────────────┘
                │
                ▼
        ┌────────────────┐
        │ Local Storage  │
        │ Offline        │
        │ Fallback       │
        └────────────────┘
```

---

## 🛠️ Technology Stack

| Technology           | Purpose                                     |
| -------------------- | ------------------------------------------- |
| **React 19**         | Frontend UI                                 |
| **TypeScript**       | Type-safe application development           |
| **Vite**             | Development server and build tooling        |
| **Tailwind CSS**     | UI styling                                  |
| **Firebase**         | Authentication and cloud services           |
| **Cloud Firestore**  | Real-time task and hydration data           |
| **Google APIs**      | Gmail and Google Sheets integration         |
| **Google AI Studio** | AI-assisted / vibe coding development       |
| **Motion**           | UI animations and transitions               |
| **Lucide React**     | Interface icons                             |
| **Recharts**         | Analytics and data visualization            |
| **Express**          | Supporting application/server functionality |

The current dependency configuration includes React, Firebase, Google GenAI, Tailwind, Motion, Lucide React, Recharts, Vite, TypeScript, Express, and related tooling.

---

## 📁 Project Structure

```text
Vibe-Coding---Google-AI-Studio---ToDoList/
│
├── assets/
│   └── .aistudio/
│
├── src/
│   ├── components/
│   │   ├── Dashboard components
│   │   ├── Task components
│   │   ├── Planner components
│   │   ├── Analytics components
│   │   ├── Authentication components
│   │   ├── Hydration tracker
│   │   ├── Scheduler
│   │   ├── Doodle canvas
│   │   └── Supporting UI components
│   │
│   ├── utils/
│   │   └── Google Sheets synchronization
│   │
│   ├── App.tsx
│   ├── firebase.ts
│   ├── index.css
│   ├── main.tsx
│   └── types.ts
│
├── .env.example
├── firebase-applet-config.json
├── firebase-blueprint.json
├── firestore.rules
├── index.html
├── metadata.json
├── package.json
├── package-lock.json
├── tsconfig.json
└── vite.config.ts
```

The repository currently separates reusable UI components and utility functionality under `src/components` and `src/utils`, with Firebase configuration and application types in the main `src` directory.

---

## ⚙️ Getting Started

### Prerequisites

Make sure the following are installed:

* Node.js
* npm
* A Firebase project
* Google authentication configured for Firebase
* Required Google API access for Gmail and Google Sheets features

---

### 1. Clone the Repository

```bash
git clone <repository-url>
cd Vibe-Coding---Google-AI-Studio---ToDoList
```

---

### 2. Install Dependencies

```bash
npm install
```

---

### 3. Configure Environment Variables

Create a local `.env` file based on `.env.example`.

The project expects configuration for:

```env
GEMINI_API_KEY="YOUR_GEMINI_API_KEY"
APP_URL="YOUR_APP_URL"
```

Do **not** commit real API keys or secrets to GitHub.

The repository already provides an `.env.example` template for these values.

---

### 4. Configure Firebase

Configure your Firebase project and ensure the required services are enabled.

The application uses Firebase Authentication and Cloud Firestore.

The repository includes Firebase-related configuration files and Firestore security rules.

---

### 5. Start the Development Server

```bash
npm run dev
```

The Vite development server is configured to run on port `3000`.

Open the application in your browser at:

```text
http://localhost:3000
```

---

## 📦 Available Scripts

| Command           | Description                             |
| ----------------- | --------------------------------------- |
| `npm run dev`     | Start the development server            |
| `npm run build`   | Create a production build               |
| `npm run preview` | Preview the production build            |
| `npm run lint`    | Run TypeScript type checking            |
| `npm run clean`   | Remove generated build/server artifacts |

These commands are defined in the project's current `package.json`.

---

## 🔒 Security Considerations

This application works with authentication and third-party Google services, so configuration should be handled carefully.

### Never commit:

* API keys
* OAuth secrets
* Private credentials
* Service-account credentials
* Personal access tokens

### Recommended practices:

* Keep secrets in environment variables
* Use Firebase security rules to control Firestore access
* Restrict OAuth scopes to only what is required
* Configure authorized domains correctly
* Review Google API permissions before deployment

---

## 🧪 Development & Testing

Before deploying changes, it is recommended to verify:

### Task Management

* [ ] Create a task
* [ ] Edit a task
* [ ] Complete a task
* [ ] Delete a task
* [ ] Search tasks
* [ ] Filter tasks
* [ ] Sort tasks
* [ ] Set a due date

### Authentication

* [ ] Sign in with Google
* [ ] Sign out
* [ ] Verify authenticated task synchronization
* [ ] Verify local fallback when signed out

### Firebase

* [ ] Create Firestore task
* [ ] Update Firestore task
* [ ] Delete Firestore task
* [ ] Verify real-time synchronization

### Google Integrations

* [ ] Connect Google Sheets
* [ ] Synchronize tasks
* [ ] Disconnect Google Sheets
* [ ] Authorize Gmail
* [ ] Send an individual reminder
* [ ] Send overdue reminders

### Productivity Features

* [ ] Test planner
* [ ] Test hydration tracker
* [ ] Test doodle pad
* [ ] Review analytics

---

## 🌱 Future Enhancements

Potential improvements for future versions include:

* 🤖 AI-powered task suggestions
* 🧠 Natural-language task creation
* 📅 Calendar integration
* 🔔 Browser push notifications
* 🔄 Recurring tasks
* 👥 Shared task lists
* 📱 Progressive Web App support
* 🌙 Advanced theme customization
* 📊 More detailed productivity analytics
* 🧩 Custom productivity workflows
* 🔐 More granular role and permission management
* ☁️ Production deployment configuration
* 🧪 Automated unit and integration tests

---

## 🎓 What This Project Demonstrates

This project demonstrates practical experience with:

* Modern React development
* TypeScript
* Component-based architecture
* Vite
* Firebase Authentication
* Cloud Firestore
* Real-time data synchronization
* Local-first application behavior
* Google OAuth
* Gmail API integration
* Google Sheets API integration
* Data visualization
* UI animation
* Responsive productivity interfaces
* AI-assisted application development
* Natural-language software development
* Iterative vibe-coding workflows

---

## 💡 Why This Project Is Different

Traditional To-Do applications generally focus on three operations:

```text
Create → Complete → Delete
```

This project expands the concept into a complete productivity workspace:

```text
              ┌──────────────┐
              │    Tasks     │
              └──────┬───────┘
                     │
      ┌──────────────┼──────────────┐
      ▼              ▼              ▼
   Planner        Analytics      Reminders
      │              │              │
      ▼              ▼              ▼
 Priorities       Reports        Gmail
      │
      ▼
 Hydration ─── Doodles ─── Google Sheets
                     │
                     ▼
              Firebase Cloud
```

The result is a productivity environment rather than simply a list of tasks.

---

## 🤖 Built with Vibe Coding

This project is an experiment in **AI-assisted software development using Google AI Studio**.

The core philosophy is:

> **Describe the outcome. Iterate on the implementation. Validate the result.**

Rather than manually writing every component from scratch, natural-language instructions were used to guide the development process and progressively shape the application.

This makes the repository useful not only as a productivity application, but also as a practical demonstration of modern **AI-assisted development and vibe coding**.


## 🚀 Deployment

The application can be built for production using:

```bash
npm run build
```

The generated production assets can then be deployed to a suitable static hosting or application hosting platform configured for the project.

Before deployment, make sure:

* Firebase Authentication is configured for the production domain
* Firestore rules are reviewed
* Google OAuth authorized domains are configured
* Required Google APIs are enabled
* Production environment variables are configured
* API credentials are not exposed in source control

---

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome.

A typical contribution workflow is:

```text
Fork
  ↓
Create a feature branch
  ↓
Make your changes
  ↓
Test locally
  ↓
Commit
  ↓
Push
  ↓
Open a Pull Request
```

Please keep changes focused and document significant functionality or architectural changes.

---

## 📄 License

This project contains source code released under the **Apache License 2.0**, as indicated in the source files.

See the repository for the complete license information.

---

## 👨‍💻 Author

**Niki Kothari**

Software Developer | Generative AI Learner | AI-Assisted Application Development

This project is part of an exploration of modern AI-assisted development workflows and practical application building with Google AI Studio.

---

## ⭐ Support the Project

If you find this project interesting or useful:

* ⭐ Star the repository
* 🍴 Fork it
* 🐛 Report issues
* 💡 Suggest improvements
* 🤝 Contribute enhancements

---

### 📝 Project Summary

**Vibe Coding To-Do List** is a modern productivity workspace built with React, TypeScript, Firebase, Google APIs, and AI-assisted development through Google AI Studio.

It demonstrates how natural-language-driven development can be used to transform an initial idea into a multi-feature application with authentication, cloud synchronization, productivity tools, analytics, and external API integrations.

**Built with curiosity. Built with AI. Built through Vibe Coding. 🚀**
