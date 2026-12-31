# Subscription & Renewal Management System

## 📌 Project Overview

The **Subscription & Renewal Management System** is a web-based application developed to simplify subscription tracking and renewal management.

The application allows users to manage their subscriptions, monitor upcoming renewal dates, track expired subscriptions, and analyze subscription expenses through a centralized dashboard.

It provides essential subscription management functionalities, including adding, viewing, updating, and deleting subscription records.

## 🎯 Project Objectives

- Manage multiple subscriptions in one place.
- Track subscription renewal and expiration dates.
- Identify active, expiring soon, and expired subscriptions.
- Monitor monthly and yearly subscription expenses.
- Maintain subscription renewal history.
- Provide an organized dashboard for subscription management.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Java | Application development |
| Java Servlets | Request and response handling |
| JSP | Dynamic web pages |
| JDBC | Database connectivity |
| MySQL | Database management |
| HTML5 | Webpage structure |
| CSS3 | Styling and responsive design |
| JavaScript | Client-side validation and interactions |
| Apache Tomcat | Web application server |
| Eclipse IDE | Development environment |

## 🚀 Key Features

### 1. Dashboard
- Display total subscriptions.
- Display active and expired subscriptions.
- Track upcoming renewals.
- View subscription expenses.
- Display recent subscription activities.

### 2. Subscription Management
- Add new subscriptions.
- View all subscription records.
- View individual subscription details.
- Update subscription information.
- Delete subscriptions with confirmation.

### 3. Renewal Management
- Track upcoming renewal dates.
- Identify subscriptions expiring soon.
- Display expired subscriptions.
- Calculate remaining days until renewal.
- Maintain renewal history.

### 4. Search and Filtering
- Search subscriptions by name.
- Search by provider name.
- Filter subscriptions by category.
- Filter by subscription status.
- Sort subscriptions by renewal date and amount.

### 5. Reports and Analytics
- Calculate monthly subscription expenses.
- Calculate yearly subscription expenses.
- Generate category-wise expense summaries.
- Display active versus expired subscription statistics.

### 6. User Authentication
- User registration and login.
- Session-based authentication.
- User-specific subscription management.
- Logout functionality.

## 🏗️ Application Architecture

This project follows **MVC (Model-View-Controller) architecture** with the DAO design pattern.

```text
User / Web Browser
       |
       v
    JSP Pages
       |
       v
  Servlet Controller
       |
       v
   Service Layer
       |
       v
     DAO Layer
       |
       v
  JDBC Connection
       |
       v
   MySQL Database
```

### Architecture Components

- **Model:** Represents application data using Java classes.
- **View:** Displays information using JSP, HTML, CSS, and JavaScript.
- **Controller:** Handles HTTP requests using Java Servlets.
- **Service:** Contains business logic and validation.
- **DAO:** Performs database operations using JDBC.
- **Database:** Stores user, subscription, and renewal history information.

## 🗄️ Database Design

Database Name: `subscription_management`

The application uses the following relational tables:

| Table | Description |
|---|---|
| users | Stores user account information |
| subscriptions | Stores subscription details |
| renewal_history | Maintains subscription renewal records |

### Relationships

- One user can have multiple subscriptions.
- One subscription can have multiple renewal history records.

## 📂 Project Structure

```text
SubscriptionRenewalManagement/
│
├── src/main/java/
│   └── com.subscription/
│       ├── model/
│       ├── dao/
│       ├── service/
│       ├── controller/
│       └── util/
│
├── src/main/webapp/
│   ├── css/
│   ├── js/
│   ├── images/
│   ├── WEB-INF/
│   │   └── web.xml
│   ├── login.jsp
│   ├── dashboard.jsp
│   ├── subscriptions.jsp
│   ├── add-subscription.jsp
│   └── edit-subscription.jsp
│
└── README.md
```

## ⚙️ Installation and Setup

### Prerequisites

Make sure the following software is installed:

- JDK
- Eclipse IDE for Enterprise Java and Web Developers
- Apache Tomcat
- MySQL Server
- MySQL Connector/J

### Step 1: Clone the Repository

```bash
git clone https://github.com/phanikumar43/Subscription-Management-System.git
```

### Step 2: Create the Database

Open MySQL Workbench and execute the database creation script.

```sql
CREATE DATABASE subscription_management;
```

Create the required tables and insert sample records using the project's SQL script.

### Step 3: Configure Database Connectivity

Configure the MySQL connection details in the application's database configuration.

Update the following properties according to your local MySQL setup:

```properties
DB_URL=jdbc:mysql://localhost:3306/subscription_management
DB_USERNAME=your_username
DB_PASSWORD=your_password
```

Do not commit actual database passwords to GitHub.

### Step 4: Configure Apache Tomcat

1. Open Eclipse IDE.
2. Import the project as a Dynamic Web Project.
3. Configure Apache Tomcat.
4. Add the MySQL Connector/J library.
5. Configure the project build path.

### Step 5: Run the Application

1. Right-click the project.
2. Select Run As.
3. Select Run on Server.
4. Choose Apache Tomcat.
5. Open the application in your browser.

## 📋 Business Rules

- Subscription IDs are automatically generated.
- Subscription amounts must be greater than zero.
- Renewal dates cannot be earlier than start dates.
- Remaining renewal days are calculated automatically.
- Expired subscriptions are identified based on renewal dates.
- Renewal history is maintained whenever a subscription is renewed.
- Users can access only their own subscription records.

## 🔐 Security Features

- JDBC PreparedStatement to prevent SQL injection.
- Server-side input validation.
- Session-based authentication.
- Protected application pages.
- Secure password hashing.
- Centralized database configuration.

## 🎓 Learning Outcomes

Through this project, I aim to gain practical experience in:

- Java Web Application Development.
- Servlet-based MVC Architecture.
- JDBC Database Connectivity.
- MySQL Database Design.
- DAO Design Pattern.
- JSP Integration.
- CRUD Operations.
- Session Management.
- Java Business Logic Implementation.
- Frontend and Backend Integration.

## 👨‍💻 Developer

**Phani Kumar**

Java Full Stack Developer Trainee

GitHub: [phanikumar43](https://github.com/phanikumar43)

---

## 📄 License

This project is developed for educational and learning purposes.
