<div align="center">

# 🛒 EasyWarung

### A desktop Point of Sale (POS) application for Indonesian warung and small shops

Manage sales, products, stock, users, and reports from one Windows desktop app — built with **VB.NET (WinForms)** and **Microsoft SQL Server**.

![VB.NET](https://img.shields.io/badge/VB.NET-WinForms-512BD4?style=flat-square)
![.NET Framework](https://img.shields.io/badge/.NET%20Framework-4.8-512BD4?style=flat-square)
![SQL Server](https://img.shields.io/badge/Microsoft-SQL%20Server-CC2927?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=flat-square)

</div>

---

## 📸 Preview

| Dashboard | Login |
| :---: | :---: |
| ![EasyWarung dashboard with daily sales summary](https://github.com/user-attachments/assets/4b8c7b4a-5fc0-44c2-8efb-6c9f5c90c31f) | ![EasyWarung login screen](https://github.com/user-attachments/assets/d4d1ab8e-5c3e-41cd-a09b-7b4d0d3f1c8a) |

## ✨ Features

- **📊 Dashboard** — Daily sales summary, transaction count, and low-stock alerts at a glance.
- **🧾 Point of Sale** — Product search, shopping cart, payment selection, automatic change calculation, and receipt printing.
- **📦 Product & Category Management** — Create, update, and deactivate products and categories, including pricing and stock.
- **👥 User Management** — Admin and Cashier (*Kasir*) accounts with role-based access; passwords are stored as SHA-256 hashes.
- **🕘 Sales History** — Review past transactions, open order details, and reprint receipts.
- **📈 Reports** — Sales reports with date-range filtering and printing, powered by Microsoft ReportViewer.
- **💳 Local Payment Methods** — Cash, QRIS, Debit Card, Credit Card, GoPay, OVO, DANA, and Bank Transfer.

## 🔐 User Roles

| Capability | Admin | Cashier (Kasir) |
| :--- | :---: | :---: |
| Dashboard | ✅ | ✅ |
| Point of Sale | ✅ | ✅ |
| Sales History | ✅ | ✅ |
| Products & Categories | ✅ | ❌ |
| User Management | ✅ | ❌ |
| Reports | ✅ | ❌ |

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| Language | Visual Basic .NET |
| UI Framework | Windows Forms (.NET Framework 4.8) |
| UI Components | Bunifu UI WinForms 7.2.0 |
| Database | Microsoft SQL Server (T-SQL, stored procedures) |
| Reporting | Microsoft ReportViewer 150.1652.0 |
| Libraries | Newtonsoft.Json 13.0.3, RestSharp 110.2.0 |
| IDE | Visual Studio 2022 |

## 🗂️ Project Structure

```text
EasyWarung/
├── Database/
│   ├── DDL & DML/
│   │   └── DDL & DML.sql          # Table definitions + payment-method seed data
│   └── Stored Procedures/         # 25 scripts: CRUD per table + user login
├── EasyWarung/
│   ├── EasyWarung.sln
│   └── EasyWarung/
│       ├── Database/              # DBAccess, AppConfig.txt reader
│       ├── Model/                 # Category, Order, OrderDetail, Product, User
│       ├── Security/              # SHA-256 password hashing
│       └── View/                  # Login, Dashboard, POS, Products, Reports, …
└── README.md
```

## 🗄️ Database

The database contains **6 tables**, accessed through stored procedures:

| Table | Purpose |
| :--- | :--- |
| `Categories` | Product categories |
| `Products` | Product name, category, price, stock, active status |
| `Users` | Username, password hash, full name, role, active status |
| `Payments` | Available payment methods |
| `Orders` | Order date, cashier, payment method, total amount |
| `OrderDetails` | Line items: quantity, unit price, subtotal |

## 🚀 Getting Started

### Prerequisites

- Windows
- [Visual Studio 2022](https://visualstudio.microsoft.com/) with the **.NET Framework 4.8** targeting pack
- Microsoft SQL Server (any recent edition, e.g. Express)

### 1. Clone the repository

```bash
git clone https://github.com/AlicelieseLou/EasyWarung.git
```

### 2. Set up the database

1. Create a new database in SQL Server (for example, `EasyWarungDB`).
2. Run `Database/DDL & DML/DDL & DML.sql` against that database.
3. Run every script in `Database/Stored Procedures/`.

> **Note:** The seed data only includes payment methods — no default user account is created. Insert your first Admin user into the `Users` table before logging in (the `PasswordHash` column stores a lowercase SHA-256 hex hash).

### 3. Configure the connection

EasyWarung reads its database settings from an `AppConfig.txt` file placed **next to the executable** (e.g. in `bin/Debug/` after building). Create it with your own values:

```ini
ServerAddress=<your-server>
DBInstance=<your-instance>
DBName=<your-database>
UserDB=<your-db-username>
PassDB=<your-db-password>
```

> ⚠️ Never commit a real `AppConfig.txt` — it contains your database credentials.

### 4. Build and run

1. Open `EasyWarung/EasyWarung.sln` in Visual Studio 2022.
2. Restore NuGet packages if prompted.
3. Press **F5** to build and run.

## 📄 License

For educational / internal use.

---

<div align="center">

Built by [Wilson Leonardo](https://github.com/AlicelieseLou) for Indonesian warung and small shops 🇮🇩

</div>
