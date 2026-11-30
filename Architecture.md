# Architecture

CareerConnect is a web application with three layers:

- **Frontend:** HTML, CSS and JavaScript pages (`src/pages`)
- **Backend:** Node.js with Express.js
  - `routes/`: handle requests (auth, jobs, applications, profiles, recruiters, notifications, 2FA)
  - `domain/`: core logic for jobs, applications and notifications
  - `services/`: AI resume analysis, job matching, job description drafting
  - `middleware/`: authentication and access control
- **Database:** SQLite (`src/database`)

**Other tools:** bcrypt and cookie sessions for login, Multer for resume uploads, the OpenAI API for AI features, and GitHub Actions for CI.