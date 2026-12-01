<h1 align="center">🌐 GlobalTrade - Supply Chain Management</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Java_17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 17" />
  <img src="https://img.shields.io/badge/Jakarta_EE_10-005C9E?style=for-the-badge&logo=eclipse-ee4j&logoColor=white" alt="Jakarta EE" />
  <img src="https://img.shields.io/badge/Hibernate_6-59666C?style=for-the-badge&logo=Hibernate&logoColor=white" alt="Hibernate" />
  <img src="https://img.shields.io/badge/MySQL-00000F?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/DaisyUI-5A0EF8?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="DaisyUI" />
</p>

<p align="center">
  <strong>GlobalTrade</strong> is a Jakarta EE-based enterprise supply-chain management system for comprehensive logistics. It features role-specific dashboards, container-managed transaction processing, automated EJB scheduling, and Hibernate-based relational persistence.
</p>

---

## 📖 Overview

**GlobalTrade** is a robust, request-driven web application designed to coordinate complex supply-chain operations. It manages customers, vendors, carriers, warehouses, inventory, orders, shipments, and customs operations.

The system provides role-specific dashboards and workflows tailored for Logistics Coordinators, Customs Agents, Warehouse Managers, Vendor Representatives, and Customers. (Note: Role enforcement is currently handled at the HTTP request level via Servlet Filters, while EJB methods are largely `@PermitAll`).

## 🔄 Core Workflow

The system connects multiple distinct roles into a single, cohesive supply chain pipeline:

<p align="center">
  <img src="assets/workflow-diagram.png" width="800" alt="Supply Chain Workflow">
</p>

1. **Customer:** Submits orders.
2. **Logistics Coordinator:** Reviews orders, assigns vendors, and manually plans routes.
3. **Vendor & Warehouse:** Vendors prepare goods; Warehouse Managers manage inventory and package shipments.
4. **Customs Agent:** Reviews and approves required customs documents before goods leave the warehouse.
5. **Carrier:** Picks up the approved shipment and delivers it to the customer.

## 🧠 Engineering Highlights

This project implements several enterprise Java patterns and technical solutions:

- **Transaction Management:** Container-Managed Transactions (CMT) using `@TransactionAttribute`. The EJB services (`ShipmentService`, `CustomerOrderService`) manage transaction boundaries. `REQUIRED` allows related service operations to participate in a shared transaction, while `REQUIRES_NEW` supports independent operations.
- **Scheduled Processing:** EJB `@Schedule` timers handle automated monitoring:
  - Every 5 mins: Low-inventory reorder alerts.
  - Every 10 mins: Customs documents pending over 12/24 hours.
  - Every 15 mins: Delayed shipments and pending shipments overdue by 2 hours.
  - Daily at 23:59: Vendor ratings below 3.0 generate alerts.
- **Audit Logging:** A custom CDI interceptor binding (`@AuditLogged`) intercepts successful CREATE, UPDATE, DELETE, TIMER, LOGIN, and LOGOUT service operations. *(Note: Some direct DAO operations, such as admin approval, may bypass this interceptor).*
- **Vendor Evaluation:** Vendor ratings are calculated dynamically using a SQL `AVG()` aggregation of manual 0.0–5.0 scores, rounded to two decimal places.
- **Role-Based Authorization:** HTTP request access is enforced through custom `AuthenticationFilter` and `AuthorizationFilter` Servlet filters with explicit path-to-role mappings. EJB method-level authorization (`@RolesAllowed`) is identified as a future improvement.
- **Admin Approval Workflow:** Customs agents register with a `PENDING_APPROVAL` status. Logistics Coordinators can approve them to `ACTIVE` or reject them to `DISABLED` via direct DAO operations.

## ✨ Key Features

- **🔐 Security & Auth:** Custom form-based login with `HttpSession` management, and Servlet Filter authorization.
- **📦 Order & Shipment Management:** Customer order processing, shipment tracking, assignment, and status history.
- **🏢 Vendor & Carrier Hub:** Vendor performance evaluations, carrier management, and manual route planning.
- **🛂 Customs Operations:** Document submission (Pending → Submitted → Approved/Rejected) and review workflows.
- **📊 Dashboards & Monitoring:** Role-specific dashboards and automated EJB timer alerts.
- **📝 System Logging:** Audit trails via CDI interceptors, exception logging, and system-timer records.

## 🛠️ Technology Stack

| Category | Technologies |
| :--- | :--- |
| **Backend** | Java 17, Jakarta EE 10, EJB 4.0 (CMT), Hibernate ORM 6.5, JPA 3.1 |
| **Frontend** | JSP, HTML, CSS, JS, Tailwind CSS 3.4, DaisyUI |
| **Database** | MySQL Server 8.0 / MySQL Connector/J 9.3.0 |
| **Testing** | JUnit 5.10, Mockito 5.11, Arquillian 1.8 (GlassFish Remote Adapter 2.2.1) |
| **Build Tools** | Maven (configured to download Node.js 22 / npm 10 via `frontend-maven-plugin` for the Tailwind CSS build) |

## 📸 System Showcase

| Secure Login | Role-Based Dashboard |
| :---: | :---: |
| <img src="assets/login-page.png" alt="Login Screen"> | <img src="assets/dashboard.png" alt="Dashboard"> |

| Shipment Management | Vendor Performance Tracking |
| :---: | :---: |
| <img src="assets/shipment-page.png" alt="Shipments"> | <img src="assets/vendor-performance-evaluation-page.png" alt="Vendor Performance"> |

## 🗄️ Database Schema

The system utilizes a highly relational MySQL schema managed by Hibernate/JPA. Key entity relationships include:

- **Users & Roles:** `users`, `roles`, `employees`, `customers`
- **Supply Chain Core:** `shipments`, `shipment_items`, `shipment_status_history`, `route_plans`, `carriers`
- **Inventory & Warehousing:** `warehouses`, `inventory_items`
- **Orders:** `customer_orders` (Many-to-One to Customer), `order_items` (Many-to-One to Order), `shipment_orders`
- **Vendor Management:** `vendors`, `vendor_performance_evaluations` (Many-to-One to Vendor)
- **Customs:** `customs_documents`
- **System Monitoring:** `audit_logs`, `exception_logs`, `alerts`, `system_timers`

**Entity-Relationship Diagram:**
<p align="center">
  <img src="assets/er-diagram.png" width="800" alt="ER Diagram">
</p>

## 🏗️ System Architecture

The application follows a traditional, robust **Enterprise Server-Side Architecture**:

1. **Client Layer:** UI rendered via JSP/JSTL templates, styled with Tailwind CSS and DaisyUI.
2. **Controller Layer (Jakarta Servlets):** Handles HTTP form requests via `@WebServlet` endpoints and routes them. Security is enforced via `AuthenticationFilter` and `AuthorizationFilter`.
3. **Business Logic Layer (EJB):** Requests are delegated through local service interfaces to stateless session beans (e.g., `ShipmentService`, `CustomerOrderService`). Transactions are managed by the container (CMT).
4. **Data Access Layer (JPA/Hibernate):** DAO components handle persistence operations and object-relational mapping. Database operations participate in JTA transactions managed through container-managed EJB transaction boundaries.
5. **Database Layer:** Relational MySQL database interacting via the `jdbc/SupplyChainDB` datasource.

## ⚙️ Setup & Installation

### Prerequisites
- **JDK 17**
- **Apache Maven**
- **GlassFish Server 7** (Tested with GlassFish 7)
- **MySQL Server 8.0**

### 1. Database Setup
1. Create a MySQL database (e.g., `globaltrade`).
2. Execute the SQL scripts located in the `database/` folder of the repository to generate the schema and seed data.

### 2. GlassFish Configuration
1. Start your GlassFish server.
2. Open the GlassFish Admin Console.
3. Create a JDBC Connection Pool and a JDBC Resource named `jdbc/SupplyChainDB`.
4. Set the database credentials in the pool properties.

### 3. Build & Deploy
1. Clone the repository.
2. Run `mvn clean install` from the project root.
3. Deploy the generated `.war` file (located in `target/`) to GlassFish.

### 4. Initial Configuration
Upon first launch, an initial Admin account is seeded in the database. Check the seed SQL script for the default credentials.

> ⚠️ **Security Warning:** The default admin credentials are for local development only. If deploying to a public server, immediately change the default password.

## 🧪 Testing

The project includes unit and integration tests:
- **JUnit & Mockito:** Used for unit testing business logic and mocking dependencies.
- **Arquillian (Remote Adapter):** Used for integration testing, deploying to a remote GlassFish container to verify EJB behavior and database transactions. 

## 🚀 Known Limitations & Future Enhancements

*(Note: These are identified improvements to transition the project to a production-ready enterprise standard).*
- [ ] **Security:** Replace the current unsalted SHA-256 password hashing implementation with a dedicated password-hashing algorithm such as Argon2id or BCrypt.
- [ ] **Security:** Implement `@RolesAllowed` EJB method-level security. Currently, most EJB methods are `@PermitAll`, meaning authorization is only enforced at the HTTP filter level.
- [ ] **Build:** Fix the Tailwind Maven configuration. The `package.json` is located in `globaltrade-web/`, but the `frontend-maven-plugin` working directory points to `globaltrade-web/src/main/webapp/`, which may prevent the CSS build from running automatically.
- [ ] **Audit:** Extend `@AuditLogged` coverage to DAO-level operations (like admin approvals) that currently bypass the interceptor.
- [ ] **Architecture:** Migrate to a RESTful API (JAX-RS) to decouple the frontend and backend.
- [ ] **Workflow:** Automate shipment status changes upon Customs document approval.
- [ ] **Features:** Implement algorithm-based route optimization (currently requires manual distance and route text input).

## 👨‍💻 Author

**Himansu Nethsara Ranasinghe**
- 🎓 BSc (Hons) Software Engineering Undergraduate (JIAT / BCU)
- 🔗 [LinkedIn](https://www.linkedin.com/in/himansu-nethsara/)
- 🐙 [GitHub](https://github.com/HimansuNethsara)