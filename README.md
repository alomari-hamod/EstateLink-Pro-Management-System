<<<<<<< HEAD
# 🏢 EstateLink Pro: Real Estate & Property Management System

An enterprise-grade desktop application designed for real estate agencies to streamline property lifecycles, customer interactions, and employee workflows. Built with **Java (JavaFX)** and powered by a relational **PostgreSQL** database, this system provides full administrative control over real estate operations.

---

## 📅 Project Metadata & Timeline
* **Development Date:** February 5, 2025
* **Published to GitHub:** July 11, 2026
* **Developed by:** Mohammad Al-Omari
* **Architecture:** MVC (Model-View-Controller) pattern with decoupled GUI layers
* **Interface Design:** Formulated via Scene Builder (FXML)

---

## 🚀 Key Technical Features

* **Full CRUD Automation:** Seamless dynamic querying (`Create, Read, Update, Delete`) across multiple relational tables including Buyers, Sellers, Tenants, Properties, and Employees.
* **Relational Database Integrity:** Backend built on **pgAdmin / PostgreSQL** to manage complex foreign-key relationships (e.g., binding properties to specific owners and filtering active agents).
* **Enterprise Reporting Engine:** Integrated with **Jasper Reports**. The administrator/owner can trigger automated, professional data summaries and visual invoices instantly.
* **Role-Based Views:** Tailored dashboard layouts for managing different actors in the real estate ecosystem.

---

## 🖼️ System Dashboards & GUI Showcase (In Order)

Here is a visual breakdown of the application interfaces and workflows, showcasing the interactive design and components layout:

### 1️⃣ Authentication Gate (Login Panel)
![Login Page](screenshots/loginPage.png)
*Secure Login interface partitioning access protocols and credentials verification.*

### 2️⃣ Owner Management Dashboard
![Owner Page](screenshots/ownerPage.png)
*Allows database modification of corporate/private property owners with a dedicated hook to **Jasper Reports** (`Save to Reports`).*

### 3️⃣ Main Customer Registry
![Customer Page](screenshots/customerPage.png)
*The central tracking table for handling general customer contact matrices and general states.*

### 4️⃣ Buyer Requirements Matrix
![Buyer Page](screenshots/buyerPage.png)
*Dedicated view managing workflows for registered buyers tracking budgets, specific criteria, and choices.*

### 5️⃣ Tenant Management & Contracts
![Tenant Page](screenshots/tenantPage.png)
*Tracks passive rental workflows, checking monthly income states, active contracts, and communication data.*

### 6️⃣ Property Directory & Listings
![Property Page](screenshots/propertyPage.png)
*Tracks listing logistics including pricing metrics, operational spatial square-footage, availability status, and owner assignments.*

### 7️⃣ Human Resources (HR) & Employee Tracker
![Employee Page](screenshots/employeePage.png)
*Internal employee tracker monitoring active staff, dynamic compensation charts, job roles, and structural oversight.*

### 8️⃣ Seller Portfolio & Listings Registry
![Seller Page](screenshots/sellerPage.png)
*Dedicated board to log property sellers, ensuring proper record management for supply chain inventory.*

---

## 🛠️ Tech Stack & Dependencies

* **Frontend UI:** JavaFX & Scene Builder (FXML)
* **Backend Runtime:** Java (JDK)
* **Database Engine:** PostgreSQL (Managed via pgAdmin)
* **Reporting Toolkit:** Jasper Reports Library
* **IDE:** Apache NetBeans

---

## 📂 Repository Blueprint

```text
├── src/
│   ├── controller/         # Database connection helpers & event action-handlers
│   ├── model/              # Data encapsulation objects (Property, Client, Employee)
│   └── view/               # FXML files (Scene Builder structures)
├── reports/                # Jasper (.jrxml) report styling templates
├── screenshots/            # Contains all sorted interface images (.jpg)
└── README.md
=======
# EstateLink-Pro-Management-System
>>>>>>> b88b400a42851772bca0990118f6abc451480461
