# Library Management System with Barcode

## Project Overview

The **Library Management System with Barcode** is a web-based application developed to make library operations more organized and efficient.

The system provides a centralized platform for managing books, librarians, library members, and borrowing activities. It also incorporates barcode-related functionality to support book identification and streamline library management processes.

The main goal of this project is to reduce manual record-keeping and make everyday library operations easier to manage.

## Key Features

- **Book Management:** Add and manage book records.
- **Member Management:** Maintain library member information.
- **Librarian Management:** Manage librarian-related records.
- **Book Search:** Search and find books within the library system.
- **Borrowing Management:** Maintain book borrowing records.
- **Barcode Integration:** Support barcode-based book identification.
- **Book Printing:** Includes book printing-related functionality.
- **Library Administration:** Manage important library operations through the application.

## Technologies Used

- **Backend:** PHP
- **Database:** MySQL (based on the included SQL resources)
- **Frontend:** HTML, CSS, JavaScript
- **Database Management:** phpMyAdmin
- **Local Development Environment:** XAMPP
- **Additional Components:** Barcode-related resources and supporting libraries

## Project Structure

```text
library-management-system-barcode/
│
├── BCG/
├── css/
├── database-sql-file/
├── fonts/
├── images/
├── include/
├── js/
├── screenshots/
├── upload/
├── vendor/
│
├── about_us.php
├── add_book.php
├── add_librarian.php
├── add_member.php
├── admin.php
├── book.php
├── book_print.php
├── book_search.php
├── borrow.php
│
└── README.md
```

*Note: This is a representative structure based on the project directory. Additional PHP files and modules are included in the complete project.*

## Getting Started

Follow these instructions to set up and run the project locally.

### Prerequisites

Make sure you have installed:

- XAMPP
- PHP
- MySQL
- A modern web browser

### 1. Clone the Repository

```bash
git clone https://github.com/shivamyelnare/library-management-system-barcode.git
```

### 2. Move the Project

Extract or copy the project folder into your XAMPP `htdocs` directory.

### 3. Start XAMPP

Open the XAMPP Control Panel and start:

- Apache
- MySQL

### 4. Configure the Database

1. Open phpMyAdmin.
2. Create a new database.
3. Locate the SQL file inside the `database-sql-file` folder.
4. Import the SQL file into the database.
5. Update the database connection settings in the appropriate PHP configuration file.

### 5. Run the Application

Open your browser and navigate to:

```text
http://localhost/library-management-system-barcode/
```

Make sure the database configuration matches your local environment.

## Screenshots

Application screenshots can be found in the `screenshots/` directory.

## Learning Outcomes

Working on this project provided practical exposure to:

- Developing dynamic web applications using PHP.
- Working with relational databases and MySQL.
- Implementing CRUD operations.
- Organizing book and member records.
- Understanding barcode-based identification workflows.
- Integrating frontend and backend components.
- Managing a complete web-based application.

## Future Enhancements

- Improve the user interface and mobile responsiveness.
- Add advanced book search and filtering.
- Enhance borrowing and return tracking.
- Introduce detailed library activity reports.
- Strengthen authentication and application security.
- Improve barcode scanning and inventory management.

## Author

**Shivam Yelnare**

B.Tech – Computer Science and Engineering

GitHub: [@shivamyelnare](https://github.com/shivamyelnare)

---

*Developed as part of my practical learning journey in web development and database management.*
