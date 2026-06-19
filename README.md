# Decodelab-task2-Ujjwal
SkillForge: Built the Backend
# 💾 SkillForge Database Integration

Built for the SkillForge Learning Management System.

This project integrates MongoDB with the SkillForge backend to provide persistent data storage, schema management, enrollment tracking, learning progress monitoring, certificate generation, and payment record management.

The database layer transforms SkillForge from a static educational platform into a fully data-driven Learning Management System capable of storing and retrieving real-time user information.

---

## 📁 Project Architecture Blueprint

```text
backend/
│
├── config/
│   └── database.js
│
├── models/
│   ├── Student.js
│   ├── Course.js
│   ├── Module.js
│   ├── Lesson.js
│   ├── Enrollment.js
│   ├── LessonProgress.js
│   ├── Certificate.js
│   ├── Payment.js
│   ├── FAQ.js
│   ├── Subscriber.js
│   ├── Testimonial.js
│   └── ContactMessage.js
│
├── routes/
│   ├── courses.js
│   ├── lessons.js
│   ├── enrollments.js
│   ├── progress.js
│   └── certificates.js
│
├── migrations/
│   ├── 001-enrollment-status-and-payment-backfill.js
│   └── 001-rollback.js
│
├── seed/
│   ├── seed.js
│   └── seedLessons.js
│
├── server.js
├── package.json
└── .env.example
```

---

## 🗄️ Database Collections

| Collection | Purpose |
|------------|---------|
| Students | User records |
| Courses | Course catalogue |
| Modules | Course modules |
| Lessons | Learning content |
| Enrollments | Student enrollments |
| LessonProgress | Progress tracking |
| Certificates | Course certificates |
| Payments | Payment records |
| Testimonials | Student feedback |
| Subscribers | Newsletter subscriptions |
| FAQs | Frequently asked questions |
| ContactMessages | Contact form submissions |

---

## 🔄 CRUD Operations

### Create
- Student Registration
- Course Enrollment
- Payment Records
- Contact Messages

### Read
- Course Retrieval
- Lesson Retrieval
- Progress Dashboard
- Certificates

### Update
- Learning Progress
- Enrollment Status
- Payment Verification

### Delete
- Subscriber Removal
- FAQ Management
- Course Cleanup

---

## 🔒 Security & Data Integrity

- Schema validation using Mongoose.
- Secure database connection through environment variables.
- Data consistency maintained through structured collections.
- Input validation before database operations.
- Proper error handling for CRUD operations.

---

## ⚙️ Installation & Execution Setup

### Install Dependencies

```bash
npm install
```

### Configure Environment

Create `.env`

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/skillforge_academy
```

### Seed Database

```bash
npm run seed
```

### Start Server

```bash
npm run dev
```

Expected Output

```text
MongoDB Connected

SkillForge Database Server Running On Port 5000
```

---

## 🛠️ Technology Stack

• MongoDB • Mongoose • Node.js • Express.js • Nodemon • dotenv
---

## 🎯 Learning Outcomes

- Database Design
- MongoDB Integration
- Mongoose ODM
- CRUD Operations
- Schema Modeling
- Data Relationships
- Backend Data Handling
- Real-Time Data Persistence

---

## 👨‍💻 Developer

Developed for the Full Stack Summer Internship | Database Integration Milestone Completed