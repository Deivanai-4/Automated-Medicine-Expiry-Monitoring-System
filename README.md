# MediTrack — Automated Medicine Expiry Monitoring System

**MediTrack** is a full-stack web application built with **Python (Flask)** and **MySQL** to help pharmacies and healthcare facilities monitor medicine inventory, track expiry dates, receive automated low-stock/expiry alerts, log sales, and analyze stock demand trends.

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [System Architecture](#system-architecture)
- [Project Workflow](#project-workflow)
- [Database Schema](#database-schema)
- [Application Routes](#application-routes)
- [Project Structure](#project-structure)
- [Setup & Installation](#setup--installation)

---

## Features

- **User Authentication**: Session-based login, user registration, password reset, and logout.
- **Real-Time Dashboard**: Summary cards displaying total medicines, medicines expiring soon, and expired/urgent stock counts.
- **Automated Expiry Classification**:
  - **Expired**: Past expiry date (`days_left < 0`)
  - **Urgent**: Expiring within 15 days (`0 <= days_left <= 15`)
  - **Expiring Soon**: Expiring within 16–30 days (`16 <= days_left <= 30`)
  - **Safe**: More than 30 days remaining (`days_left > 30`)
- **Automated Notification Center**: Alerts for expired medicines, urgent expiring stock, and low stock (`quantity <= 5`).
- **Medicine Inventory CRUD**: Add, view, update, and delete medicine batches with entry dates, expiry dates, and quantities.
- **Expired & Urgent Stock View**: Dedicated view isolating medicines requiring immediate disposal or clearance.
- **Sales Management**: Log medicine sales records, filter sales history by date, and clear sales logs.
- **Stock Demand Prediction**: Aggregates sales data to classify medicines into **Fast Moving** (`>= 50` units), **Moderate Moving** (`>= 20` units), and **Slow Moving** (`< 20` units), with interactive **Chart.js** visualizations for overall demand and per-medicine daily sales trends.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Backend** | Python 3.11, Flask (Jinja2, Sessions, Routing) |
| **Database** | MySQL (`mysql-connector-python`) |
| **Frontend** | HTML5, CSS3 (Custom CSS, Responsive Design), JavaScript |
| **Data Visualization** | Chart.js (via CDN) |
| **Icons & Typography** | Font Awesome 6.5.0, Google Fonts (`Inter`) |

---

## System Architecture

```mermaid
flowchart TD
    Client["Client Browser (HTML5 / CSS3 / JS / Chart.js)"]
    
    subgraph FlaskApp["Flask Application (app.py)"]
        Auth["Auth Module (login, register, forgot, logout)"]
        Dash["Dashboard & Alerts (dashboard, notifications, get_expiry_status)"]
        Inv["Inventory Manager (add, update, delete, all_medicines, expired)"]
        Sales["Sales & Prediction Engine (sales, save-sales, clear-sales, prediction)"]
    end

    subgraph MySQLDB["MySQL Database (medical_expiry)"]
        UsersTbl[("users")]
        MedTbl[("medicines")]
        SalesTbl[("sales_medicine")]
    end

    Client <-->|"HTTP Requests / Jinja2 Templates"| FlaskApp
    Auth <-->|"Read / Write"| UsersTbl
    Dash <-->|"Query Stock & Dates"| MedTbl
    Inv <-->|"CRUD Operations"| MedTbl
    Sales <-->|"Log & Aggregate Sales"| SalesTbl
```

---

## Project Workflow

```mermaid
flowchart LR
    A["User Login / Register"] --> B["Dashboard Overview"]
    B --> C["Add / Update Medicine Inventory"]
    C --> D["Automated Expiry & Stock Check"]
    D -->|"Expired / <= 15 Days / Qty <= 5"| E["Notification Alerts & Expired Page"]
    D -->|"Safe / Monitored"| F["All Medicines Inventory"]
    F --> G["Record Daily Sales"]
    G --> H["Stock Demand Prediction (Chart.js)"]
    H -->|"Fast / Moderate / Slow Moving"| C
```

1. **Authentication**: Users sign in via `/` (or create an account at `/register` / reset password at `/forgot`). Authenticated sessions are stored in Flask `session['user']`.
2. **Inventory Entry**: Staff add medicine batches (`medicine_name`, `batch_no`, `entry_date`, `expiry_date`, `quantity`) via `/add`.
3. **Expiry & Stock Evaluation**: `get_expiry_status()` calculates `days_left` against `date.today()` and assigns status (`Expired`, `Urgent`, `Expiring Soon`, or `Safe`). `get_notifications()` flags expired, urgent, and low-stock (`<= 5`) items.
4. **Monitoring & Action**: Users review counts on `/dashboard`, inspect alerts on `/notifications`, manage records on `/all_medicines`, and isolate critical items on `/expired`.
5. **Sales & Demand Analysis**: Sales are recorded on `/sales` (`/save-sales`). `/prediction` aggregates `sales_medicine` quantities to categorize stock velocity and render interactive charts.

---

## Database Schema

Database name: `medical_expiry`

- **`users`**: Stores user credentials (`username`, `password`).
- **`medicines`**: Stores inventory batches (`id`, `medicine_name`, `batch_no`, `entry_date`, `expiry_date`, `quantity`).
- **`sales_medicine`**: Stores sales transactions (`id`, `medicine_name`, `batch_no`, `expiry_date` [used as sales date], `quantity`, `status`).

---

## Application Routes

| Route | Methods | Description |
| :--- | :--- | :--- |
| `/` | `GET`, `POST` | User login page and authentication |
| `/register` | `GET`, `POST` | New user registration |
| `/forgot` | `GET`, `POST` | Password reset |
| `/logout` | `GET` | Clear session and redirect to login |
| `/dashboard` | `GET` | Main metrics dashboard and alert summary |
| `/notifications` | `GET` | View expiry and low-stock alerts |
| `/add` | `GET`, `POST` | Add new medicine and view current list |
| `/update-medicine` | `POST` | Update an existing medicine record |
| `/delete-medicine/<int:id>` | `GET`, `POST` | Delete a medicine record by ID |
| `/all_medicines` | `GET` | View complete inventory with status badges |
| `/expired` | `GET` | View Expired and Urgent medicines |
| `/sales` | `GET` | View and filter medicine sales records |
| `/save-sales` | `POST` | Save a new sales entry |
| `/clear-sales` | `POST` | Clear all records from `sales_medicine` |
| `/prediction`, `/sales-prediction` | `GET` | Stock movement classification & Chart.js analytics |

---

## Project Structure

```text
Automated_Medicine_Expiry_Monitoring_system/
├── app.py                  # Main Flask application, routes, DB & expiry logic
├── README.md               # Project documentation
├── Database/               # Database directory
├── static/                 # Static assets
│   ├── bg.jpg
│   ├── doc.png
│   ├── logo.png
│   └── style.css
└── templates/              # Jinja2 HTML templates
    ├── add_medicine.html
    ├── all_medicines.html
    ├── dashboard.html
    ├── expired.html
    ├── forgot.html
    ├── login.html
    ├── notifications.html
    ├── prediction.html
    ├── register.html
    └── sales.html
```

---

## Setup & Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/<your-username>/Automated-Medicine-Expiry-Monitoring-System.git
   cd Automated-Medicine-Expiry-Monitoring-System
   ```

2. **Install dependencies**:
   ```bash
   pip install flask mysql-connector-python
   ```

3. **Configure MySQL Database**:
   - Ensure MySQL Server is running locally.
   - Create the `medical_expiry` database and the `users`, `medicines`, and `sales_medicine` tables.
   - Update the database credentials in `get_db_connection()` inside `app.py` if needed.

4. **Run the application**:
   ```bash
   python app.py
   ```
   Open `http://127.0.0.1:5000/` in your browser.
