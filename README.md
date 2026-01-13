# GigFlow – Freelance Marketplace (Full-Stack Assignment)

GigFlow is a full-stack freelance marketplace where **clients post gigs**, **freelancers place bids**, and **clients hire exactly one freelancer per gig**.  
The system uses **MongoDB transactions** to ensure **atomic and consistent updates** during the hiring process.

---

## 🚀 Tech Stack

### Backend
- Node.js
- Express.js
- MongoDB (Replica Set)
- Mongoose
- JWT Authentication (HttpOnly Cookies)
- Socket.IO

### Frontend
- React (Vite)
- TypeScript
- Tailwind CSS
- Axios
- React Router
- Context API

---

## ✨ Features

### Authentication
- User registration and login
- JWT stored in **HttpOnly cookies**
- Persistent login using `/api/auth/me`
- Secure logout

### Gigs
- Clients can create gigs
- Public browsing of open gigs
- Search gigs by title
- View detailed gig page

### Bidding
- Freelancers can submit bids
- Clients can view bids on their gigs
- Exactly **one freelancer can be hired per gig**
- Bid status lifecycle:
  - `pending`
  - `hired`
  - `rejected`

### Transactions (Critical Feature)
- MongoDB **transactions are used during the hire operation**
- Guarantees:
  - Only one bid can be hired
  - Gig and bid updates occur atomically
  - No partial updates on failure
  - Race conditions are prevented

### Real-Time Notifications
- Socket.IO notifies freelancer when hired
- User-based socket rooms

---

## 🧠 MongoDB Transaction Design

### Why Transactions Are Used
Hiring a freelancer requires multiple dependent updates:
1. Mark the selected bid as `hired`
2. Reject all other bids
3. Update gig status to `assigned`

All steps must succeed or fail together.

### Transaction Flow
```
Start Transaction
├─ Update selected bid → hired
├─ Update remaining bids → rejected
├─ Update gig → assigned
Commit Transaction
Emit socket event (hired)
```

If any step fails, the transaction is aborted.

### Requirement
MongoDB **must run as a Replica Set**  
(Transactions are not supported on standalone MongoDB)

---

## 📁 Project Structure

```
backend/
├── controllers/
├── routes/
├── models/
├── middleware/
├── server.js
└── app.js

frontend/
├── src/
│ ├── pages/
│ ├── services/
│ ├── context/
│ ├── types/
│ └── components/
└── vite.config.ts
```

---

## 🔗 API Routes

### Authentication Routes

| Method | Endpoint | Description |
|------|---------|------------|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Login user |
| GET | `/api/auth/me` | Get logged-in user |
| POST | `/api/auth/logout` | Logout user |

---

### Gig Routes

| Method | Endpoint | Auth | Description |
|------|---------|------|------------|
| GET | `/api/gigs` | ❌ | Get all open gigs |
| GET | `/api/gigs/:id` | ❌ | Get gig by ID |
| POST | `/api/gigs` | ✅ | Create a new gig |

#### Gig Response Format
```json
{
  "id": "string",
  "title": "string",
  "description": "string",
  "budget": 500,
  "status": "open",
  "ownerId": "string",
  "createdAt": "string"
}
```

---

### Bid Routes

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/api/bids` | ✅ | Create a bid |
| GET | `/api/bids/:gigId` | ✅ | Get bids for a gig |
| PATCH | `/api/bids/:bidId/hire` | ✅ | Hire freelancer (transactional) |

#### Create Bid Payload
```json
{
  "gigId": "string",
  "message": "string",
  "price": 1000
}
```

#### Bid Response Format
```json
{
  "id": "string",
  "gigId": "string",
  "freelancerId": "string",
  "message": "string",
  "price": 1000,
  "status": "pending",
  "createdAt": "string"
}
```

---

## 🔔 Socket.IO Events

### Client → Server

| Event | Payload |
|-------|---------|
| join | userId |

### Server → Client

| Event | Payload |
|-------|---------|
| hired | { gigId, message } |

---

## 🧩 Frontend Type Definitions

```ts
export interface User {
  id: string;
  name: string;
  email: string;
}

export interface Gig {
  id: string;
  title: string;
  description: string;
  budget: number;
  ownerId: string;
  status: 'open' | 'assigned' | 'completed';
  createdAt: string;
}

export interface Bid {
  id: string;
  gigId: string;
  freelancerId: string;
  message: string;
  price: number;
  status: 'pending' | 'hired' | 'rejected';
  createdAt: string;
}
```

---

## ⚙️ Environment Variables

### Backend (.env)
```env
PORT=<PORT> I used 5000
MONGO_URI=<MongoDB_URI> I used MongoDB Atlas
JWT_SECRET=<JWT_SECRET>
NODE_ENV = development or production
```

---

##  Running the Project

### Backend
```bash
npm install
npm run dev
```

### Frontend
```bash
npm install
npm run dev
```

---

## Spec Compliance Checklist

- ✔ MongoDB transactions implemented
- ✔ Atomic hire operation
- ✔ Secure JWT authentication
- ✔ RESTful API design
- ✔ Real-time Socket.IO notifications
- ✔ Clean frontend–backend contract
- ✔ No unnecessary features

---

## 🏁 Conclusion

GigFlow demonstrates:

- Correct use of MongoDB transactions
- Clean and secure API design
- Proper handling of race conditions
- Real-time communication
- Full-stack integration following best practices