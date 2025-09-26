# 🚀 Applicant Tracking System (ATS)

An enterprise-grade Applicant Tracking System (ATS) built to manage the complete recruitment lifecycle — from job requisition to candidate onboarding. Designed for scalability, automation, and collaboration, the system empowers hiring teams to streamline operations and deliver great candidate experiences.

---

## 📌 Target Audience

- Product Team  
- Engineering  
- QA  
- IT Security

---

## 🧩 Core Features

### 1. 📄 Job Requisition & Posting
- Job creation using templates
- Custom approval chains
- Budget & role justification
- Publish to:
  - Company careers page
  - External job boards: LinkedIn, Naukri, Indeed
  - Internal job board (for internal mobility)

### 2. 🔍 Candidate Sourcing
- Add candidates via:
  - Manual entry
  - Resume upload
  - CSV import
- Integrations:
  - LinkedIn Recruiter
  - Job boards
- Employee referrals & internal applications

### 3. 🧠 Resume Parsing & Search
- AI-powered parsing for auto-populating candidate fields
- Advanced filters:
  - Keywords
  - Experience
  - Skills
  - Location

### 4. 📊 Application Workflow Management
- Customizable recruitment stages:  
  _Screening → Interview → Offer → Background → Join_
- Drag-and-drop candidate pipeline
- Bulk actions: move, reject
- Tags, ratings, notes per candidate

### 5. 🗓️ Interview Management
- Auto-scheduling with Google/Outlook calendar sync
- Define interview panels and rounds (HR, Tech, Manager)
- Custom feedback forms
- Auto-reminders and conflict detection

### 6. ✉️ Offer Management
- Offer letter generation using templates
- Support for salary, bonus, and stock components
- Approval workflows
- Digital signature and candidate acceptance tracking

### 7. 🔔 Notifications & Reminders
- Automated notifications (Email/SMS/App) for:
  - Interview invites
  - Feedback reminders
  - Offer stage changes
- Custom templates per event

### 8. 📈 Reports & Dashboards
- Prebuilt & custom reports:
  - Time-to-hire
  - Offer conversion rate
  - Source effectiveness
  - Interview-to-offer ratio
- Filter by department, date, role, geography
- Export options: Excel, PDF
- Integrations: Power BI, Tableau

---

## 🔐 Security & Compliance

- Role-Based Access Control (RBAC)
- End-to-end encryption of sensitive data
- Activity audit logs
- GDPR-ready architecture
- SOC2-aligned data practices

---

## ⚙️ Tech Stack

- **Backend:** Node.js/ Supabase
- **Frontend:** React.js
- **Database:** PostgreSQL / MongoDB
- **Integrations:** LinkedIn, Naukri, Google Calendar, Outlook, SMS/Email providers
- **Infrastructure:** Docker | Kubernetes | CI/CD enabled

---

## 📁 Repository Structure

```bash
├── /api                # Backend APIs
├── /frontend           # UI components & views
├── /db                 # Migrations & seed data
├── /docs               # Architecture & feature docs
├── /scripts            # DevOps and automation scripts
├── README.md
└── .env.example        # Environment variable template
