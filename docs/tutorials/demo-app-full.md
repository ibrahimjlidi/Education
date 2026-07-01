# Full Demo App: Backend + Frontend Together

This chapter presents a complete demo application that combines the backend and frontend in one realistic example.

The goal is to help students see how all the pieces work together in a real project.

---

## 1. Project idea

Build a small student management app called "EduInsight Demo".

The app will allow users to:

- view a list of students
- add a new student
- save the student in MongoDB
- display the result in a React interface

---

## 2. Final project structure

```text
mern-demo-app/
├── backend/
│   ├── package.json
│   ├── .env
│   └── src/
│       ├── server.js
│       ├── models/
│       │   └── Student.js
│       ├── controllers
│       │   └── studentController.js
│       └── routes
│           └── studentRoutes.js
├── frontend/
│   ├── package.json
│   └── src/
│       ├── App.jsx
│       ├── main.jsx
│       ├── index.css
│       ├── components
│       │   └── StudentForm.jsx
│       └── services
│           └── studentService.js
└── README.md
```

---

## 3. Backend code

### 3.1 server.js

```js
const express = require('express');
const mongoose = require('mongoose');
const cors = require('cors');
const dotenv = require('dotenv');
const studentRoutes = require('./routes/studentRoutes');

dotenv.config();

const app = express();
const PORT = process.env.PORT || 5000;

app.use(cors());
app.use(express.json());
app.use('/api', studentRoutes);

mongoose.connect(process.env.MONGO_URI)
  .then(() => {
    console.log('MongoDB connected');
    app.listen(PORT, () => {
      console.log(`Server running on port ${PORT}`);
    });
  })
  .catch((err) => {
    console.error(err);
  });
```

### 3.2 Student model

```js
const mongoose = require('mongoose');

const studentSchema = new mongoose.Schema({
  name: { type: String, required: true },
  email: { type: String, required: true },
  course: { type: String, required: true }
}, { timestamps: true });

module.exports = mongoose.model('Student', studentSchema);
```

### 3.3 Controller

```js
const Student = require('../models/Student');

exports.getStudents = async (req, res) => {
  try {
    const students = await Student.find();
    res.json(students);
  } catch (error) {
    res.status(500).json({ message: error.message });
  }
};

exports.createStudent = async (req, res) => {
  try {
    const student = new Student(req.body);
    await student.save();
    res.status(201).json(student);
  } catch (error) {
    res.status(500).json({ message: error.message });
  }
};
```

### 3.4 Routes

```js
const express = require('express');
const { getStudents, createStudent } = require('../controllers/studentController');

const router = express.Router();

router.get('/students', getStudents);
router.post('/students', createStudent);

module.exports = router;
```

### 3.5 Environment file

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/eduinsight-demo
```

---

## 4. Frontend code

### 4.1 App.jsx

```jsx
import { useEffect, useState } from 'react';
import StudentForm from './components/StudentForm';
import { getStudents, createStudent } from './services/studentService';

function App() {
  const [students, setStudents] = useState([]);
  const [message, setMessage] = useState('');

  useEffect(() => {
    loadStudents();
  }, []);

  const loadStudents = async () => {
    const data = await getStudents();
    setStudents(data);
  };

  const handleCreate = async (student) => {
    const newStudent = await createStudent(student);
    setStudents([...students, newStudent]);
    setMessage('Student added successfully');
  };

  return (
    <div className="min-h-screen bg-slate-100 p-8">
      <div className="mx-auto max-w-4xl rounded-xl bg-white p-6 shadow-lg">
        <h1 className="text-2xl font-bold">EduInsight Demo</h1>
        <p className="mt-2 text-slate-600">Manage students with React and Node.js</p>

        <StudentForm onCreate={handleCreate} />

        {message && <p className="mt-4 text-green-600">{message}</p>}

        <h2 className="mt-6 text-xl font-semibold">Student List</h2>
        <ul className="mt-4 space-y-2">
          {students.map((student) => (
            <li key={student._id} className="rounded border p-3">
              {student.name} - {student.course}
            </li>
          ))}
        </ul>
      </div>
    </div>
  );
}

export default App;
```

### 4.2 StudentForm.jsx

```jsx
import { useState } from 'react';

function StudentForm({ onCreate }) {
  const [form, setForm] = useState({ name: '', email: '', course: '' });

  const handleSubmit = (e) => {
    e.preventDefault();
    onCreate(form);
    setForm({ name: '', email: '', course: '' });
  };

  return (
    <form onSubmit={handleSubmit} className="mt-6 space-y-4">
      <input
        className="w-full rounded border p-2"
        placeholder="Name"
        value={form.name}
        onChange={(e) => setForm({ ...form, name: e.target.value })}
      />
      <input
        className="w-full rounded border p-2"
        placeholder="Email"
        value={form.email}
        onChange={(e) => setForm({ ...form, email: e.target.value })}
      />
      <input
        className="w-full rounded border p-2"
        placeholder="Course"
        value={form.course}
        onChange={(e) => setForm({ ...form, course: e.target.value })}
      />
      <button className="rounded bg-blue-600 px-4 py-2 text-white">Add Student</button>
    </form>
  );
}

export default StudentForm;
```

### 4.3 studentService.js

```js
export async function getStudents() {
  const response = await fetch('http://localhost:5000/api/students');
  return response.json();
}

export async function createStudent(student) {
  const response = await fetch('http://localhost:5000/api/students', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(student)
  });

  return response.json();
}
```

---

## 5. How it works

1. The frontend loads the student list from the backend.
2. The user fills the form and submits it.
3. The frontend sends the data to the backend API.
4. The backend saves the student in MongoDB.
5. The frontend updates the list instantly.

---

## 6. What students learn from this demo

By building this demo, students understand:

- how full-stack apps are structured
- how frontend and backend communicate
- how React components work
- how MongoDB stores data
- how API routes connect everything

---

## 7. Teaching suggestion

Ask students to run the project and explain each step aloud:

- what happens when the page loads,
- what happens when the form is submitted,
- where the data is stored,
- and how the response is displayed.
