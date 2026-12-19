# EXPERIMENT 04

## Title
User Authentication with JWT

## Aim
To implement user authentication using JSON Web Tokens (JWT) so that only logged-in users can access protected API routes.

## Algorithm
1. Create a User model with username and bcrypt-hashed password.
2. Create the admin user on server startup if it does not exist.
3. Create a POST /api/auth/login route that verifies credentials and returns a JWT.
4. Create an authMiddleware that reads the Bearer token and verifies it.
5. Apply authMiddleware to protected routes (vehicles, customers, jobs).
6. Test: wrong password returns 401, correct login returns a token, and protected route without token returns 401.

## Software Required
Node.js / Express.js / MongoDB / jsonwebtoken / bcryptjs

## Program

Commands:
```
npm install jsonwebtoken bcryptjs
```

**server/models/User.js**
```javascript
const mongoose = require('mongoose');

const userSchema = new mongoose.Schema({
  username: { type: String, required: true, unique: true },
  passwordHash: { type: String, required: true },
  name: String,
  role: { type: String, default: 'admin' }
});

module.exports = mongoose.model('User', userSchema);
```

**server/index.js (login route)**
```javascript
const jwt = require('jsonwebtoken');
const bcrypt = require('bcryptjs');

app.post('/api/auth/login', async (req, res) => {
  const { username, password } = req.body;
  const user = await User.findOne({ username });
  if (!user || !(await bcrypt.compare(password, user.passwordHash))) {
    return res.status(401).json({ message: 'Invalid username or password' });
  }
  const token = jwt.sign({ id: user._id, username }, process.env.JWT_SECRET, { expiresIn: '8h' });
  res.json({ token, user: { username, name: user.name, role: user.role } });
});
```

**server/middleware/auth.js**
```javascript
const jwt = require('jsonwebtoken');

module.exports = (req, res, next) => {
  const header = req.headers.authorization || '';
  const token = header.startsWith('Bearer ') ? header.slice(7) : null;
  if (!token) return res.status(401).json({ message: 'Not authenticated' });
  try {
    req.user = jwt.verify(token, process.env.JWT_SECRET);
    next();
  } catch {
    res.status(401).json({ message: 'Not authenticated' });
  }
};
```

**Protecting a route**
```javascript
app.use('/api/vehicles', authMiddleware, vehicleRoutes);
```

## Output
1. PowerShell: wrong password → 401 `Invalid username or password`
<img width="956" height="967" alt="image" src="https://github.com/user-attachments/assets/16461e71-a2c3-4cf1-bfea-802a7040e667" />

2. PowerShell: correct login → token returned
<img width="940" height="938" alt="image" src="https://github.com/user-attachments/assets/38cc079d-f7c4-45ec-a5e7-d2e413d1b0be" />

3. Browser: `/api/vehicles` without token → `Not authenticated`
<img width="950" height="971" alt="image" src="https://github.com/user-attachments/assets/3adc4e24-76c0-4e01-b3bc-e84916f32c40" />


## Result
JWT authentication was implemented. Login returns a token, and protected routes reject requests without a valid token.

## Date of Submission
19/12/2026
