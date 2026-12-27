# BaDingDong

**An attendance system for colleges, where students, lecturers and admins each get their own area.**

![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)

![Admin dashboard](https://github.com/user-attachments/assets/7567ec59-4456-4370-b5de-71adbad9eac4)

A team project from our Software Engineering degree.

## What it does

| User | What they can do |
|---|---|
| **Admin** | Manage students, lecturers, courses and lectures |
| **Lecturer** | See their courses, manage attendance records and answer student appeals |
| **Student** | See their courses and attendance, and send an appeal when a record looks wrong |

Everyone signs in on the same page and is taken to the area for their role. The app also has attendance charts and a dark mode.

## Tech stack

| Part | Technologies |
|---|---|
| App and API | Next.js 14, React, TypeScript |
| Database | MongoDB with Mongoose |
| Sign-in | NextAuth.js |
| Forms | React Hook Form, Zod |
| Design and charts | Tailwind CSS, Recharts, ApexCharts |

## Screenshots

**Attendance analytics**
![Attendance analytics](https://github.com/user-attachments/assets/5bce7ee0-38da-45cf-89ce-aaf2586ffcaf)

**Attendance, student view**
![Attendance, student view](https://github.com/user-attachments/assets/c39b7403-2690-4ccb-a133-c27ce539a10c)

**Student appeals**
![Student appeals](https://github.com/user-attachments/assets/2133f4f9-6d8e-4ca9-b4fb-d192244669f2)

**Attendance, lecturer view**
![Attendance, lecturer view](https://github.com/user-attachments/assets/19b72998-1881-4763-89b6-8a85043f641f)

**Dark mode**
![Dark mode](https://github.com/user-attachments/assets/180e536f-f40f-4fc4-8a34-27c194bc973f)

## Run it locally

You need Node.js 18 or later and a MongoDB database.

```bash
git clone https://github.com/oferElz/BadingDong.git
cd BadingDong
npm install
```

Create a file named `.env.local` in the project folder:

```
MONGODB_URI=your_mongodb_connection_string
NEXTAUTH_SECRET=any_long_random_text
NEXTAUTH_URL=http://localhost:3000
```

Then run:

```bash
npm run dev
```

Open http://localhost:3000. A new database is empty. To sign in, first add an admin to the `users` collection of a database named `BA-DINGDONG-DB`, with the fields `id`, `username`, `password` and `role` (`Admin`).

## Limitations

This is a course project, not a production system. Passwords are stored as plain text, so use only made-up accounts. The next step would be to hash them.

## Team

Ofer Elzara, Oran Efroni, David Zorin and Tomer Rotman.
