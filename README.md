# 🎓 Academia Hub - ERP Management System

A production-grade Academy Management System with advanced RBAC, real-time notifications, and comprehensive attendance tracking.

## ✨ Features

### 🔐 Authentication & Authorization
- Google OAuth integration via Supabase
- Role-based access control (Student, Faculty, Admin)
- Row-level security (RLS) policies
- Default admin accounts pre-configured

### 👥 User Management
- Admin-controlled user creation
- Student and Faculty profiles
- Role assignment and management
- Profile customization

### 📚 Academic Management
- Subject creation and management
- Student enrollment control
- Faculty assignment to subjects
- Monthly period tracking

### 📊 Attendance System
- Bulk attendance marking with toggle UI
- Subject-wise attendance tracking
- Attendance percentage auto-calculation
- Visual charts and trend graphs
- Edit past attendance (7-day window)

### 📝 Remarks & Feedback
- Faculty remarks for students
- Parent-visible remarks
- Categorized by type (academic/behavioral/achievement)
- Real-time notifications

### 🔔 Notification System
- Real-time notifications using Supabase Realtime
- Notification types: attendance, remarks, announcements, admin
- Unread count badge
- Mark as read functionality

### 📅 Timetable Management
- Day-wise class schedules
- Room allocation
- Conflict prevention
- Student and Faculty views

### 📢 Announcements
- System-wide broadcasts
- Role-based targeting
- Subject-specific announcements
- Priority levels and expiry dates

### 📱 Progressive Web App (PWA)
- Installable on mobile devices
- Offline support
- App-like experience
- Push notifications ready

### 🎨 Design System
- Modern SaaS UI with glassmorphism
- Dark/light mode toggle
- Fully responsive (mobile-first)
- Collapsible sidebar + top navbar
- Clean typography and spacing

## 🛠️ Tech Stack

- **Frontend**: Next.js 14 (App Router), React 18, TypeScript
- **Styling**: Tailwind CSS v4, shadcn/ui components
- **Backend**: Supabase (PostgreSQL, Auth, Realtime)
- **State Management**: Zustand, React Context
- **Charts**: Recharts
- **Animations**: Framer Motion
- **PWA**: next-pwa

## 📁 Project Structure

```
academia-hub/
├── app/                    # Next.js App Router
│   ├── layout.tsx         # Root layout with theme
│   ├── page.tsx           # Landing page
│   └── globals.css        # Global styles
├── components/
│   └── ui/                # shadcn/ui components (12)
├── lib/
│   ├── supabase/          # Supabase client utilities
│   └── utils.ts           # Helper functions
├── types/
│   └── database.ts        # TypeScript types
├── supabase/
│   ├── migrations/        # SQL schema files
│   └── README.md          # Database setup guide
├── public/
│   └── manifest.json      # PWA manifest
└── middleware.ts          # Auth middleware
```

## 🚀 Quick Start

### Prerequisites
- Node.js 18+ installed
- A Supabase account (for later setup)

### Installation

1. **Clone/Navigate to the project**:
```bash
cd H:\academia-hub
```

2. **Install dependencies** (already done):
```bash
npm install
```

3. **Configure environment variables**:
```bash
# Copy .env.example to .env.local
cp .env.example .env.local

# Update with your Supabase credentials (when ready)
NEXT_PUBLIC_SUPABASE_URL=your_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key
```

4. **Run development server**:
```bash
npm run dev
```

5. **Open in browser**:
```
http://localhost:3000
```

## 🗄️ Database Setup

When you're ready to connect Supabase:

1. Create a Supabase project at https://supabase.com
2. Enable Google OAuth in Authentication settings
3. Run SQL migrations in order:
   - `supabase/migrations/001_schema.sql`
   - `supabase/migrations/002_rls_policies.sql`
   - `supabase/migrations/003_functions_triggers.sql`
   - `supabase/migrations/004_seed.sql`
4. Set default admins: `SELECT set_default_admins();`
5. Update `.env.local` with your Supabase credentials

**Detailed instructions**: See `supabase/README.md`

## 👤 Default Admin Accounts

The following emails are configured as admins:
- `sinharonitraj@gmail.com`
- `sinharomitraj@gmail.com`

These accounts will be granted admin privileges automatically after first login.

## 📊 Database Schema

### Core Tables (11)
- **profiles** - User accounts (extends auth.users)
- **students** - Student-specific information
- **faculty** - Faculty-specific information
- **subjects** - Courses/subjects
- **subject_enrollments** ⭐ - Controls student/faculty/subject relationships
- **attendance** - Daily attendance records
- **timetable** - Class schedules
- **remarks** - Student feedback/remarks
- **notifications** - Real-time notification system
- **announcements** - System-wide broadcasts
- **feedback_contact** - Website feedback forms

### Key Features
- **Monthly Period Tracking**: All data organized by `YYYY-MM` format
- **Enrollment-Based Visibility**: Students only see enrolled subjects
- **Automatic Notifications**: Triggers for attendance, remarks, announcements
- **Attendance Calculation**: Built-in functions for percentage calculation
- **RLS Security**: Complete row-level security for all tables

## 🔑 RBAC Rules

### Student Role
- ✅ View own profile and data
- ✅ View enrolled subjects only
- ✅ View own attendance and remarks
- ✅ View own timetable
- ✅ Receive notifications
- ❌ Cannot modify any data

### Faculty Role
- ✅ View own profile
- ✅ View assigned subjects
- ✅ View enrolled students
- ✅ Create and manage subjects
- ✅ Mark and edit attendance (7-day window)
- ✅ Add and manage remarks
- ✅ Create announcements
- ❌ Cannot access other faculty's data

### Admin Role
- ✅ Full system access
- ✅ Create/edit/delete users
- ✅ Assign roles
- ✅ Manage all subjects
- ✅ Control enrollments
- ✅ View all attendance and reports
- ✅ System-wide announcements
- ✅ View feedback submissions

## 📱 Mobile Experience

- Bottom navigation on mobile
- Touch-friendly UI (min 44px buttons)
- Responsive tables → card views
- Swipe gestures
- PWA installable
- Optimized for small screens

## 🎨 UI Components

Built with shadcn/ui (12 components):
- Button, Card, Input, Label
- Dialog, Avatar, Dropdown Menu
- Toast (with custom hook)
- Table, Skeleton, Badge

All components support dark/light mode and are fully accessible.

## 🔧 Available Scripts

```bash
# Development
npm run dev          # Start dev server

# Production
npm run build        # Build for production
npm start            # Start production server

# Linting
npm run lint         # Run ESLint
```

## 📈 Progress

- ✅ Phase 1: Project Setup (4/4 complete)
- ✅ Phase 2: Database & Auth Setup (4/4 complete)
- 🔄 Phase 3-12: UI Components & Features (57 remaining)

See `PROGRESS.md` for detailed breakdown.

## 🤝 Contributing

This is a custom ERP system. If you need to make changes:

1. Follow the existing code structure
2. Maintain TypeScript types
3. Test RLS policies thoroughly
4. Update documentation

## 📄 License

Private project - All rights reserved.

## 🆘 Support

For issues or questions:
1. Check `supabase/README.md` for database setup
2. Check `PROGRESS.md` for implementation status
3. Review RLS policies in `002_rls_policies.sql`

---

**Built with ❤️ using Next.js 14 and Supabase**
# academy-hub
