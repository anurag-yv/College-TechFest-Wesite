# College TechFest Website

A team-based web application for planning and managing a college technical festival. Students can explore events and register online, while organizers can manage events and participants through an admin dashboard.

**Repository:** https://github.com/anurag-yv/College-TechFest-Wesite

## 1. Project Overview

The College TechFest Website provides a centralized platform for festival information, event discovery, student registration, and event administration.

### Objectives
- Publish festival and event information online.
- Allow students to register for events.
- Let administrators create, update, and manage events.
- Store event and registration data in MySQL.
- Reduce manual registration and participant tracking.
- Practice teamwork, project planning, version control, and testing.

## 2. Technologies

| Technology | Purpose |
|---|---|
| PHP 8+ | Backend and server-side logic |
| MySQL 8+ | Database |
| HTML5 | Page structure |
| CSS3 | Styling |
| Bootstrap 5 | Responsive UI |
| JavaScript | Client-side interactions |
| Apache / XAMPP | Local development server |
| Git and GitHub | Version control and collaboration |

## 3. Features

### Student
- View festival details and event listings.
- View event description, date, venue, and registration deadline.
- Register, log in, and log out.
- Register for available events.
- View and cancel their registrations.
- Manage profile information.

### Administrator
- Secure admin login.
- Add, edit, and delete events.
- View and search participant registrations.
- View participant counts for each event.
- Manage event status, capacity, and registration deadlines.

### Public
- Home, About, Events, Contact, and FAQ pages.

## 4. Suggested Team Roles

For a five-member team:

| Member | Role | Responsibilities |
|---|---|---|
| Member 1 | Project Manager | Planning, task allocation, meetings, integration |
| Member 2 | Frontend Developer | Home page, event pages, responsive UI |
| Member 3 | Backend Developer | PHP authentication, sessions, registration logic |
| Member 4 | Database Developer | MySQL schema, queries, database integration |
| Member 5 | Admin & QA Developer | Admin dashboard, testing, documentation |

All members should review code, test their changes, update task status, and contribute to documentation. Adjust roles to match the actual team.

## 5. Development Timeline — 8 Weeks

| Week | Phase | Activities | Deliverable |
|---|---|---|---|
| 1 | Planning | Requirements, features, team roles, task breakdown | Requirements document |
| 2 | Design | Wireframes, user flows, ER diagram, UI decisions | Design plan |
| 3 | Setup | XAMPP, GitHub workflow, project folders, database setup | Working environment |
| 4 | Frontend | Home, event listing/details, forms, responsive layout | Frontend pages |
| 5 | Backend | Authentication, sessions, event registration, validation | Student module |
| 6 | Admin | Event CRUD, participant list, counts and filters | Admin module |
| 7 | Integration & Testing | Integration, test cases, bug fixes, regression testing | Tested application |
| 8 | Deployment & Documentation | Deployment, screenshots, README, presentation | Final submission |

### Detailed Activities

**Week 1 — Requirement Analysis and Planning**
1. Identify users: students, organizers, and administrators.
2. Gather and finalize functional requirements.
3. Select features for the first release.
4. Break the project into modules and tasks.
5. Assign owners, estimates, and priorities.
6. Create a project timeline and task board.

**Week 2 — UI and Database Design**
1. Create wireframes for main pages.
2. Define student and admin workflows.
3. Design database tables and relationships.
4. Prepare an ER diagram.
5. Agree on layout, colors, and reusable UI components.

**Week 3 — Environment Setup**
1. Install and configure XAMPP.
2. Create the project under `htdocs`.
3. Create the GitHub repository and project board.
4. Set up PHP files and database connection.
5. Create and test the MySQL database.

**Week 4 — Frontend Development**
1. Build home and festival information pages.
2. Build event listing and event details pages.
3. Create login and registration forms.
4. Build student and admin dashboard layouts.
5. Make pages responsive and add client-side interactions.

**Week 5 — Backend Development**
1. Implement database connection using PDO.
2. Implement student registration and login.
3. Add password hashing and session management.
4. Retrieve event data from MySQL.
5. Implement event registration and cancellation.
6. Validate all inputs on the server.
7. Prevent duplicate registrations.

**Week 6 — Admin Dashboard**
1. Implement admin authorization.
2. Build the dashboard.
3. Add event creation, editing, and deletion.
4. Display, search, and filter registrations.
5. Show event-wise participant counts.
6. Enforce registration deadlines and capacity.

**Week 7 — Integration and Testing**
1. Integrate frontend, backend, and database modules.
2. Test registration, login, and logout.
3. Test event registration and cancellation.
4. Test duplicate, expired, and full-event cases.
5. Test admin permissions and event management.
6. Fix bugs and perform regression testing.

**Week 8 — Deployment and Documentation**
1. Configure production database credentials securely.
2. Deploy to suitable PHP hosting.
3. Test the deployed application.
4. Prepare screenshots, documentation, and presentation.
5. Demonstrate the project to the faculty.

## 6. Project Management

Use GitHub Projects to track tasks with these columns:

- Backlog
- To Do
- In Progress
- In Review
- Testing
- Done

Each task should have a title, description, assignee, priority, estimate, and status.

### Example Task Breakdown

| ID | Task | Owner | Estimate |
|---|---|---|---|
| T01 | Requirement analysis | Member 1 | 2 days |
| T02 | Database schema and ERD | Member 4 | 2 days |
| T03 | Home page | Member 2 | 3 days |
| T04 | Student authentication | Member 3 | 4 days |
| T05 | Event management | Member 5 | 4 days |
| T06 | Database integration | Member 4 | 3 days |
| T07 | Integration testing | All members | 4 days |
| T08 | Deployment and documentation | Member 1 | 3 days |

Estimates are initial planning values; tasks may overlap and should be updated as work progresses.

### Meeting Routine
Meet twice per week and discuss:
1. What was completed?
2. What is in progress?
3. What is blocked?
4. What will be done next?

Record decisions and update the task board.

### GitHub Workflow
1. Clone the repository.
2. Create a branch for each feature or fix.
3. Make and test changes locally.
4. Commit with a meaningful message.
5. Push the branch and open a pull request.
6. Request a teammate review.
7. Merge after approval and testing.

Example branches:

```text
feature/home-page
feature/student-authentication
feature/event-registration
feature/admin-dashboard
fix/duplicate-registration
```

Example commit messages:

```text
Add responsive home page
Implement student login
Create event registration
Fix duplicate registration
Update database schema
```

### Coding Guidelines
- Use meaningful names and consistent formatting.
- Use PDO prepared statements for database queries.
- Hash passwords with `password_hash()` and verify with `password_verify()`.
- Validate input on the server.
- Keep credentials out of Git.
- Test changes before opening a pull request.
- Escape user-provided content before displaying it.

## 7. Suggested File Structure

```text
College-TechFest-Website/
├── assets/
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   └── script.js
│   └── images/
│       └── logo.png
├── config/
│   └── database.php
├── includes/
│   ├── header.php
│   ├── footer.php
│   ├── navbar.php
│   ├── auth.php
│   └── functions.php
├── admin/
│   ├── dashboard.php
│   ├── events.php
│   ├── add-event.php
│   ├── edit-event.php
│   ├── delete-event.php
│   └── registrations.php
├── student/
│   ├── dashboard.php
│   ├── profile.php
│   ├── my-registrations.php
│   └── cancel-registration.php
├── auth/
│   ├── login.php
│   ├── register.php
│   └── logout.php
├── events/
│   ├── index.php
│   ├── details.php
│   └── register.php
├── database/
│   └── schema.sql
├── index.php
├── about.php
├── contact.php
├── README.md
└── .gitignore
```

### Folder Responsibilities

| Folder/File | Purpose |
|---|---|
| `assets/` | CSS, JavaScript, and images |
| `config/database.php` | PDO database connection |
| `includes/` | Shared layout, authentication checks, helper functions |
| `admin/` | Admin dashboard and event/participant management |
| `student/` | Student dashboard, profile, and registrations |
| `auth/` | Login, registration, and logout |
| `events/` | Event listing, details, and registration |
| `database/schema.sql` | Database schema |
| `index.php` | Home page |

This is a proposed structure; align it with the files actually present in the repository.

## 8. Database Design

Database name: `college_techfest`

| Table | Purpose |
|---|---|
| `users` | Student and admin accounts |
| `events` | Festival event details |
| `registrations` | Student-to-event registrations |

Relationships:
- One user can have many registrations.
- One event can have many registrations.
- Each registration belongs to one user and one event.
- A user can register for a particular event only once.

### MySQL Schema

Save the following as `database/schema.sql`.

```sql
CREATE DATABASE IF NOT EXISTS college_techfest;
USE college_techfest;

CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    role ENUM('student', 'admin') NOT NULL DEFAULT 'student',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE events (
    id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(150) NOT NULL,
    description TEXT NOT NULL,
    category VARCHAR(100),
    event_date DATETIME NOT NULL,
    venue VARCHAR(150) NOT NULL,
    capacity INT UNSIGNED NOT NULL,
    registration_deadline DATETIME NOT NULL,
    status ENUM('upcoming', 'completed', 'cancelled')
        NOT NULL DEFAULT 'upcoming',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE registrations (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    event_id INT NOT NULL,
    registration_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT unique_user_event UNIQUE (user_id, event_id),

    CONSTRAINT fk_registration_user
        FOREIGN KEY (user_id) REFERENCES users(id)
        ON DELETE CASCADE,

    CONSTRAINT fk_registration_event
        FOREIGN KEY (event_id) REFERENCES events(id)
        ON DELETE CASCADE
);

CREATE INDEX idx_events_date ON events(event_date);
CREATE INDEX idx_registrations_event ON registrations(event_id);
CREATE INDEX idx_registrations_user ON registrations(user_id);
```

### Database Setup
1. Start Apache and MySQL in XAMPP.
2. Open phpMyAdmin.
3. Select the SQL tab and execute `database/schema.sql`.
4. Confirm that `users`, `events`, and `registrations` exist.

Or use the MySQL command line:

```bash
mysql -u root -p < database/schema.sql
```

### Sample Queries

Add an event:

```sql
INSERT INTO events
(title, description, category, event_date, venue, capacity, registration_deadline)
VALUES
('CodeSprint', 'A competitive programming event.', 'Coding',
 '2027-03-15 10:00:00', 'Computer Lab 1', 100,
 '2027-03-14 23:59:59');
```

List upcoming events:

```sql
SELECT *
FROM events
WHERE status = 'upcoming'
ORDER BY event_date ASC;
```

List registrations with student and event details:

```sql
SELECT u.name, u.email, e.title, r.registration_date
FROM registrations r
JOIN users u ON r.user_id = u.id
JOIN events e ON r.event_id = e.id
ORDER BY r.registration_date DESC;
```

Count participants per event:

```sql
SELECT e.id, e.title, COUNT(r.id) AS total_participants
FROM events e
LEFT JOIN registrations r ON r.event_id = e.id
GROUP BY e.id, e.title;
```

The unique constraint on `(user_id, event_id)` prevents duplicate registrations at the database level. The application must also safely enforce event capacity and registration deadlines.

## 9. PHP Database Connection

Create `config/database.php`:

```php
<?php

$host = "localhost";
$dbname = "college_techfest";
$username = "root";
$password = "";

try {
    $pdo = new PDO(
        "mysql:host=$host;dbname=$dbname;charset=utf8mb4",
        $username,
        $password
    );

    $pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
    $pdo->setAttribute(PDO::ATTR_DEFAULT_FETCH_MODE, PDO::FETCH_ASSOC);
} catch (PDOException $e) {
    error_log($e->getMessage());
    exit("Database connection failed.");
}
```

For production, load credentials from environment variables or a configuration file outside the public web directory.

## 10. Security Requirements

- Hash passwords with `password_hash()` and check them with `password_verify()`.
- Use prepared statements for all database queries.
- Validate inputs on the server.
- Regenerate session IDs after login.
- Check authentication and role on every protected page.
- Protect state-changing forms against CSRF.
- Escape user-generated output to prevent XSS.
- Ensure students can only view or modify their own registrations.
- Enforce registration deadlines and capacity on the server.
- Do not commit secrets or production credentials.
- Use HTTPS in production.

## 11. Testing Plan

| Test | Expected Result |
|---|---|
| Register with a new email | Account created |
| Register with an existing email | Rejected with a clear message |
| Login with valid credentials | Redirect to correct dashboard |
| Login with invalid credentials | Error shown |
| Register for an event | Registration saved |
| Register twice for same event | Duplicate prevented |
| Register after deadline | Registration rejected |
| Register for a full event | Registration rejected |
| Cancel registration | Registration removed |
| Student opens admin page | Access denied |
| Admin creates or edits event | Changes saved |
| Invalid form submission | Validation error shown |

## 12. Deliverables

- PHP source code.
- MySQL schema and database ER diagram.
- Requirement document.
- Website screenshots.
- Test cases and testing report.
- README and project presentation.
- Deployment URL, if deployed.
- GitHub repository with collaboration history.

## 13. Future Enhancements

- QR-code event check-in.
- Email registration confirmations.
- Certificate generation.
- Team-based event registration.
- Paid-event payment integration.
- Event feedback and ratings.
- CSV/Excel participant export.
- Organizer analytics dashboard.

## 14. Run Locally

### Requirements
- XAMPP with Apache, MySQL, and PHP 8+.
- Git.

### Steps

1. Clone the repository:

   ```bash
   git clone https://github.com/anurag-yv/College-TechFest-Wesite.git
   ```

2. Place the project folder inside:

   ```text
   C:\xampp\htdocs\
   ```

3. Start Apache and MySQL in XAMPP.
4. Import `database/schema.sql` using phpMyAdmin.
5. Configure `config/database.php` with local database credentials.
6. Open:

   ```text
   http://localhost/College-TechFest-Wesite/
   ```

## 15. Conclusion

The College TechFest Website is a practical team project for managing festival information, event registrations, and participants. The proposed plan covers requirements, design, development, testing, and deployment while giving team members experience with PHP, MySQL, GitHub collaboration, and project management.

**Project Status:** In Development  
**Project Type:** Team Project  
**Primary Technologies:** PHP, MySQL, HTML, CSS, JavaScript, Bootstrap
