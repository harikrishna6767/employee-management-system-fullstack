# Full-Stack Employee Management System

This is a complete full-stack web application built to manage employee data. It features a modern, responsive frontend built with **React** and a robust backend API powered by **Spring Boot**.


*(Recommendation: Replace the link above with a real screenshot of your running application. You can upload an image to a site like Imgur to get a URL.)*

---

## 🌟 Features

- **Full CRUD Functionality:** Create, Read, Update, and Delete employee records through a clean user interface.
- **RESTful API Backend:** A well-structured backend API handles all business logic and data persistence.
- **Dynamic Frontend:** A single-page application (SPA) built with React provides a fast and interactive user experience.
- **Separation of Concerns:** A clearly defined layered architecture in the backend and component-based structure in the frontend.

---

## 💻 Technology Stack

| Area      | Technologies Used                                               |
|-----------|-----------------------------------------------------------------|
| **Backend** | Java 17, Spring Boot, Spring Data JPA, Hibernate, REST APIs, Maven |
| **Frontend**| React, JavaScript (ES6+), HTML5, CSS3, Vite, Axios              |
| **Database**| MySQL                                                           |
| **Tools**   | Git, GitHub, Postman, Eclipse/IntelliJ, VS Code                 |

---

## 🚀 Getting Started

To run this project locally, you will need to set up and run both the backend and frontend servers.

### Prerequisites

- Java JDK 17 or later
- Apache Maven
- Node.js and npm (Node Package Manager)
- MySQL Server

---

### 🛠️ Backend Setup

1.  **Clone the Repository**
    ```bash
    git clone https://github.com/harikrishna6767/employee-management-system-fullstack.git
    cd employee-management-system-fullstack
    ```

2.  **Create MySQL Database**
    - Log in to your MySQL server and run the following command to create the necessary database:
    ```sql
    CREATE DATABASE ems;
    ```

3.  **Configure Database Connection**
    - Navigate to `Backend/ems-backend/src/main/resources/application.properties`.
    - Update the `spring.datasource.password` property with your personal MySQL root password.
    ```properties
    spring.datasource.password=your_mysql_password
    ```

4.  **Run the Backend Server**
    - Open the `Backend/ems-backend` project in your favorite Java IDE (e.g., Eclipse, IntelliJ).
    - Locate and run the `EmsBackendApplication.java` file.
    - The backend server will start and be available on `http://localhost:8080`.

---

### 🌐 Frontend Setup

1.  **Navigate to the Frontend Directory**
    - Open a **new terminal window** and navigate to the frontend project folder:
    ```bash
    cd Frontend/ems-frontend
    ```

2.  **Install Dependencies**
    - Run this command to install all the required JavaScript packages. This only needs to be done once.
    ```bash
    npm install
    ```

3.  **Start the Frontend Server**
    - Run the following command to start the frontend development server:
    ```bash
    npm run dev
    ```

4.  **Access the Application**
    - Open your web browser and navigate to the URL provided in the terminal (usually `http://localhost:3000` or `http://localhost:5173`).

---

## 📝 API Endpoints

The backend provides the following REST API endpoints under the base path `/api/employees`.

| HTTP Method | Endpoint              | Description                    |
|-------------|-----------------------|--------------------------------|
| `GET`       | `/api/employees`      | Get a list of all employees    |
| `POST`      | `/api/employees`      | Create a new employee          |
| `GET`       | `/api/employees/{id}` | Get a single employee by ID    |
| `PUT`       | `/api/employees/{id}` | Update an existing employee    |
| `DELETE`    | `/api/employees/{id}` | Delete an employee by ID       |