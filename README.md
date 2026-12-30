<p align="center">
  <img src="docs/banner.svg" alt="LMS Portal: courses, lessons and progress in one place" width="100%">
</p>

# LMS Portal

A learning management system (LMS) where students take courses, instructors teach them, and admins keep everything running.

> [!NOTE]
> **Status: planning.** This is my first GitHub project, and the portal has not been built yet. This page describes what it is going to do. The [roadmap](#roadmap) shows what is done.

[Who it is for](#who-it-is-for) · [Planned features](#planned-features) · [How it will work](#how-it-will-work) · [Roadmap](#roadmap) · [Get the project](#get-the-project) · [Contributing](#contributing)

## Who it is for

| Role | What they will do in the portal |
| --- | --- |
| 🎓 **Student** | Join courses, watch lessons, submit assignments, take quizzes and follow their own progress |
| 🧑‍🏫 **Instructor** | Create courses, upload lessons, set assignments and quizzes, and give grades and feedback |
| 🛠️ **Admin** | Manage users, approve courses, handle enrolments and view reports |

## Planned features

**Learning**
- Course catalogue with search and categories
- Lessons grouped into modules, with videos and files
- Progress tracking for every course

**Assessment**
- Quizzes with automatic marking
- Assignment uploads with grades and feedback
- Certificates for completed courses

**Management**
- Sign-up and login, with separate access for each role
- A dashboard for students, instructors and admins
- Announcements and deadline reminders

## How it will work

```mermaid
flowchart LR
    A[Instructor creates a course] --> B[Admin approves it]
    B --> C[Student enrols]
    C --> D[Lessons]
    D --> E[Quizzes and assignments]
    E --> F[Grades and feedback]
    F --> G[Certificate]
```

## Roadmap

- [x] Create the repository
- [x] Describe the project in this README
- [ ] Choose the technology and design the database
- [ ] Accounts, login and roles
- [ ] Courses, modules and lessons
- [ ] Enrolment and progress tracking
- [ ] Quizzes, assignments and grades
- [ ] Certificates, notifications and reports
- [ ] First live version

## Get the project

There is no app to run yet. To get a copy of the repository:

```bash
git clone https://github.com/pkskillmentor-star/LMS-Portal.git
cd LMS-Portal
```

Setup steps will be added here with the first working version.

## Contributing

Have an idea or found a mistake? [Open an issue](https://github.com/pkskillmentor-star/LMS-Portal/issues) and say what is needed, why it helps, and how we will know it is done.

To suggest a change, create a branch, keep it to one job, and open a pull request.
