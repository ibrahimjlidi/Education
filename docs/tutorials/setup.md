# Project Setup From Zero to Hero

This chapter shows students how to build the project structure step by step, from the first folder to a professional architecture.

## 1. Create the main project folder

Start by creating the root folder for your application:

```bash
mkdir mern-ai-docs
cd mern-ai-docs
```

This folder will contain both the backend and the frontend.

## 2. Create the backend and frontend folders

```bash
mkdir backend frontend
```

At this stage, the project looks like this:

```text
mern-ai-docs/
├── backend/
└── frontend/
```

## 3. Initialize the backend

Go into the backend folder and initialize the Node.js project:

```bash
cd backend
npm init -y
```

This creates a package.json file.

### Backend folder structure

You will later organize the backend like this:

```text
backend/
├── package.json
├── .env
├── src/
│   ├── server.js
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   └── utils/
```

### What each folder means

- src/: contains the application source code
- controllers/: handles business logic
- models/: defines the database structure
- routes/: manages API endpoints
- middleware/: handles authentication, validation, and logging
- utils/: contains helper functions

## 4. Initialize the frontend

Now go back to the project root and create the frontend:

```bash
cd ../frontend
npm create vite@latest . -- --template react
```

This creates a modern React app with Vite.

### Frontend folder structure

The frontend will look like this:

```text
frontend/
├── package.json
├── index.html
├── vite.config.js
├── src/
│   ├── main.jsx
│   ├── App.jsx
│   ├── App.css
│   ├── index.css
│   ├── components/
│   ├── pages/
│   ├── layouts/
│   ├── services/
│   ├── hooks/
│   └── store/
```

### What each folder means

- components/: reusable UI parts such as buttons, cards, forms
- pages/: each page of the application
- layouts/: shared page layouts
- services/: API calls to the backend
- hooks/: reusable logic for React
- store/: global state management

## 5. Install the main dependencies

Inside the backend:

```bash
npm install express mongoose cors dotenv
```

Inside the frontend:

```bash
npm install
```

## 6. Create the first files

At this stage, students should understand that a real project is made of many small files.

### Backend files to create

- server.js: starts the backend server
- .env: stores environment variables
- routes/studentRoutes.js: API routes
- models/Student.js: database schema
- controllers/studentController.js: logic for creating and reading students

### Frontend files to create

- src/App.jsx: main React component
- src/main.jsx: application entry point
- src/index.css: Tailwind or global styles
- src/components/Sidebar.jsx: navigation component
- src/pages/Dashboard.jsx: dashboard page

## 7. Final project structure

After the project is fully organized, it should look like this:

```text
mern-ai-docs/
├── backend/
│   ├── package.json
│   ├── .env
│   └── src/
│       ├── server.js
│       ├── controllers/
│       ├── models/
│       ├── routes/
│       ├── middleware/
│       └── utils/
├── frontend/
│   ├── package.json
│   ├── index.html
│   ├── vite.config.js
│   └── src/
│       ├── main.jsx
│       ├── App.jsx
│       ├── index.css
│       ├── components/
│       ├── pages/
│       ├── layouts/
│       ├── services/
│       ├── hooks/
│       └── store/
└── README.md
```

## 8. Teaching message for students

Explain that building a project is not only about writing code. It is also about organizing files correctly so the application stays clean, scalable, and easy to maintain.

That is the difference between a beginner project and a professional one.
