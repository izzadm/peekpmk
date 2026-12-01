
# PeekPMK

A full-stack community platform designed to connect Malaysian students in South Korea, centralize community resources, and simplify communication among PPMK members.

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.0-3178C6?logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Backend-3FCF8E?logo=supabase&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-3.3-06B6D4?logo=tailwindcss&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-4.4-646CFF?logo=vite&logoColor=white)

## Overview

PeekPMK is a mobile-oriented web application developed to provide Malaysian students studying in South Korea with a centralized community platform.

The project aims to reduce the fragmentation of information across different communication channels by bringing community announcements, group discussions, events, member profiles, and useful local resources into a single application.

## Key Features

### Membership Verification and Authentication
- Registration using PPMK membership credentials.
- Membership verification before account creation.
- Password-based login.
- Client-side login state management.
- Database-backed authentication functions.

### Community Announcements
- Centralized community announcement interface.
- Dedicated home dashboard for members.

### Community Chat
- Group chat rooms.
- Database-backed text messaging.
- Message history and timestamps.
- Member information and profile display.

### Event Calendar
- Dedicated calendar interface for community events.
- Centralized access to community schedules.

### Location Discovery
- Halal restaurant discovery interface.
- Mosque and community resource listings.
- Location search and category filtering.

### Member Profiles
- Personal member profiles.
- University and academic information.
- Account management interface.

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | React, TypeScript |
| Backend | Supabase |
| Database | PostgreSQL |
| Styling | Tailwind CSS |
| Build Tool | Vite |
| Icons | Lucide React |
| Version Control | Git & GitHub |

## System Architecture

The application follows a component-based frontend architecture integrated with a Supabase backend.

    User
      |
      v
    React + TypeScript Frontend
      |
      v
    Supabase JavaScript Client
      |
      +-- Database RPC Functions
      |     +-- Membership Verification
      |     +-- Account Registration
      |     +-- User Authentication
      |
      +-- PostgreSQL Database
            +-- Member Information
            +-- Chat Rooms
            +-- Chat Messages

## Project Structure

    peekpmk/
    ├── src/
    │   ├── components/       # Application screens and UI components
    │   ├── hooks/            # Authentication and state management
    │   ├── lib/              # Supabase client configuration
    │   └── App.tsx           # Application entry component
    ├── supabase/
    │   └── migrations/       # Database migrations
    ├── package.json
    ├── tailwind.config.js
    ├── vite.config.ts
    └── README.md

## Getting Started

### Prerequisites

- Node.js
- npm
- Supabase project
- Git

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/izzadm/peekpmk.git
   cd peekpmk
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Create a `.env` file in the project root:

   ```env
   VITE_SUPABASE_URL=your_supabase_url
   VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
   ```

4. Configure the Supabase database using the SQL migrations provided in `supabase/migrations/`.

5. Start the development server:

   ```bash
   npm run dev
   ```

### Production Build

```bash
npm run build
```

## Security Considerations

The project explores several aspects of web application security, including:

- Membership-based account registration.
- Database-side credential verification.
- Authentication-related state management.
- Environment-based backend configuration.

As this project is a prototype, further security hardening is required before production deployment.

## Learning Outcomes

Through the development of PeekPMK, the project provided practical experience in:

- Full-stack web application development.
- Frontend and backend integration.
- Relational database management.
- User authentication and membership verification.
- API and database RPC integration.
- Component-based software architecture.
- Community-oriented application design.

## Future Improvements

- Implement stronger token-based session management.
- Review and strengthen database access control policies.
- Introduce role-based access control.
- Implement real-time messaging and notifications.
- Integrate verified location data and interactive maps.
- Conduct application security testing.
- Improve automated testing and deployment workflows.

## Project Status

Development prototype.

Some features currently use demonstration data or preliminary interfaces and require further development before production deployment.

## Developer

**izzadm**

GitHub: [@izzadm](https://github.com/izzadm)

