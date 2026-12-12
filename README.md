# 👥 Employee Management System

A web-based **Employee Management System** built with **Java, JSP, Servlets, JDBC, MySQL and Apache Tomcat**, following the **MVC architecture**.
It lets an administrator log in securely and manage employees and departments from a clean dashboard.

---

## 📖 What is this system?

The Employee Management System (EMS) replaces spreadsheets and paper records with a simple web application. An administrator can:

- Sign in with a protected admin account
- Add, view, search, edit and delete **employees**
- Add, view, edit and delete **departments**
- See an overview of the organisation on the **dashboard**

It was built as an **OOP university project** to demonstrate MVC, the DAO pattern, JDBC and session management.

---

## 🎬 Demo Video & 📸 Screenshots
- Check the media folder.
---

## 🚀 Features

- 🔐 Admin login and logout with session management (30 min timeout)
- 👤 Employee CRUD (Create, Read, Update, Delete)
- 🔎 Search employees by name or email
- 🏢 Department CRUD
- 📊 Dashboard overview
- ⚠️ Confirmation prompt before deleting records
- 🛡️ SQL injection protection using `PreparedStatement`
- 🗄️ MySQL database integration through JDBC

---

## 🛠️ Technologies Used

| Layer | Technology |
|---|---|
| Language | Java (JDK 17+) |
| Web | JSP & Servlets (Jakarta EE) |
| Server | Apache Tomcat 10.1 |
| Database | MySQL Server + MySQL Workbench |
| Connectivity | JDBC (MySQL Connector/J 9.4.0) |
| IDE | Eclipse IDE for Enterprise Java |

---

## 🧱 Project Architecture

**MVC (Model – View – Controller)**

- **Model:** `Employee`, `Department`, `Admin`
- **View:** JSP pages (`login.jsp`, `dashboard.jsp`, `employee-list.jsp`, ...)
- **Controller:** Servlets (`LoginServlet`, `EmployeeServlet`, `DepartmentServlet`, `LogoutServlet`)
- **Data Access:** DAO classes (`EmployeeDAO`, `DepartmentDAO`, `AdminDAO`)

### 📁 Folder Structure

```
employee-management-system/
├── media/                         # Screenshots & demo video
├── src/main/java/com/employee/
│   ├── model/                     # Employee, Department, Admin
│   ├── dao/                       # EmployeeDAO, DepartmentDAO, AdminDAO
│   ├── servlet/                   # Login, Logout, Employee, Department servlets
│   └── util/                      # DBConnectionUtil (Singleton DB connection)
├── src/main/webapp/
│   ├── WEB-INF/web.xml
│   ├── WEB-INF/lib/               # MySQL Connector/J
│   └── *.jsp                      # login, dashboard, employee & department pages
├── Employee_Management_System_Setup_Guide.pdf
└── README.md
```

---

## 🧠 OOP Concepts & Design Patterns

**OOP**
- Encapsulation: private fields with getters/setters
- Abstraction: DAO layer hides database logic
- Polymorphism: `doGet()` / `doPost()` overriding in servlets
- Inheritance: servlets extend `HttpServlet`

**Design Patterns**
- MVC
- DAO
- Singleton (database connection)

---

## ⚙️ How to Run

### 1️⃣ Prerequisites

- [JDK 17+](https://adoptium.net/)
- [Eclipse IDE for Enterprise Java](https://www.eclipse.org/downloads/)
- [Apache Tomcat 10.1.x](https://tomcat.apache.org/download-10.cgi)
- [MySQL Server](https://dev.mysql.com/downloads/mysql/) and MySQL Workbench
- [MySQL Connector/J](https://dev.mysql.com/downloads/connector/j/) (included in `WEB-INF/lib`)

### 2️⃣ Clone the repository

```bash
git clone https://github.com/dhananjayanethma/employee-management-system.git
```

### 3️⃣ Import into Eclipse

1. Open Eclipse → **File → Import → Existing Projects into Workspace**
2. Select the cloned folder → **Finish**
3. If the project shows build errors, right-click it → **Build Path → Configure Build Path → Libraries**, remove any broken `mysql-connector` entry, and add the JAR from `src/main/webapp/WEB-INF/lib/mysql-connector-j-9.4.0/`

### 4️⃣ Configure Tomcat in Eclipse

1. **Window → Preferences → Server → Runtime Environments**
2. **Add → Apache Tomcat v10.1** → browse to your Tomcat folder → **Finish**

### 5️⃣ Create the database

Open MySQL Workbench, connect to your server, open a new query tab and run the SQL script (the full script with sample data is in `Employee_Management_System_Setup_Guide.pdf`).

<details>
<summary>Click to see the core schema</summary>

```sql
CREATE DATABASE IF NOT EXISTS employee_management; 
USE employee_management; -- Table 1: Admin/User table for login 
CREATE TABLE IF NOT EXISTS admin ( 
admin_id INT PRIMARY KEY AUTO_INCREMENT, 
username VARCHAR(50) UNIQUE NOT NULL, 
password VARCHAR(255) NOT NULL, 
email VARCHAR(100) NOT NULL, 
full_name VARCHAR(100) NOT NULL, 
created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP 
); -- Table 2: Department table 
CREATE TABLE IF NOT EXISTS department ( 
dept_id INT PRIMARY KEY AUTO_INCREMENT, 
dept_name VARCHAR(100) NOT NULL, 
dept_code VARCHAR(20) UNIQUE NOT NULL, 
location VARCHAR(100), 
manager_name VARCHAR(100), 
created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP 
); 
-- Table 3: Employee table 
CREATE TABLE IF NOT EXISTS employee ( 
emp_id INT PRIMARY KEY AUTO_INCREMENT, 
first_name VARCHAR(50) NOT NULL, 
last_name VARCHAR(50) NOT NULL, 
email VARCHAR(100) UNIQUE NOT NULL, 
phone VARCHAR(20), 
dept_id INT, 
position VARCHAR(100), 
salary DECIMAL(10, 2), 
hire_date DATE, 
status VARCHAR(20) DEFAULT 'Active', 
created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP, 
FOREIGN KEY (dept_id) REFERENCES department(dept_id) ON DELETE SET NULL 
); -- Table 4: Attendance table (for additional functionality) 
CREATE TABLE IF NOT EXISTS attendance ( 
attendance_id INT PRIMARY KEY AUTO_INCREMENT, 
emp_id INT NOT NULL, 
attendance_date DATE NOT NULL, 
check_in_time TIME, 
check_out_time TIME, 
status VARCHAR(20) DEFAULT 'Present', 
created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP, 
FOREIGN KEY (emp_id) REFERENCES employee(emp_id) ON DELETE CASCADE 
); 
-- Insert sample admin user (password: admin123) 
INSERT INTO admin (username, password, email, full_name) VALUES 
('admin', 'admin123', 'admin@employee.com', 'System Administrator'); -- Insert sample departments 
INSERT INTO department (dept_name, dept_code, location, manager_name) VALUES 
('Information Technology', 'IT', 'Building A - Floor 3', 'John Smith'), 
('Human Resources', 'HR', 'Building B - Floor 1', 'Sarah Johnson'), 
('Finance', 'FIN', 'Building A - Floor 2', 'Michael Brown'), 
('Marketing', 'MKT', 'Building C - Floor 1', 'Emily Davis'), 
('Operations', 'OPS', 'Building B - Floor 2', 'David Wilson'); -- Insert sample employees 
INSERT INTO employee (first_name, last_name, email, phone, dept_id, position, salary, 
hire_date, status) VALUES 
('Alice', 'Johnson', 'alice.j@company.com', '+94771234567', 1, 'Senior Developer', 85000.00, 
'2022-01-15', 'Active'), 
('Bob', 'Williams', 'bob.w@company.com', '+94772345678', 1, 'Junior Developer', 55000.00, 
'2023-03-20', 'Active'), 
('Carol', 'Martinez', 'carol.m@company.com', '+94773456789', 2, 'HR Manager', 75000.00, 
'2021-06-10', 'Active'), 
('David', 'Garcia', 'david.g@company.com', '+94774567890', 3, 'Accountant', 65000.00, '2022-09
05', 'Active'), 
('Emma', 'Rodriguez', 'emma.r@company.com', '+94775678901', 4, 'Marketing Specialist', 
60000.00, '2023-01-12', 'Active'), 
('Frank', 'Lee', 'frank.l@company.com', '+94776789012', 5, 'Operations Manager', 80000.00, 
'2020-11-22', 'Active'); 
-- Insert sample attendance records 
INSERT INTO attendance (emp_id, attendance_date, check_in_time, check_out_time, status) 
VALUES 
(1, '2024-10-14', '08:30:00', '17:30:00', 'Present'), 
(2, '2024-10-14', '09:00:00', '18:00:00', 'Present'), 
(3, '2024-10-14', '08:45:00', '17:15:00', 'Present'), 
(4, '2024-10-14', '08:30:00', '17:30:00', 'Present'), 
(5, '2024-10-14', '09:15:00', '17:45:00', 'Present'), 
(1, '2024-10-15', '08:35:00', '17:25:00', 'Present'), 
(2, '2024-10-15', '09:05:00', '18:10:00', 'Present'); 
-- Display all data 
SELECT 'Admin Users:' as ''; 
SELECT * FROM admin; 
SELECT 'Departments:' as ''; 
SELECT * FROM department; 
SELECT 'Employees:' as ''; 
SELECT * FROM employee; 
SELECT 'Attendance Records:' as ''; 
SELECT * FROM attendance; 
```
</details>

After running it, refresh the schemas panel and confirm that `employee_management` exists.

### 6️⃣ Set your MySQL password

Open `src/main/java/com/employee/util/DBConnectionUtil.java` and update the credentials:

```java
private static final String URL = "jdbc:mysql://localhost:3306/employee_management";
private static final String USERNAME = "root";
private static final String PASSWORD = "your_mysql_password";
```

### 7️⃣ Run the project

1. Right-click the project → **Run As → Run on Server**
2. Select **Tomcat v10.1** → **Finish**
3. Open your browser at:

```
http://localhost:8080/EmployeeManagementSystem/
```

### 🔑 Default Login

| Username | Password |
|---|---|
| `admin` | `admin123` |

---

## 🗄️ Database

- Database name: `employee_management`
- Tables: `admin`, `department`, `employee`, `attendance`

> The `attendance` table is created by the script for future expansion; an attendance UI is not implemented yet.

---

## 🧩 Troubleshooting

| Problem | Fix |
|---|---|
| `MySQL JDBC Driver not found` | Add the Connector/J JAR to the build path and `WEB-INF/lib` |
| `Access denied for user 'root'` | Update the password in `DBConnectionUtil.java` |
| `404` on startup | Check the context path is `EmployeeManagementSystem` and Tomcat is 10.1 (Jakarta) |
| `Communications link failure` | Make sure the MySQL service is running on port 3306 |

---

## 🔮 Future Improvements

- Attendance tracking module
- Password hashing (e.g. BCrypt)
- Role-based access control
- Pagination and export to PDF/Excel

---

## ▶️ Also Read Employee_Management_System_Setup_Guide
