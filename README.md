# ♻️ ReCircle: E-Waste Management & Reward Platform

> Sell, buy, donate or responsibly recycle your electronics, and earn **EcoPoints** that you can redeem for college events, workshops, certificates and more.

![Stack](https://img.shields.io/badge/stack-MERN-green) ![Status](https://img.shields.io/badge/status-in%20development-orange) ![License](https://img.shields.io/badge/license-MIT-blue)

---

## 📌 Table of Contents
1. [Problem Statement](#-problem-statement)
2. [Solution](#-solution)
3. [Key Features](#-key-features)
4. [User Roles](#-user-roles)
5. [How It Works (User Flow)](#-how-it-works-user-flow)
6. [EcoPoints System](#-ecopoints-system)
7. [System Architecture](#-system-architecture)
8. [Database Design](#-database-design)
9. [API Design](#-api-design)
10. [Data Analytics Module](#-data-analytics-module)
11. [Tech Stack](#-tech-stack)
12. [Folder Structure](#-folder-structure)
13. [Security & Anti-Fraud](#-security--anti-fraud)
14. [Roadmap](#-roadmap)
15. [Setup & Installation](#-setup--installation)
16. [Future Ideas](#-future-ideas)
17. [Contributing](#-contributing)

---

## 🌍 Problem Statement

- India generates millions of tonnes of e-waste every year, and most of it is handled by the **unorganized sector**, which is unsafe and polluting.
- People keep old or broken phones, chargers, laptops and batteries at home because they don't know **where to give them** or **what they are worth**.
- Working old devices are thrown away when someone else could use them.
- There is **no incentive** for individuals (especially students) to recycle responsibly.

## 💡 Solution

ReCircle is a platform that connects **users ↔ buyers ↔ certified recyclers ↔ colleges** in one ecosystem:

- **Sell / Buy** working second-hand electronics (extends device life).
- **Submit scrap / broken devices** for doorstep pickup or drop-off.
- **Earn EcoPoints** for every responsible action.
- **Redeem points** for college events, workshops, merchandise, vouchers and certificates.
- **Track your impact**: CO₂ saved, kg of e-waste recycled, devices reused.

---

## ✨ Key Features

### 🛒 1. Marketplace (Buy / Sell)
- List a working device with photos, specs, condition grade (A/B/C) and price.
- Search and filter by category, price, condition and location.
- In-app chat between buyer and seller.
- Wishlist, ratings and reviews.
- Optional **"Donate for free"** mode, which gives extra points.

### 🔧 2. Scrap / Damaged Device Submission
- Upload a device that is dead, broken or unusable.
- Choose **Pickup** (doorstep) or **Drop-off** (nearest collection point).
- Recycler or collector accepts the request.
- Status tracking: `Requested → Accepted → Picked Up → Verified → Points Credited`.

### 🔁 3. Lost & Found / Return Flow (your idea)
- A person who **finds someone's lost device** (phone, earphones, pendrive and so on) can post it on the platform.
- The owner claims it by proving ownership (IMEI, photo, description match).
- The finder gets **bonus EcoPoints** once the owner confirms the return.
- Prevents misuse through verification and an admin review for high-value items.

### 🏆 4. EcoPoints & Rewards
- Points for selling, donating, recycling, returning lost items, referrals and attending recycling drives.
- Redeem for:
  - 🎟️ College event registration (hackathons, fests, workshops)
  - 🎓 Certificates and "Green Warrior" badges
  - 🎁 Merchandise and coupons
  - 📚 Free course or workshop access
- Leaderboard (per college and overall).

### 🏫 5. College Integration
- College admin portal to **create events** and set the points required.
- Inter-college e-waste collection competitions.
- Campus ambassador program.

### 📊 6. Impact Dashboard & Analytics
- Personal dashboard: points, CO₂ saved, devices recycled, badges.
- Admin dashboard: e-waste by category, city and college; trends; fraud flags.

### 🔔 7. Other Features
- Email/SMS/push notifications.
- Device "passport" with a QR code (history of owners, repairs, recycling).
- Certified data-wipe confirmation for phones and laptops.
- Map of nearby collection centers.

---

## 👥 User Roles

| Role | What they can do |
|------|------------------|
| **User** (Student / Citizen) | Sell, buy, donate, submit scrap, earn and redeem points |
| **Collector / Recycler** | Accept pickups, verify devices, update status, issue recycling certificates |
| **College Admin** | Create events, set point cost, view participants, run campus drives |
| **Super Admin** | Manage users, categories, point rules, fraud review, analytics |

---

## 🔄 How It Works (User Flow)

```
Register/Login → Choose Action
   │
   ├── SELL / DONATE a working device
   │       → Create listing → Buyer purchases → Seller confirms handover → Points credited
   │
   ├── RECYCLE a broken device
   │       → Submit request → Pickup/Drop-off → Recycler verifies weight & type → Points credited
   │
   ├── FOUND a lost device
   │       → Post found item → Owner claims + verification → Return confirmed → Bonus points
   │
   └── REDEEM points
           → Browse college events & rewards → Spend points → Get ticket/QR
```

---

## 🪙 EcoPoints System

| Action | Points (example) |
|--------|------------------|
| Successfully sell a device | +20 |
| Donate a working device | +50 |
| Recycle broken device (per kg, by category) | +10 to +40 / kg |
| Return a found device to its owner | +100 |
| Refer a friend (after their first action) | +25 |
| Attend a collection drive | +30 |
| Monthly streak bonus | +15 |

**Rules (to avoid abuse)**
- Points are credited **only after verification** (recycler or owner confirmation).
- Daily and monthly point caps per user.
- Points have an expiry (for example 12 months) to keep the system sustainable.
- All point changes are stored in an **immutable ledger** (`PointTransaction`), never just a number on the user.

---

## 🏗️ System Architecture

```mermaid
flowchart LR
    A[React Frontend] -->|REST / WebSocket| B[Node + Express API]
    B --> C[(MongoDB)]
    B --> D[Redis Cache / Queue]
    B --> E[Cloudinary - Images]
    B --> F[Email/SMS Service]
    B --> G[Payment Gateway - Razorpay]
    B --> H[Analytics Service - Python/FastAPI]
    H --> C
    H --> I[ML Models: price estimator, forecasting]
    J[Admin / College Dashboard] --> B
```

**Layers**
- **Client:** React (Vite) + Tailwind, React Query, Redux Toolkit or Zustand.
- **API:** Express with a modular structure (routes → controllers → services → models).
- **Database:** MongoDB (Mongoose) with indexes on location (2dsphere), status and category.
- **Realtime:** Socket.io for chat and live status updates.
- **Jobs:** BullMQ + Redis for notifications, point expiry and report generation.
- **Analytics:** a small Python service (pandas, scikit-learn) or MongoDB aggregation pipelines.

---

## 🗄️ Database Design

### Collections

**User**
```js
{ name, email, phone, passwordHash, role, college, city,
  location: { type: "Point", coordinates: [lng, lat] },
  ecoPointsBalance, badges: [], isVerified, createdAt }
```

**Device / Listing**
```js
{ owner, title, category, brand, model, description, images: [],
  condition: "A|B|C|Scrap", price, type: "SELL|DONATE|SCRAP",
  status: "ACTIVE|RESERVED|SOLD|COLLECTED|CLOSED",
  location, qrCode, createdAt }
```

**Order** (marketplace transaction)
```js
{ listing, buyer, seller, amount, paymentStatus, handoverStatus, createdAt }
```

**RecycleRequest**
```js
{ user, device(s), mode: "PICKUP|DROPOFF", address, collector,
  status: "REQUESTED|ACCEPTED|PICKED|VERIFIED|REJECTED",
  verifiedWeightKg, verifiedCategory, certificateUrl, createdAt }
```

**FoundItem / ClaimRequest**
```js
{ finder, itemDescription, images, foundLocation, status: "OPEN|CLAIMED|RETURNED",
  claims: [{ claimant, proof, status }], createdAt }
```

**PointTransaction** (ledger)
```js
{ user, type: "EARN|REDEEM|EXPIRE|ADJUST", points, reason, refModel, refId, createdAt }
```

**Event / Reward**
```js
{ college, title, description, pointsRequired, seats, date,
  registrations: [{ user, qrTicket, checkedIn }] }
```

**CollectionCenter**
```js
{ name, address, location, acceptedCategories, timings, contact }
```

**Review, Notification, ChatMessage, AuditLog**: standard supporting collections.

### Relationship overview
```mermaid
erDiagram
    USER ||--o{ LISTING : creates
    USER ||--o{ RECYCLE_REQUEST : submits
    USER ||--o{ POINT_TRANSACTION : has
    USER ||--o{ EVENT_REGISTRATION : joins
    LISTING ||--o| ORDER : becomes
    COLLEGE ||--o{ EVENT : hosts
    COLLECTOR ||--o{ RECYCLE_REQUEST : handles
```

---

## 🔌 API Design

Base URL: `/api/v1`

| Module | Endpoint | Method | Description |
|--------|----------|--------|-------------|
| Auth | `/auth/register` | POST | Register |
| Auth | `/auth/login` | POST | Login (JWT + refresh token) |
| Listings | `/listings` | GET / POST | Browse / create listing |
| Listings | `/listings/:id` | GET / PUT / DELETE | Manage listing |
| Orders | `/orders` | POST | Buy a device |
| Recycle | `/recycle` | POST | Create recycle request |
| Recycle | `/recycle/:id/status` | PATCH | Collector updates status |
| Found | `/found` | POST | Post a found item |
| Found | `/found/:id/claim` | POST | Claim a found item |
| Found | `/found/:id/confirm` | PATCH | Owner confirms return |
| Points | `/points/me` | GET | Balance and history |
| Events | `/events` | GET / POST | List / create events |
| Events | `/events/:id/register` | POST | Register using points |
| Centers | `/centers/nearby?lat=&lng=` | GET | Nearby collection centers |
| Analytics | `/analytics/overview` | GET | Admin dashboard data |

---

## 📈 Data Analytics Module

This part makes the project stand out. Ideas:

1. **Impact metrics**
   - Total e-waste recycled (kg) by category, city and college
   - CO₂ emissions avoided (using emission factors per device type)
   - Devices reused vs recycled
2. **Trend analysis**
   - Monthly submissions, active users, retention cohorts
   - Peak seasons (for example after festivals or exams)
3. **Smart price estimator (ML)**
   - Predict a fair resale price from brand, model, age, condition and demand
   - Start with Linear / Random Forest regression using scraped or sample data
4. **Demand forecasting**
   - Predict which categories will be most submitted next month, to help recyclers plan pickups
5. **Hotspot map**
   - Heatmap of areas with the highest e-waste, to place new collection centers
6. **Fraud detection**
   - Flag unusual patterns such as many submissions from one user in a day, repeated devices and fake claims
7. **Recommendation**
   - Recommend events or rewards based on a user's points and interests

**Tools:** MongoDB aggregation, Python (pandas, scikit-learn), Recharts / Chart.js on the frontend, optional Power BI or Metabase.

---

## 🧰 Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React, Vite, Tailwind CSS, React Router, React Query |
| Backend | Node.js, Express.js |
| Database | MongoDB Atlas, Mongoose |
| Cache / Jobs | Redis, BullMQ |
| Auth | JWT, bcrypt, refresh tokens, Google OAuth (optional) |
| Realtime | Socket.io |
| Storage | Cloudinary / AWS S3 |
| Maps | Leaflet + OpenStreetMap (free) or Google Maps |
| Payments | Razorpay (test mode) |
| Analytics | Python, FastAPI, pandas, scikit-learn |
| DevOps | Docker, GitHub Actions, Vercel (frontend), Render / Railway (backend) |
| Testing | Jest, Supertest, React Testing Library |

---

## 📁 Folder Structure

```
recircle/
├── client/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── features/        # listings, recycle, points, events, found
│   │   ├── hooks/
│   │   ├── services/        # API calls
│   │   └── utils/
│   └── package.json
├── server/
│   ├── src/
│   │   ├── config/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── controllers/
│   │   ├── services/        # business logic (points, matching, etc.)
│   │   ├── middlewares/     # auth, validation, error handler, rate limit
│   │   ├── jobs/            # cron + queue workers
│   │   └── utils/
│   └── package.json
├── analytics-service/       # Python (optional)
├── docs/                    # diagrams, API docs (Swagger)
├── docker-compose.yml
└── README.md
```

---

## 🔐 Security & Anti-Fraud

- Password hashing (bcrypt), JWT with short expiry + refresh tokens.
- Input validation (Zod / Joi), sanitization, helmet, CORS and rate limiting.
- **OTP / email verification** for sign-up and for handover confirmation.
- Points only after **verification by a third party** (recycler or owner).
- Proof for found items (IMEI, bill, photo) and an admin review for high-value items.
- Image moderation and a report/flag button on listings.
- Audit logs for every point change and admin action.
- Role-based access control (RBAC) on every route.

---

## 🗺️ Roadmap

### Phase 1: MVP (Weeks 1 to 4)
- [ ] Project setup, auth (JWT), user roles
- [ ] Create listing (sell / donate / scrap) with image upload
- [ ] Browse and search listings
- [ ] Recycle request with status flow
- [ ] Basic EcoPoints ledger (earn only)
- [ ] Simple user dashboard

### Phase 2: Core Features (Weeks 5 to 8)
- [ ] Order flow and Razorpay test payments
- [ ] Collector panel (accept, verify, update status)
- [ ] Found and return flow with claim verification
- [ ] Redeem points for college events
- [ ] College admin portal
- [ ] Notifications (email and in-app)
- [ ] Map of collection centers

### Phase 3: Analytics & Intelligence (Weeks 9 to 11)
- [ ] Admin analytics dashboard (charts)
- [ ] CO₂ saved and impact calculator
- [ ] Price estimator ML model
- [ ] Leaderboards and badges
- [ ] Fraud flags

### Phase 4: Polish & Launch (Weeks 12 to 14)
- [ ] Real-time chat (Socket.io)
- [ ] QR-based device passport and event tickets
- [ ] PWA / mobile-responsive improvements
- [ ] Testing, CI/CD, Docker
- [ ] Deployment and demo video
- [ ] Pilot with one college

---

## ⚙️ Setup & Installation

```bash
# 1. Clone
git clone https://github.com/<your-username>/recircle.git
cd recircle

# 2. Backend
cd server
npm install
cp .env.example .env     # fill in values
npm run dev

# 3. Frontend
cd ../client
npm install
npm run dev
```

**.env.example (server)**
```
PORT=5000
MONGO_URI=mongodb+srv://...
JWT_SECRET=your_secret
JWT_REFRESH_SECRET=your_refresh_secret
CLOUDINARY_URL=cloudinary://...
RAZORPAY_KEY_ID=...
RAZORPAY_KEY_SECRET=...
REDIS_URL=redis://localhost:6379
CLIENT_URL=http://localhost:5173
```

---

## 🚀 Future Ideas

- 📱 React Native mobile app with barcode / IMEI scanner
- 🤖 AI image recognition to auto-detect device type and condition from a photo
- 🔗 Blockchain or tamper-proof ledger for recycling certificates
- 🏢 B2B module: companies and offices can bulk-schedule e-waste pickup
- 🛠️ Repair marketplace: local technicians can repair devices instead of recycling them
- 🌱 Partnership with NGOs, government e-waste drives and authorized recyclers
- 🎮 Gamification: weekly challenges, streaks and team (hostel / department) competitions
- 🧾 Auto-generated CSR / sustainability reports for colleges
- 🌐 Multi-language support (Hindi, Punjabi, English)

---

## 🤝 Contributing

1. Fork the repo
2. Create a branch: `git checkout -b feature/your-feature`
3. Commit: `git commit -m "feat: add your feature"`
4. Push and open a Pull Request

## 📄 License

MIT License. Free to use, modify and distribute.

---

*Built with 💚 to make e-waste a resource, not a problem.*
