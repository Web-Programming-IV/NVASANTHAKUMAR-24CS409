# EXPERIMENT 02

## Title
Building REST APIs with Express.js and MongoDB

## Aim
To build REST APIs using Express.js and MongoDB that support Create, Read, Update and Delete (CRUD) operations on vehicle records.

## Algorithm
1. Create the Express server and load environment variables.
2. Connect the server to MongoDB using Mongoose.
3. Define a Vehicle schema and model.
4. Create routes: GET, POST, PUT and DELETE for /api/vehicles.
5. Return JSON responses and proper status codes (200, 400, 404).
6. Test each route using the browser and PowerShell.

## Software Required
MongoDB / Node.js / Express.js / Mongoose

## Program

Commands:
```
npm init -y
npm install express mongoose cors dotenv
```

**server/models/Vehicle.js**
```javascript
const mongoose = require('mongoose');

const vehicleSchema = new mongoose.Schema({
  regNo: { type: String, required: true, unique: true },
  type: { type: String, default: 'Truck' },
  make: { type: String, required: true },
  model: String,
  year: Number,
  odometer: { type: Number, default: 0 },
  status: { type: String, default: 'Active' }
}, { timestamps: true });

module.exports = mongoose.model('Vehicle', vehicleSchema);
```

**server/index.js (routes)**
```javascript
app.get('/api/vehicles', async (req, res) => {
  const vehicles = await Vehicle.find();
  res.json(vehicles);
});

app.post('/api/vehicles', async (req, res) => {
  const vehicle = await Vehicle.create(req.body);
  res.status(201).json(vehicle);
});

app.put('/api/vehicles/:id', async (req, res) => {
  const vehicle = await Vehicle.findByIdAndUpdate(req.params.id, req.body, { new: true });
  if (!vehicle) return res.status(404).json({ message: 'Vehicle not found' });
  res.json(vehicle);
});

app.delete('/api/vehicles/:id', async (req, res) => {
  const vehicle = await Vehicle.findByIdAndDelete(req.params.id);
  if (!vehicle) return res.status(404).json({ message: 'Vehicle not found' });
  res.json({ message: 'Deleted' });
});
```

## Output
1. Browser at http://localhost:5000/api/vehicles showing the JSON list
<img width="1892" height="907" alt="Screenshot 2026-12-19 200143" src="https://github.com/user-attachments/assets/65132ab3-74a8-40ea-b912-6e801b5152b1" />

2. PowerShell output of POST /api/vehicles creating a vehicle
<img width="961" height="1015" alt="Screenshot 2026-12-19 200440" src="https://github.com/user-attachments/assets/7bb04435-bb67-4ec8-893d-9c8c4bd43549" />

3. Atlas `vehicles` collection showing the record
<img width="1917" height="962" alt="Screenshot 2026-12-19 200924" src="https://github.com/user-attachments/assets/1c1e5bb3-1d81-4fe2-ae37-1f61b99b17b6" />


## Result
REST APIs were built with Express.js and MongoDB. CRUD operations work, and the data is stored in MongoDB.

## Date of Submission
19/12/2026
