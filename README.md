
<div align="center">

# 🎓 Tuition Media

### Find the right tutor. Find the right student. In one place.

A full-stack tutoring marketplace where teachers advertise what they teach, students post what they need, and both sides connect through applications, reviews, a Q&A board, and shared study resources.

<br/>

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Express](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)

![Status](https://img.shields.io/badge/status-in%20development-yellow?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)
![PRs](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)

[Features](#-features) · [Tech Stack](#-tech-stack) · [Getting Started](#-getting-started) · [API](#-api-reference) · [Database](#-database-design) · [Roadmap](#-roadmap)

</div>

---

## 📖 About the Project

Finding a good tutor usually means asking around, scrolling social media groups, or trusting a stranger with no track record. **Tuition Media** puts the whole process on one platform:

- **Teachers** publish tuition openings, list their subjects, and build a public rating.
- **Students** search for tutors, post what they are looking for, and apply to openings.
- **Everyone** can ask academic questions, answer them, and share study materials.
- **Admins** keep the platform clean through a match-based report and moderation system.

The project was built as a database-focused course project (CSE 216), so a large share of the business logic lives **inside PostgreSQL** itself, in stored procedures, triggers, constraints, and custom types, instead of being scattered across application code.

---

## ✨ Features

### 👩‍🏫 For Teachers
- Create a profile with qualifications, hourly rate, and the subjects you teach
- Publish **tuition openings** (subject, mode, location, expected salary)
- Review applications from students and **accept** the right one
- Build a public rating that updates automatically with every review
- Answer questions on the Q&A board and upload study resources

### 🧑‍🎓 For Students
- **Find a Tutor** with filters for subject, district, gender, and hourly rate range
- Post a **tutor request** describing exactly what you need
- Apply to a teacher's tuition opening
- Leave a rating and review after a match is made
- Ask questions with image attachments, and mark the best answer as accepted
- Download and bookmark study resources

### 🛡️ For Admins
- Dashboard with **matches made**, organized by unique teacher and student, with drill-down into profiles and match details
- **Reports tab** to review complaints raised against a match
- Moderation tools to keep the platform trustworthy

### ⚙️ Platform
| | |
|---|---|
| 🔐 **Authentication** | JWT-based login with bcrypt password hashing and role-based access (student, teacher, admin) |
| 🔔 **Notifications** | Automatic alerts when an application is accepted or rejected, and when your question gets a new answer |
| 📎 **File uploads** | Question images (JPEG, PNG, WEBP up to 5 MB) and resources (PDF, DOC, DOCX, PPT, PPTX up to 20 MB) |
| ⭐ **Auto-ratings** | A database trigger keeps each teacher's average rating and review count up to date |
| 🤝 **Safe matching** | Accepting an application is a single transaction: it locks the row, accepts it, rejects competing applications, and creates the match |

---

## 🧰 Tech Stack

| Layer | Technology | Why it was chosen |
|---|---|---|
| **Frontend** | React, React Router, Axios | Component-based UI with one Axios service per resource |
| **Backend** | Node.js, Express 5 | Lightweight REST API with a clear routes → controllers → models flow |
| **Database** | PostgreSQL via the raw `pg` driver | **No ORM.** Every query is hand-written SQL, so nothing is hidden |
| **Auth** | `jsonwebtoken`, `bcrypt` | Stateless tokens and securely hashed passwords |
| **Uploads** | `multer` | Separate configs for images and documents, with size and type limits |
| **Config** | `dotenv`, `cors` | Environment-based configuration |

---

## 🏗️ Architecture

Every request follows the same path, so bugs are easy to trace.

```mermaid
flowchart LR
    A["⚛️ React UI<br/>pages + components"] --> B["📡 services/<br/>Axios per resource"]
    B -->|"HTTP + JWT"| C["🛣️ Express routes<br/>/api/..."]
    C --> D["🧱 Middleware<br/>auth · role · resolve ID · upload"]
    D --> E["🎮 Controllers<br/>request / response logic"]
    E --> F["📦 Models<br/>raw SQL via pg"]
    F --> G[("🐘 PostgreSQL<br/>tables · triggers · procedures")]
```

**Rule of thumb**

| Layer | Responsibility |
|---|---|
| `routes/` | Decide which URL exists and which middleware guards it |
| `controllers/` | Decide what happens when the URL is hit |
| `models/` | The only files that talk to PostgreSQL |

---

## 📁 Project Structure

```
tuition_media/
├── server/                      # Express REST API
│   └── src/
│       ├── config/              # db.js (pg Pool)
│       ├── routes/              # one file per resource
│       ├── controllers/         # request handling
│       ├── models/              # raw SQL queries
│       ├── middleware/          # auth, role, resolveStudentId, resolveTeacherId, upload
│       ├── validators/          # input validation rules
│       ├── utils/               # helpers
│       ├── uploads/             # questions/ and resources/
│       ├── app.js               # builds the Express app
│       └── server.js            # starts the server
│
├── client/                      # React application
│   └── src/
│       ├── components/          # grouped by domain
│       ├── pages/               # one file per screen
│       ├── routes/              # site map
│       ├── services/            # Axios service per resource
│       ├── context/             # global state (auth, etc.)
│       ├── hooks/
│       └── utils/
│
├── database/
│   ├── schema.sql               # tables, ENUM types, constraints
│   ├── functions.sql            # functions, procedures, triggers
│   ├── seed_subjects.sql        # default subjects
│   ├── seed.sql                 # sample data
│   └── migrations/              # numbered schema changes
│
├── docs/                        # project documentation
├── .gitignore
├── package.json
└── README.md
```

> `app.js` and `server.js` are deliberately separate, so tests can import the app without opening a real port.

---

## 🚀 Getting Started

### Prerequisites

| Tool | Version | Check with |
|---|---|---|
| Node.js | 18 or newer | `node -v` |
| npm | 9 or newer | `npm -v` |
| PostgreSQL | 14 or newer | `psql --version` |
| Git | any recent | `git --version` |

### 1. Clone the repository

```bash
git clone https://github.com/WRIDDHO/tuition_media.git
cd tuition_media
```

### 2. Install dependencies

```bash
# server
cd server
npm install

# client
cd ../client
npm install
```

### 3. Configure environment variables

Create a `.env` file inside `server/`:

```env
# Server
PORT=5000
NODE_ENV=development

# PostgreSQL
DB_HOST=localhost
DB_PORT=5432
DB_NAME=tuition_media
DB_USER=postgres
DB_PASSWORD=your_password_here

# Authentication
JWT_SECRET=replace_with_a_long_random_string
JWT_EXPIRES_IN=7d
```

> ⚠️ Never commit `.env` files. Only commit an `.env.example` with placeholder values.

### 4. Set up the database

```bash
# create the database
psql -U postgres -c "CREATE DATABASE tuition_media;"

# create tables, types and constraints
psql -U postgres -d tuition_media -f database/schema.sql

# create functions, procedures and triggers
psql -U postgres -d tuition_media -f database/functions.sql

# seed the default subjects
psql -U postgres -d tuition_media -f database/seed_subjects.sql

# apply migrations in numeric order, if any
# (PowerShell)
Get-ChildItem database\migrations\*.sql | Sort-Object Name | ForEach-Object {
  psql -U postgres -d tuition_media -f $_.FullName
}

# optional: sample data
psql -U postgres -d tuition_media -f database/seed.sql
```

Verify with:

```bash
psql -U postgres -d tuition_media -c "\dt"
```

### 5. Run the app

Open **two terminals**.

```bash
# Terminal 1: API
cd server
npm run dev        # http://localhost:5000
```

```bash
# Terminal 2: React app
cd client
npm start          # http://localhost:3000
```

---

## 📡 API Reference

All endpoints live under `/api`. Protected routes expect the token in the header:

```
Authorization: Bearer <your_jwt_token>
```

### Response conventions

Responses are always wrapped in a **keyed object**, never a bare array:

```json
{ "teachers": [ { "teacher_id": 1, "avg_rating": 4.8 } ] }
```

Errors always look like this:

```json
{ "error": "Human-readable message" }
```

### Endpoints

| Base path | Purpose | Access |
|---|---|---|
| `/api/auth` | Register and log in | Public |
| `/api/subjects` | List subjects, add a subject | Public read · login to add |
| `/api/teachers/search` | Search tutors by subject, district, gender, rate range | Public |
| `/api/teachers/:id` | Public teacher profile | Public |
| `/api/teachers/me` | Own teacher profile | Teacher |
| `/api/students/me` · `/api/students/:id` | Student profiles | Logged in |
| `/api/teacher-posts` | Tuition openings | Public read · teacher writes |
| `/api/student-requests` | Tutor requests | Public read · student writes |
| `/api/applications/posts/*` | Apply to an opening, view, accept | Student / Teacher |
| `/api/reviews` | Rate a teacher after a match | Public read · student writes |
| `/api/questions` · `/api/answers` | Q&A board (image upload) | Logged in |
| `/api/resources` | Upload, list, download study material | Logged in |
| `/api/bookmarks` | Toggle a bookmark on a resource | Logged in |
| `/api/notifications` | List, unread count, mark as read | Logged in |

---

## 🗄️ Database Design

The schema is normalized and enforces its own rules, so bad data is rejected **even if the application code has a bug**.

### Entity relationship overview

```mermaid
erDiagram
    users ||--o| students : "is a"
    users ||--o| teachers : "is a"
    teachers ||--o{ teacher_subjects : teaches
    subjects ||--o{ teacher_subjects : "taught by"
    teachers ||--o{ teacher_tuition_posts : publishes
    students ||--o{ student_tuition_requests : publishes
    teacher_tuition_posts ||--o{ teacher_post_applications : receives
    student_tuition_requests ||--o{ student_request_applications : receives
    teacher_post_applications ||--o| matches : "becomes"
    matches ||--o| reviews : "earns"
    teachers ||--o{ reviews : "is reviewed"
    users ||--o{ questions : asks
    questions ||--o{ answers : has
    users ||--o{ resources : uploads
    resources ||--o{ resource_bookmarks : "saved as"
    users ||--o{ notifications : receives
```

### Tables

| Group | Tables |
|---|---|
| **Accounts** | `users`, `students`, `teachers` |
| **Catalogue** | `subjects`, `teacher_subjects` |
| **Marketplace** | `teacher_tuition_posts`, `student_tuition_requests`, `teacher_post_applications`, `student_request_applications`, `matches` |
| **Community** | `reviews`, `questions`, `answers`, `resources`, `resource_bookmarks` |
| **System** | `notifications` |

### Database-level logic

| Feature | Implementation |
|---|---|
| Custom types | ENUMs: `user_role`, `post_status`, `app_status`, `mode_type` |
| Data integrity | `CHECK` constraints: hourly rate above zero, phone number of exactly 11 digits, expected salary above 1000 |
| Auto-rating | Trigger `after_review_change` calls `update_teacher_rating()` to keep `avg_rating` and `total_reviews` current |
| Tutor search | SQL function `search_teachers()` with optional subject, district, gender, and rate filters |
| Safe match creation | Stored procedure `accept_post_application()` locks the application, accepts it, auto-rejects competing pending applications, and inserts a `matches` row in one transaction |
| Notifications | Triggers fire on application status changes and on new answers |

---

## 🧭 Roadmap

**Done**
- [x] Role-based authentication (JWT + bcrypt)
- [x] Tutor search with filters
- [x] Tuition openings, tutor requests, and application workflow
- [x] Transactional match creation
- [x] Reviews with auto-updated ratings
- [x] Q&A board with image uploads
- [x] Resource sharing with bookmarks
- [x] Notifications
- [x] Admin dashboard with match-based reports and moderation

**Planned**
- [ ] Let users create new subjects while picking one, and attach multiple subjects to a post or request
- [ ] Pagination on list endpoints
- [ ] Reject endpoint for applications
- [ ] Bookmarks for posts, requests, and teachers
- [ ] Direct messaging between matched students and teachers
- [ ] Single dashboard summary endpoint
- [ ] Login check for suspended accounts
- [ ] Tests (Jest + Supertest)
- [ ] Cloud file storage (S3 or Cloudinary)
- [ ] Email verification and password reset
- [ ] Docker Compose setup
- [ ] Deployment (Render / Railway + Vercel)

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome.

1. Fork the repository
2. Create a branch: `git checkout -b feature/your-feature`
3. Follow the existing pattern: one route, one controller, one model per resource
4. Commit with a clear message: `git commit -m "Add pagination to teacher search"`
5. Push and open a pull request describing what changed and why

---

## 📄 License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for details.

---

<div align="center">

### 👨‍💻 Author

**WRIDDHO**

[![GitHub](https://img.shields.io/badge/GitHub-WRIDDHO-181717?style=for-the-badge&logo=github)](https://github.com/WRIDDHO)

If you found this project useful, please consider giving it a ⭐

</div>