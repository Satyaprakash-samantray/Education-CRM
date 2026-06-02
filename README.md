# Education CRM

## Overview

Education CRM (Customer Relationship Management) is a web-based application designed to streamline customer relationship management processes for educational institutes. The system manages student data, course sales, customer inquiries, lead tracking, and support services, helping organizations improve operational efficiency and customer satisfaction.

---

## Features

### Admin Module

* Secure Login
* Profile Management
* Employee Management

  * Add Employee
  * View Employee
  * Update Employee
* Course Management

  * Add Course
  * View Courses
  * Update Course
  * Delete Course
* Sales Monitoring

  * View Sales Records
  * Sales Analytics
* Customer Management

  * View Customers
  * Search Customers
  * Edit Customer Details
* Feedback Management

### Employee Module

* Secure Login
* Profile Management
* Handle Customer Inquiries
* Lead Management

  * Discussion Tracking
  * Follow-up Management
* Customer Support Services

### Customer Module

* Registration and Login
* View Available Courses
* Purchase Courses
* Submit Feedback
* Manage Personal Profile

---

## Technology Stack

### Frontend

* HTML
* CSS
* JavaScript
* jQuery
* Bootstrap
* AJAX

### Backend

* Spring Boot
* Spring MVC

### Database

* MySQL

### Persistence Layer

* Spring Data JPA

---

## Database Design

### register

| Column   |
| -------- |
| id       |
| name     |
| email    |
| password |
| phoneno  |
| module   |

### customer_register

| Column   |
| -------- |
| id       |
| name     |
| email    |
| password |
| phoneno  |
| city     |

### sales

| Column         |
| -------------- |
| id             |
| customer_email |
| course         |
| price          |
| date           |
| time           |

### customer_inquiries

| Column            |
| ----------------- |
| id                |
| phoneno           |
| name              |
| interested_course |
| discussion        |
| inquiry_date      |
| inquiry_time      |
| follow_up_date    |
| calling_details   |

---

## Project Objectives

* Centralized customer and student management
* Efficient lead tracking and follow-up management
* Course sales monitoring and reporting
* Improved customer support services
* Enhanced operational efficiency for educational institutes

---

## Application Workflow

1. Customers register and explore available courses.
2. Customers purchase courses and submit inquiries.
3. Employees manage leads, discussions, and follow-ups.
4. Admin manages employees, courses, customers, and sales reports.
5. Feedback is collected and analyzed to improve services.

---

## Future Enhancements

* Email Notifications
* SMS Integration
* Dashboard Analytics and Charts
* Online Payment Gateway
* Role-Based Access Control
* Report Generation (PDF/Excel)
* Cloud Deployment

---

## Author

**Satyaprakash Samantray**

Java Full Stack Developer

---

## Screenshots

Add project screenshots here after deployment.

### Login Page

Login Page(screenshots/login.png)

### Admin Dashboard

Admin Dashboard(screenshots/admin-dashboard.png)

### Course Management

Course Management(screenshots/course-management.png)
