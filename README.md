Task Pilot – Employee Task Management System

A web-based Employee Task Management System built with PHP, MySQL, HTML, CSS, JavaScript, and XAMPP. Task Pilot helps organizations assign work, monitor progress, manage employees, track deadlines, and notify employees about newly assigned tasks.

📌 Project Overview

Task Pilot is designed around two user roles:

Administrator – manages employees and tasks across the organization.

Employee – views assigned tasks, updates task status, manages their profile, and receives notifications.

The application follows a simple layered/MVC-inspired structure with separate presentation, application logic, model, and database layers.

✨ Features

🔐 Authentication & Authorization

User login system

Role-based access control

Separate Admin and Employee dashboards

Session-based authentication

👨‍💼 Admin Features

View dashboard statistics

Add, edit, and delete employee accounts

Create and assign tasks

View all tasks

Edit and delete tasks

Filter tasks by:

Due Today

Overdue

No Deadline

All Tasks

Monitor task status and employee activity

👨‍💻 Employee Features

View personal dashboard

View assigned tasks

Update task status

Track pending, in-progress, completed, and overdue tasks

Edit profile information

🔔 Notification System

In-app notifications when a task is assigned

Notification type and date

Unread notification count

Read/unread notification handling

📊 Task Management

Each task can contain:

Title

Description

Assigned employee

Due date

Status

Creation date

Supported task statuses:

pending

in_progress

completed

🛠️ Technologies Used

Technology

Purpose

PHP

Server-side logic, authentication, CRUD operations

MySQL / MariaDB

Database management

HTML5

Page structure

CSS3

User interface and styling

JavaScript

Interactive UI behaviour

PDO

Database connection

XAMPP

Local Apache and MySQL environment

phpMyAdmin

Database administration

🏗️ System Architecture

┌──────────────────────────────┐
│      Presentation Layer      │
│ PHP Pages + HTML/CSS/JS      │
└──────────────┬───────────────┘
               │
┌──────────────▼───────────────┐
│     Application / Logic      │
│ Authentication, CRUD, Actions│
└──────────────┬───────────────┘
               │
┌──────────────▼───────────────┐
│          Model Layer         │
│ User.php / Task.php /        │
│ Notification.php             │
└──────────────┬───────────────┘
               │
┌──────────────▼───────────────┐
│          Data Layer          │
│       MySQL Database         │
│ users / tasks / notifications│
└──────────────────────────────┘

📂 Project Structure

employee_task_manager/
│
├── app/
│   ├── Model/
│   │   ├── User.php
│   │   ├── Task.php
│   │   └── Notification.php
│   │
│   ├── add-task.php
│   ├── add-user.php
│   ├── login.php
│   ├── notification.php
│   ├── notification-count.php
│   ├── notification-read.php
│   ├── update-task.php
│   ├── update-task-employee.php
│   ├── update-user.php
│   └── update-profile.php
│
├── css/
│   └── style.css
│
├── img/
│   └── user.png
│
├── inc/
│   ├── header.php
│   └── nav.php
│
├── DB_connection.php
├── task_management_db.sql
├── DB.sql
├── login.php
├── index.php
├── create_task.php
├── tasks.php
├── my_task.php
├── notifications.php
├── profile.php
├── edit_profile.php
├── user.php
├── add-user.php
├── edit-user.php
├── delete-user.php
├── edit-task.php
├── edit-task-employee.php
├── delete-task.php
├── logout.php
└── README.md

⚙️ Requirements

Before running the project, install:

XAMPP

Apache

MySQL/MariaDB

PHP 7.4 or higher

A modern web browser

The project was developed and tested using a local XAMPP environment.

🚀 Installation & Setup

1. Clone the Repository

git clone https://github.com/suvranildas/Employee-Task-Manager.git

Or download the repository as a ZIP file and extract it.

2. Move the Project to XAMPP

Copy the project folder into the XAMPP htdocs directory.

Example:

C:\xampp\htdocs\employee_task_manager

On macOS, the XAMPP web directory is commonly:

/Applications/XAMPP/htdocs/employee_task_manager

3. Start XAMPP

Open XAMPP Control Panel and start:

Apache

MySQL

4. Create the Database

Open phpMyAdmin:

http://localhost/phpmyadmin/

Create a database named:

task_management_db

Import the following SQL file from the project:

task_management_db.sql

This creates the required tables:

users

tasks

notifications

5. Check Database Connection

The project uses the following local database configuration:

$host = "localhost";
$username = "root";
$password = "";
$database = "task_management_db";

The connection is configured in:

DB_connection.php

If your MySQL username, password, host, or database name is different, update that file accordingly.

6. Run the Application

Open your browser and visit:

http://localhost/employee_task_manager/

You should see the login page.

🔑 Demo Login Credentials

The included database contains demo accounts.

Admin

Username: admin
Password: 123

Employee

Username: john
Password: 123

Note: These are demonstration credentials from the project database. For production use, create strong passwords and do not commit real credentials to GitHub.

🗄️ Database Design

The application uses three main tables.

users

Stores administrator and employee accounts.

Column

Description

id

Primary key

full_name

User's full name

username

Login username

password

Hashed password

role

admin or employee

created_at

Account creation timestamp

tasks

Stores assigned tasks.

Column

Description

id

Primary key

title

Task title

description

Task details

assigned_to

Employee/user ID

due_date

Task deadline

status

Task progress status

created_at

Task creation timestamp

notifications

Stores task assignment notifications.

Column

Description

id

Primary key

message

Notification message

recipient

Receiving user's ID

type

Notification category

date

Notification date

is_read

Read/unread status

The tasks.assigned_to field references users.id.

🔄 Application Workflow

User Login
    │
    ├── Admin
    │    ├── Manage Employees
    │    ├── Create Task
    │    ├── Assign Task
    │    ├── Track All Tasks
    │    └── View Notifications
    │
    └── Employee
         ├── View Assigned Tasks
         ├── Update Task Status
         ├── Track Deadlines
         ├── View Notifications
         └── Update Profile

When an administrator assigns a task, the system stores the task and creates a corresponding notification for the assigned employee.

🎯 Project Objectives

Provide a centralized platform for task assignment and tracking.

Reduce dependence on spreadsheets and scattered communication.

Implement role-based access control.

Track task deadlines and progress.

Provide dashboard-based task statistics.

Notify employees when new tasks are assigned.

Demonstrate practical PHP and MySQL web application development.

📚 Learning Outcomes

This project provides practical experience in:

PHP web development

MySQL database design

CRUD operations

Authentication and authorization

Role-based access control

PHP sessions

Database connectivity using PDO

MVC-inspired application organization

Dashboard design

Task workflow management

Notification systems

Local development using XAMPP

🔮 Future Enhancements

Possible improvements include:

Task comments

File attachments

Email notifications

Task priority levels

Advanced search

Task analytics and charts

Password reset functionality

Improved input validation and security

Responsive/mobile-first improvements

Production deployment

📖 Project Documentation

The project documentation describes the objectives, architecture, database design, implementation, features, and conclusion of Task Pilot.

👨‍🎓 Author

Suvranil Das

MCA
School of Information Science and Technology
Maulana Abul Kalam Azad University of Technology, West Bengal

🔗 Repository

GitHub:

https://github.com/suvranildas/Employee-Task-Manager

📄 License

This project is intended primarily for academic and learning purposes.

⭐ If you find this project useful, consider giving the repository a star!
