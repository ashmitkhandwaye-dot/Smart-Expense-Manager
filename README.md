
# 💰 Smart Expense Tracker

A full-stack web application designed to help users manage their personal finances, track income and expenses, monitor monthly budgets, and analyze spending habits through interactive charts and reports.

## 🚀 About The Project

Smart Expense Tracker is a personal finance management application that allows users to keep track of their daily transactions and understand their spending patterns.

The application provides an interactive dashboard where users can view their total balance, income, expenses, monthly spending statistics, and category-wise expense breakdowns.

It also includes budget management, budget alerts, and financial report exports to make money management easier and more efficient.

## ✨ Features

- 🔐 **User Authentication**
  - User registration and login.
  - Secure password hashing.
  - Personal user accounts.

- 💸 **Income & Expense Management**
  - Add income and expense transactions.
  - Edit and delete transactions.
  - Categorize transactions.
  - View transaction history.

- 📊 **Interactive Dashboard**
  - Total balance overview.
  - Monthly income and expenses.
  - Interactive spending charts.
  - Category-wise expense analysis.

- 🎯 **Budget Management**
  - Set monthly spending limits.
  - Track budget usage.
  - Receive budget alerts.
  - Monitor category-wise budgets.

- 🔍 **Search & Filter**
  - Filter transactions by category.
  - Search transaction descriptions.
  - Filter by date and transaction type.

- 📄 **Report Generation**
  - Export reports in PDF format.
  - Download transactions as CSV.
  - View monthly financial summaries.

## 🛠️ Tech Stack

### Frontend
- React.js
- HTML5
- CSS3
- JavaScript
- Tailwind CSS
- Chart.js

### Backend
- Node.js
- Express.js

### Database
- MongoDB

### Tools
- Git & GitHub
- VS Code
- Postman

## 📁 Project Structure

```text
smart-expense-tracker/
│
├── frontend/
│   ├── public/
│   └── src/
│       ├── components/
│       │   ├── Navbar.jsx
│       │   ├── Sidebar.jsx
│       │   ├── Dashboard.jsx
│       │   ├── ExpenseForm.jsx
│       │   └── Charts.jsx
│       │
│       ├── pages/
│       │   ├── Login.jsx
│       │   ├── Register.jsx
│       │   ├── Home.jsx
│       │   └── Reports.jsx
│       │
│       ├── services/
│       ├── App.jsx
│       └── main.jsx
│
├── backend/
│   ├── models/
│   │   ├── User.js
│   │   ├── Transaction.js
│   │   └── Budget.js
│   │
│   ├── routes/
│   ├── controllers/
│   ├── middleware/
│   └── server.js
│
├── .gitignore
└── README.md
```

## ⚙️ Installation & Setup

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/smart-expense-tracker.git
```

### 2. Navigate to the Project

```bash
cd smart-expense-tracker
```

### 3. Install Frontend Dependencies

```bash
cd frontend
npm install
```

### 4. Install Backend Dependencies

Open another terminal:

```bash
cd backend
npm install
```

### 5. Configure Environment Variables

Create a `.env` file inside the backend folder.

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

Never upload your actual `.env` file or secrets to GitHub.

### 6. Start the Backend Server

```bash
cd backend
npm run dev
```

### 7. Start the Frontend

```bash
cd frontend
npm run dev
```

Open the local URL displayed by Vite in your browser.

## 📊 Dashboard Modules

| Module | Description |
|---|---|
| Dashboard | Displays financial overview |
| Transactions | Manages income and expenses |
| Analytics | Displays spending charts |
| Budget | Manages monthly budgets |
| Reports | Generates PDF and CSV reports |
| Authentication | Manages user accounts |

## 🗄️ Database Collections

### Users
- username
- email
- passwordHash

### Transactions
- userId
- amount
- type
- category
- description
- paymentMethod
- date

### Budgets
- userId
- category
- monthlyLimit
- month
- year

## 📸 Screenshots

Add your project screenshots here after completing the application.

Example:

```markdown
![Dashboard](screenshots/dashboard.png)

![Transactions](screenshots/transactions.png)

![Analytics](screenshots/analytics.png)
```

## 🔮 Future Enhancements

- 🤖 AI-powered expense categorization.
- 📱 Mobile responsive interface.
- 📧 Email notifications for budget alerts.
- 📈 Spending predictions using machine learning.
- 🌍 Multi-currency support.
- ☁️ Cloud deployment.
- 📅 Recurring transaction management.

## 🎯 Project Objectives

- Understand full-stack web development.
- Learn REST API development.
- Practice database management using MongoDB.
- Implement authentication and authorization.
- Work with data visualization libraries.
- Gain experience building a real-world financial application.

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a new branch.
3. Make your changes.
4. Commit your changes.
5. Submit a pull request.

## 👨‍💻 Author

**Your Name**

- GitHub: https://github.com/YOUR_USERNAME

## 📜 License

This project is licensed under the MIT License.

---

⭐ If you find this project useful, consider giving it a star!
