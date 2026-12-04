# 🏙️ NagarSeva — Crowdsourced Civic Issue Reporting & Resolution System

NagarSeva connects citizens with their municipal authorities. Citizens report local problems (potholes, broken streetlights, garbage, water leaks) with a photo and location. Government officers route each issue to a field worker, and the field worker uploads proof once it's fixed.

Built with the **MERN stack**.

---

## ✨ Features

### 👤 Citizens
- Register and log in (JWT stored in an httpOnly cookie)
- Report issues with title, description, category, photo and GPS location
- Browse all issues with search, category/status filters and sorting
- View issues on a live map (Leaflet + OpenStreetMap)
- Upvote issues (toggle on/off) and comment on them
- Personal dashboard with stats and status progress for each reported issue

### 🏛️ Government Officers (`gov`)
- See and manage only issues in their own **department + city**
- Update issue status (Submitted → Acknowledged → Assigned → In Progress → Resolved → Closed)
- Assign an issue to a field worker from the issue detail page
- Once assigned, the issue shows the field worker's name and cannot be reassigned

### 🧰 Field Workers (`fieldworker`)
- Personal dashboard listing assigned tasks
- Upload a **resolution photo** to mark an issue as Resolved

### 🛡️ Admin (`admin`)
- View and manage issues across all departments and cities
- Register new government employees and field workers

---

## 🔄 Issue Workflow

```
Citizen reports issue
        ↓
Officer / Admin reviews and updates status
        ↓
Officer assigns the issue to a Field Worker
        ↓
Field Worker fixes it and uploads a resolution photo
        ↓
Issue marked Resolved (proof visible on the detail page)
```

---

## 🧱 Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React (Vite), React Router, Tailwind CSS, Axios |
| Backend | Node.js, Express |
| Database | MongoDB with Mongoose |
| File Storage | MongoDB GridFS (via Multer) |
| Auth | JWT in httpOnly cookies, bcryptjs |
| Maps | Leaflet + OpenStreetMap |

---

## 📁 Project Structure

```
NagrikSetu/
├── backend/
│   ├── config/            # GridFS setup
│   ├── controller/        # authController, issueController, fileController
│   ├── middleware/        # authmiddleware (isLogedIn, restrictTo), file upload
│   ├── models/            # User.js, Issue.js
│   ├── routes/            # authRoutes, issueRoutes, fileRoutes
│   ├── seed/              # seedIssues.js + sample-images/
│   ├── .env
│   └── index.js
│
└── Frontend/
    └── src/
        ├── api/           # backendApi.js (axios instance)
        ├── context/       # AuthContext.jsx
        ├── components/    # layout, home, auth
        └── pages/         # HomePage, Login, Register, ReportIssuePage,
                           # BrowseIssuesPage, IssueDetailPage, LiveMapPage,
                           # UserDashboardPage, GovDashboardPage, GovIssuesPage,
                           # EmployeeRegisterPage, FieldWorkerDashboardPage, AboutPage
```

---

## 🚀 Getting Started

### Prerequisites
- Node.js 18+
- MongoDB (local install or MongoDB Atlas)

### 1. Clone the repository

```bash
git clone https://github.com/aadarshshrivastava66/NagarSeva.git
cd NagarSeva
```

### 2. Backend setup

```bash
cd backend
npm install
```

Start the server:

```bash
npm run dev
```

### 3. Frontend setup

```bash
cd Frontend
npm install
npm run dev
```

The app runs at `http://localhost:3000` and the API at `http://localhost:5000`.

## 🔑 Creating Privileged Users

New sign-ups are citizens by default. To create the first **admin**, update a user directly in MongoDB:

```js
db.users.updateOne(
  { email: "admin@example.com" },
  { $set: { role: "admin" } }
)
```

After that, the admin can register officers and field workers from `/employeeRegister`. Both need a `department` and `city`:

| Role | Required fields |
|---|---|
| `gov` | `department`, `city` |
| `fieldworker` | `department`, `city` |

Available departments: `Roads`, `Water`, `Electricity`, `Sanitation`, `Parks`, `Safety`, `Infrastructure`.

---

## 🔌 API Overview

### Auth — `/api/auth`
| Method | Endpoint | Description |
|---|---|---|
| POST | `/register` | Create an account |
| POST | `/login` | Log in (sets cookie) |
| POST | `/logout` | Clear cookie |
| GET | `/me` | Get the current user |

### Issues — `/api/issues`
| Method | Endpoint | Access | Description |
|---|---|---|---|
| POST | `/` | Logged in | Report an issue |
| GET | `/` | Public | List issues (filterable) |
| GET | `/:id` | Public | Issue details |
| GET | `/user/my-issues` | Logged in | My reported issues |
| POST | `/:id/upvote` | Logged in | Toggle upvote |
| POST | `/:id/comment` | Logged in | Add a comment |
| GET | `/gov/all` | Gov, Admin | Issues scoped to department + city |
| GET | `/gov/stats` | Gov, Admin | Dashboard stats |
| GET | `/gov/fieldworkers` | Gov, Admin | Field workers for assignment |
| PATCH | `/:id/status` | Gov, Admin | Update status |
| PATCH | `/:id/assign` | Gov, Admin | Assign to a field worker |
| GET | `/fieldworker/my-tasks` | Field worker | Assigned tasks |
| PATCH | `/:id/resolve` | Field worker | Upload resolution photo |

### Files — `/api/files`
| Method | Endpoint | Description |
|---|---|---|
| POST | `/upload` | Upload an image to GridFS |
| GET | `/:fileId` | Stream an image |
| DELETE | `/:fileId` | Delete an image |

---

## 🗺️ Roadmap

- [ ] Notifications when an issue's status changes
- [ ] Leaderboard and civic points
- [ ] Duplicate issue detection for nearby reports
- [ ] SLA deadlines and escalation per category
- [ ] Deployment (Render / Vercel / MongoDB Atlas)

---

## 🤝 Contributing

1. Fork the repo
2. Create a branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push and open a Pull Request

---
Built with ❤️ to make cities more accountable.

youtube Video Link : https://www.youtube.com/watch?v=2F0aKGpfBvM
