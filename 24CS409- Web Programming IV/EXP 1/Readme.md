# EXPERIMENT 01

## Title
Introduction to MERN Stack

## Aim
To understand the MERN stack and build a simple full-stack app using MongoDB, Express.js, React and Node.js.

## Algorithm
1. Install Node.js and MongoDB.
2. Create a server folder and install express, mongoose, cors and dotenv.
3. Write server.js with a /api/hello route and connect to MongoDB.
4. Create a React app (client) using Vite.
5. In React, fetch /api/hello and display the message.
6. Run the server and client, and check the output in the browser.

## Software Required
MongoDB / Node.js / Express.js / React

## Program

Commands:
```
npm init -y
npm install express mongoose cors dotenv
npm create vite@latest client -- --template react
```

**server/server.js**
```javascript
require('dotenv').config();
const express = require('express');
const mongoose = require('mongoose');
const cors = require('cors');

const app = express();
app.use(cors());

app.get('/api/hello', (req, res) => {
  res.json({ message: 'Hello from Express and MongoDB' });
});

mongoose.connect(process.env.MONGO_URI)
  .then(() => {
    console.log('MongoDB connected');
    app.listen(5000, () => console.log('Server running on port 5000'));
  })
  .catch(err => console.log(err));
```

**client/src/App.jsx**
```javascript
import { useEffect, useState } from 'react';

export default function App() {
  const [msg, setMsg] = useState('Loading...');

  useEffect(() => {
    fetch('http://localhost:5000/api/hello')
      .then(res => res.json())
      .then(data => setMsg(data.message));
  }, []);

  return <h1>{msg}</h1>;
}
```

## Output
1. Terminal showing MongoDB connected and Server running on port 5000
<img width="412" height="327" alt="Screenshot 2026-12-19 194527" src="https://github.com/user-attachments/assets/daf6bb5f-1adb-44c6-97ae-cda7f6fa6c9c" />
2. Browser at http://localhost:5000/api/health showing JSON
<img width="960" height="958" alt="Screenshot 2026-12-19 194628" src="https://github.com/user-attachments/assets/43d62631-c582-42ef-a22b-06257108a093" />
3. React page at http://localhost:5173
<img width="721" height="980" alt="Screenshot 2026-12-19 194733" src="https://github.com/user-attachments/assets/0bf427eb-ce8e-459a-a479-7505087e7fd9" />



## Result
The MERN stack was set up successfully. The Express API connected to MongoDB, and the React frontend fetched and displayed its response.

## Date of Submission
19/12/2026
