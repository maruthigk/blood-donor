# Blood Donor Management System

A student-project starter application using HTML, CSS, JavaScript, Node.js, Express and MySQL.

## Requirements
- Node.js LTS
- XAMPP (or another local MySQL server)
- Visual Studio Code

## Setup
1. Start **MySQL** in XAMPP. Apache is not required for this Node.js project.
2. Open phpMyAdmin at `http://localhost/phpmyadmin`.
3. Import `database.sql` using the **Import** tab.
4. In VS Code, open this project folder.
5. Copy `.env.example` to `.env` and set your MySQL password and a long random `SESSION_SECRET`.
6. Open the VS Code terminal in this folder and run:
   ```bash
   npm install
   npm run seed-admin
   npm start
   ```
7. Open `http://localhost:3000` in your browser.

## Default admin login
Set `ADMIN_EMAIL` and `ADMIN_PASSWORD` in `.env` before running `npm run seed-admin`.
The sample admin email is `admin@example.com`; set a unique `ADMIN_PASSWORD` in `.env` before running the seed script. The script will not create an account when the password is missing.

## Deploy to Render
1. Push this project to a GitHub repository.
2. In Render, create a **Blueprint** and select the repository. Render will read `render.yaml`.
3. Before deploying, prepare an existing managed MySQL database. In its SQL console, select the application database and run `database.sql` without its initial `CREATE DATABASE` and `USE` statements if your provider does not allow those commands. The database user must be allowed to create and update tables; the app creates its session table at startup.
4. Enter the database host, username, password, database name, and a unique admin email and strong admin password when Render prompts for the Blueprint's unsynced environment variables. Keep the credentials private; Render generates `SESSION_SECRET`.
5. Once the database schema is loaded and the service is deployed, run `npm run seed-admin` from a terminal where `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`, `ADMIN_EMAIL`, and `ADMIN_PASSWORD` are set to the production values. You can use Render's **Shell** if it is available on your plan. On Windows PowerShell, use `npm.cmd run seed-admin` if the `npm` command is blocked by the execution policy.
6. Check `https://<your-service>.onrender.com/health`; it should report `{"status":"ok","database":"connected"}`.

The app requires a separate managed MySQL provider; the Blueprint only creates the Render web service. Before using real donor or patient data, address the production security and privacy items listed below. This educational prototype is not intended for real-world emergency or clinical use.

# blood-donor
## Main API endpoints
- `POST /api/auth/register` — create donor account and donor profile
- `POST /api/auth/login` — sign in
- `POST /api/auth/logout` — sign out
- `GET /api/auth/me` — current session
- `GET /api/donors?blood_group=O%2B&city=Bengaluru` — search available donors
- `POST /api/requests` — submit a blood request (signed in)
- `GET /api/requests/mine` — own requests (signed in)
- `GET /api/admin/summary` — admin summary
- `GET /api/requests/admin/all` — all requests (admin)
- `PATCH /api/requests/admin/:id/status` — update request status (admin)
- `GET /api/admin/donors` — donor list (admin)

## Important notes
- This is an educational prototype, not a hospital or blood-bank system. Donor search results do not guarantee that a person is eligible, available, compatible, or that blood is available. Confirm urgent needs with a licensed blood bank or hospital.
- Sessions are stored in the configured MySQL database. For Render, set `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`, and a unique, long random `SESSION_SECRET` in the service's environment settings. The app creates its sessions table automatically and will not start if it cannot initialize the database-backed session store.
- Before production, also configure CSRF protection, rate limiting, input validation, audit logging, backups, privacy/consent notices, and appropriate access controls. Never publish donor phone numbers without informed consent.
- The demo registration age range is a form validation example only, not a clinical eligibility rule.
