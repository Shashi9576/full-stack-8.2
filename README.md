JWT Authentication (Node + Express, no database)

Routes:
- POST /login         -> accepts { username, password } and returns { token }
- GET  /protected     -> requires Authorization: Bearer <token>

How to run:
1. cd backend
2. npm install
3. node server.js
4. Use the /login endpoint to get a token (valid for 1 hour by default).
5. Call /protected with header Authorization: Bearer <token>

Hardcoded user in this demo:
  username: testuser
  password: password123
