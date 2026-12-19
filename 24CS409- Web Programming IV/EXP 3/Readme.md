# EXPERIMENT 03

## Title
Building the Frontend with React

## Aim
To build a frontend user interface using React (Vite) that displays and manages vehicle data.

## Algorithm
1. Create a React app using Vite.
2. Create a login component and a vehicles list component.
3. Use useState to store data and useEffect to fetch it.
4. Display the data in a table.
5. Run the React app and check the output in the browser.

## Software Required
Node.js / React / Vite

## Program

Commands:
```
npm create vite@latest client -- --template react
cd client
npm install
npm run dev
```

**client/src/main.jsx**
```javascript
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App.jsx';

ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

**client/src/App.jsx (vehicles list, simplified)**
```javascript
import { useEffect, useState } from 'react';

export default function App() {
  const [vehicles, setVehicles] = useState([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    fetch('/api/vehicles')
      .then(res => res.json())
      .then(data => setVehicles(data))
      .finally(() => setLoading(false));
  }, []);

  if (loading) return <p>Loading...</p>;

  return (
    <table>
      <thead>
        <tr><th>Reg No</th><th>Make</th><th>Model</th><th>Year</th></tr>
      </thead>
      <tbody>
        {vehicles.map(v => (
          <tr key={v.id}>
            <td>{v.regNo}</td><td>{v.make}</td><td>{v.model}</td><td>{v.year}</td>
          </tr>
        ))}
      </tbody>
    </table>
  );
}
```

**client/vite.config.js (API proxy)**
```javascript
export default defineConfig({
  plugins: [react()],
  server: {
    proxy: { '/api': 'http://localhost:5000' }
  }
});
```

## Output
1. Login page at http://localhost:5173
<img width="721" height="980" alt="Screenshot 2026-12-19 194733" src="https://github.com/user-attachments/assets/a4e3b5d3-dba6-434b-8100-b5d983b422db" />

2. Vehicles table at http://localhost:5173 after login
<img width="1892" height="907" alt="Screenshot 2026-12-19 200143" src="https://github.com/user-attachments/assets/b59e2fc3-77f4-44ed-8ae2-e4ff67422c7c" />


## Result
A React frontend was built with Vite. It fetches data from the Express API through a proxy and displays the vehicles in a table.

## Date of Submission
19/12/2026
