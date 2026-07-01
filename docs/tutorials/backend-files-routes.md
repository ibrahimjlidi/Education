# Backend Files and Routes

This chapter explains the most important backend files and how they work together in a professional MERN project.

## 1. The main backend files

A typical backend project contains these files:

```text
backend/
├── package.json
├── .env
└── src/
    ├── server.js
    ├── controllers/
    ├── models/
    ├── routes/
    ├── middleware/
    └── utils/
```

## 2. server.js

The file `server.js` is the entry point of the backend.

It is responsible for:

- starting the server
- connecting to MongoDB
- loading environment variables
- registering routes
- listening on a port

Example:

```js
const express = require('express');
const mongoose = require('mongoose');
const dotenv = require('dotenv');

dotenv.config();

const app = express();
app.use(express.json());

app.get('/', (req, res) => {
  res.send('Backend is working');
});

mongoose.connect(process.env.MONGO_URI)
  .then(() => {
    app.listen(5000, () => {
      console.log('Server running on port 5000');
    });
  })
  .catch((err) => console.log(err));
```

## 3. models

The `models` folder contains the database schemas.

Example of a `Student.js` model:

```js
const mongoose = require('mongoose');

const studentSchema = new mongoose.Schema({
  name: String,
  email: String,
  course: String
});

module.exports = mongoose.model('Student', studentSchema);
```

### Why models are important

Models define how data is stored in MongoDB. They make the application organized and predictable.

## 4. controllers

The `controllers` folder contains the logic for each feature.

Example:

```js
const Student = require('../models/Student');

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

### Role of controllers

Controllers receive requests from the routes and decide what should happen.

## 5. routes

The `routes` folder contains API endpoints.

Example:

```js
const express = require('express');
const { createStudent } = require('../controllers/studentController');

const router = express.Router();

router.post('/students', createStudent);

module.exports = router;
```

### What students should learn

Routes tell the server what to do when the frontend sends a request.

## 6. middleware

Middleware is used for tasks such as:

- validation
- authentication
- logging
- error handling

Example:

```js
function logger(req, res, next) {
  console.log('Request received');
  next();
}
```

## 7. How everything connects

The flow is:

1. The frontend sends a request
2. The route receives it
3. The controller handles the logic
4. The model interacts with MongoDB
5. The response is sent back to the frontend

## 8. Complete demo example

Here is a small demo backend example that students can build step by step.

### Example folder structure

```text
backend/
├── src/
│   ├── server.js
│   ├── models/
│   │   └── Student.js
│   ├── controllers/
│   │   └── studentController.js
│   └── routes/
│       └── studentRoutes.js
```

### server.js

```js
const express = require('express');
const mongoose = require('mongoose');
const dotenv = require('dotenv');
const studentRoutes = require('./routes/studentRoutes');

dotenv.config();

const app = express();
app.use(express.json());
app.use('/api', studentRoutes);

mongoose.connect(process.env.MONGO_URI)
  .then(() => {
    app.listen(5000, () => console.log('Demo backend running on port 5000'));
  })
  .catch((err) => console.log(err));
```

### Student model

```js
const mongoose = require('mongoose');

const studentSchema = new mongoose.Schema({
  name: String,
  email: String,
  course: String
});

module.exports = mongoose.model('Student', studentSchema);
```

### Controller

```js
const Student = require('../models/Student');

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

### Route

```js
const express = require('express');
const { createStudent } = require('../controllers/studentController');

const router = express.Router();
router.post('/students', createStudent);

module.exports = router;
```

### Demo result

When the frontend sends a POST request to `/api/students`, the backend saves the student into MongoDB and returns the created data.

## 9. Teaching tip for instructors

Ask students to trace one request from the frontend to the database and back. This helps them understand the architecture clearly.
