# Movie Ticket Booking Backend

Backend starter for a React/Vite movie ticket booking project using Node.js, Express, and MongoDB.

## 1. Requirements
- Node.js and npm installed
- A MongoDB Atlas cluster (or local MongoDB)
- VS Code or another editor

## 2. Configure MongoDB
1. Open the `.env` file.
2. Replace the example `MONGO_URI` with your MongoDB connection string.
3. Replace `YOUR_USERNAME`, `YOUR_PASSWORD`, and `YOUR_CLUSTER` as appropriate.
4. If your password contains special characters, URL-encode them in the connection string.
5. In MongoDB Atlas, create a database user and allow your development IP address in Network Access.

Do not share your `.env` file or commit it to GitHub.

## 3. Install and run
Open a terminal in this folder and run:

```bash
npm install
npm run dev
```

The API starts at `http://localhost:5000` after MongoDB connects. Open that URL in a browser to check the server health message.

## 4. API endpoints
- `GET /` - server health check
- `POST /api/bookings` - create a booking
- `GET /api/bookings` - list all bookings (development/admin use)
- `GET /api/bookings/email/:email` - list bookings for an email address
- `DELETE /api/bookings/:id` - cancel/delete a booking by MongoDB ID

### Example POST body
```json
{
  "movieId": "M101",
  "movieTitle": "Avengers",
  "poster": "",
  "showDate": "2026-12-01",
  "showTime": "06:30 PM",
  "seats": ["A1", "A2"],
  "customer": {
    "name": "Student",
    "email": "student@example.com"
  },
  "total": 500,
  "paymentMethod": "UPI"
}
```

New bookings are created with `paymentStatus: "Pending"`. This project does not process real payments. Integrate a payment gateway and verify its server-side payment confirmation before marking a booking as paid.

## 5. Connect the React frontend
Install Axios in your frontend folder:

```bash
npm install axios
```

Create `src/api.js`:

```js
import axios from 'axios';

const API = axios.create({
  baseURL: 'http://localhost:5000/api'
});

export default API;
```

Use `API.post('/bookings', bookingData)` to create a booking and `API.get('/bookings/email/' + encodeURIComponent(email))` to retrieve bookings.

If your Vite frontend uses a different port, update `CLIENT_ORIGIN` in `.env` to match it.

## Important limitations
The duplicate-seat check is a simple educational implementation and is not safe against simultaneous booking requests. Production systems should reserve seats atomically (for example, with a unique seat/show key or a transaction). Add authentication and authorization before exposing customer booking data or cancellation endpoints publicly. The cancellation endpoint currently deletes a booking record; a production system should use a controlled cancellation/refund workflow.
