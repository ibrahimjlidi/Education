# Frontend Pages and Components

This chapter explains how the frontend is organized in a professional React application.

## 1. Main frontend folders

A modern React frontend usually has this structure:

```text
frontend/
├── src/
│   ├── main.jsx
│   ├── App.jsx
│   ├── index.css
│   ├── components/
│   ├── pages/
│   ├── layouts/
│   ├── services/
│   ├── hooks/
│   └── store/
```

## 2. components

Components are reusable blocks of UI.

Examples:

- Header
- Sidebar
- StudentCard
- Button
- FormInput

Example:

```jsx
function Header() {
  return <h1 className="text-2xl font-bold">EduInsight</h1>;
}

export default Header;
```

## 3. pages

Pages represent the different screens of the app.

Examples:

- Dashboard page
- Students page
- Courses page
- Quizzes page

Example:

```jsx
function Dashboard() {
  return <div>Welcome to the dashboard</div>;
}
```

## 4. layouts

Layouts define shared visual structure such as:

- sidebar + main content
- header + page body
- footer

## 5. services

The `services` folder is used to communicate with the backend API.

Example:

```js
export async function getStudents() {
  const response = await fetch('http://localhost:5000/api/students');
  return response.json();
}
```

## 6. hooks

Hooks are reusable logic used inside React components.

Example:

```js
import { useState } from 'react';

function useCounter() {
  const [count, setCount] = useState(0);
  return { count, setCount };
}
```

## 7. store

The store is used for global state.

This is useful for:

- authentication
- user data
- theme
- cart or dashboard data

## 8. Complete demo example

Here is a small frontend demo that shows how components, pages, and services work together.

### Example project structure

```text
frontend/src/
├── App.jsx
├── main.jsx
├── components/
│   └── Header.jsx
├── pages/
│   └── Dashboard.jsx
└── services/
    └── studentService.js
```

### App.jsx

```jsx
import Header from './components/Header';
import Dashboard from './pages/Dashboard';

function App() {
  return (
    <div>
      <Header />
      <Dashboard />
    </div>
  );
}

export default App;
```

### Header.jsx

```jsx
function Header() {
  return <h1 className="text-2xl font-bold">EduInsight Demo</h1>;
}

export default Header;
```

### Dashboard.jsx

```jsx
import { useEffect, useState } from 'react';
import { getStudents } from '../services/studentService';

function Dashboard() {
  const [students, setStudents] = useState([]);

  useEffect(() => {
    getStudents().then(setStudents);
  }, []);

  return (
    <div>
      <h2>Students</h2>
      <ul>
        {students.map((student) => (
          <li key={student._id}>{student.name}</li>
        ))}
      </ul>
    </div>
  );
}

export default Dashboard;
```

### studentService.js

```js
export async function getStudents() {
  const response = await fetch('http://localhost:5000/api/students');
  return response.json();
}
```

### Demo result

When the app loads, it fetches student data from the backend and displays it on the dashboard page.

## 9. Teaching tip

Ask students to identify which parts belong to components, pages, and services. This encourages architectural thinking.
