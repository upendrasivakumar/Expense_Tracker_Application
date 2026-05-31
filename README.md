# 💰 Full Stack Expense Tracker Application

A modern Full Stack Expense Tracker built using:

⚡ FastAPI (Backend API)
🗄️ MySQL (Database)
🎨 Streamlit (Frontend UI)
📊 Plotly (Data Visualization)

This application helps users efficiently manage their daily expenses by allowing them to add, view, update, delete, search, filter, sort, and analyze spending through an interactive dashboard.

---

# 🚀 Features

## 🧾 Expense Management

* Add new expenses
* View all expenses
* Update existing expenses
* Delete expenses

## 🔍 Smart Features

* Search expenses by title or category
* Filter expenses by category
* Sort expenses by ID, Title, Amount, or Category

## 📊 Analytics Dashboard

* Calculate total spending
* Category-wise spending analysis
* Interactive bar chart visualization
* Pie chart distribution of expenses

---

# 🏗️ Tech Stack

| Layer             | Technology |
| ----------------- | ---------- |
| Frontend          | Streamlit  |
| Backend           | FastAPI    |
| Database          | MySQL      |
| Visualization     | Plotly     |
| API Communication | Requests   |

---

# 📁 Project Structure

```text
Full_Stack_Expense_Tracker/
│
├── backend/
│   └── main.py              # FastAPI Backend
│
├── frontend/
│   └── app.py               # Streamlit Frontend
│
├── .env                     # Environment Variables
├── requirements.txt         # Python Dependencies
└── README.md
```

---

# ⚙️ Setup Instructions

## 1️⃣ Clone the Repository

```bash
git clone https://github.com/upendrasivakumar/expense-tracker.git
cd expense-tracker
```

## 2️⃣ Create Virtual Environment

```bash
python -m venv venv
```

Activate Virtual Environment:

### Windows

```bash
venv\Scripts\activate
```

### Linux / Mac

```bash
source venv/bin/activate
```

## 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

## 4️⃣ Configure Environment Variables

Create a `.env` file inside the backend folder:

```env
db_host=your_mysql_host
db_port=3306
db_user=your_mysql_user
db_password=your_mysql_password
db_name=your_database_name
```

## 5️⃣ Run Backend Server

```bash
uvicorn main:app --reload
```

Backend URL:

```text
http://127.0.0.1:8000
```

## 6️⃣ Run Frontend Application

```bash
streamlit run app.py
```

Frontend URL:

```text
http://localhost:8501
```

---

# 🔌 API Endpoints

## ➕ Add Expense

```http
POST /add_exp
```

Request Body:

```json
{
  "t": "Food",
  "a": 250,
  "c": "Food 🍛"
}
```

---

## 📄 View Expenses

```http
GET /view_exp
```

---

## 🔍 Get Expense by ID

```http
GET /get_exp/{exp_id}
```

---

## ✏️ Update Expense

```http
PUT /update_exp/{exp_id}
```

---

## ❌ Delete Expense

```http
DELETE /delete_exp/{exp_id}
```

---

## 🔎 Search Expenses

```http
GET /search_exp/{text}
```

---

## 📊 Sort Expenses

```http
GET /sort_exp/{column}/{order}
```

Example:

```http
/sort_exp/amount/asc
```

---

## 🧾 Filter Expenses

```http
GET /filter_exp/{category}
```

---

## 📈 Analyze Spending

```http
GET /analyze_spending
```

---

# 📊 Dashboard Insights

### Total Spending

```text
₹51,449
```

### Category-wise Analysis

* Food 🍛
* Travel 🚌
* Bills 📱
* Shopping 👕
* Entertainment 🎬
* Others

Interactive visualizations help users understand spending habits and make better financial decisions.

---

# 🧠 Skills Demonstrated

This project showcases:

* REST API Development using FastAPI
* Database Operations with MySQL
* Frontend Development using Streamlit
* API Integration using Requests
* Data Visualization using Plotly
* CRUD Operations
* Backend–Frontend Integration
* Full Stack Application Development

---

# 🛠️ Future Enhancements

* User Authentication & Authorization
* Monthly Budget Tracking
* Expense Export to Excel/PDF
* Cloud Database Integration
* Mobile Responsive UI
* Expense Prediction using Machine Learning
* Category Recommendation System

---

# 👨‍💻 Developer

**Siva Kumar Madala**
B.Tech AIML | AI & Full Stack Enthusiast

GitHub: https://github.com/upendrasivakumar

LinkedIn: https://www.linkedin.com/in/madalaupendrasivakumar
