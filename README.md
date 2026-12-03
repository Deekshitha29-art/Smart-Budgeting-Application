# 💰 Smart Budgeting Application

### AI-Powered Personal Finance Management and Budget Forecasting System

## 📌 Project Overview

The **Smart Budgeting Application** is a web-based personal finance management system designed to help users track expenses, manage budgets, monitor spending habits, and make better financial decisions.

The application integrates Artificial Intelligence and data analysis techniques to provide expense categorization, budget monitoring, spending forecasts, and personalized financial recommendations through an interactive dashboard.

## 🚀 Key Features

- **User Authentication:** Secure user registration and login functionality.
- **Interactive Dashboard:** Displays income, expenses, savings, and budget summaries.
- **Expense Management:** Add, track, and manage daily expenses.
- **AI-Based Expense Classification:** Uses a DistilBERT-based NLP model to classify expense descriptions.
- **Budget Management:** Set monthly budgets and monitor spending limits.
- **Expense Forecasting:** Predicts future expenses and estimated savings using historical spending information.
- **Financial Recommendations:** Provides suggestions to improve spending habits.
- **Data Visualization:** Presents financial insights through interactive charts.
- **Profile Management:** Allows users to manage their personal information.

## 🛠️ Technologies Used

| Component | Technologies |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| UI Framework | Bootstrap 5 |
| Backend | Python, Flask |
| Database | SQLAlchemy |
| AI / NLP | DistilBERT, Hugging Face Transformers |
| Data Processing | Pandas |
| Visualization | Chart.js |
| Development Tools | VS Code, Git, GitHub |

## 🏗️ System Architecture

The application follows a layered architecture:

1. **Presentation Layer:** Provides the user interface and dashboard.
2. **Application Layer:** Handles authentication, expense management, and budget operations.
3. **AI and Prediction Layer:** Processes expense descriptions and generates spending forecasts.
4. **Data Layer:** Stores user information, expenses, and budget details.
5. **Visualization Layer:** Displays financial summaries, trends, and recommendations.

## 📂 Project Structure

```text
Smart-Budgeting-Application/
│
├── app.py
├── models.py
├── forms.py
├── expense_classifier.py
├── requirements.txt
├── README.md
├── .gitignore
│
├── templates/
│
├── static/
│
└── my_distilbert_model/
```

*Note: The model directory is required only if your application loads the locally saved DistilBERT model. Adjust the structure above to match the actual files in your repository.*

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Deekshitha29-art/Smart-Budgeting-Application.git
```

### 2. Navigate to the Project Directory

```bash
cd Smart-Budgeting-Application
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Virtual Environment

For Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the Application

```bash
python app.py
```

### 7. Open in Browser

```text
http://127.0.0.1:5000/
```

## 📸 Application Screenshots

The application includes the following interfaces:

- Welcome Page
- Features Page
- Login Page
- Dashboard
- Expense Management Page
- Budget Settings Page
- Profile Page
- Budget Forecast Page

*Screenshots can be added here to demonstrate the application's functionality.*

## 🎯 Project Objectives

- Simplify personal financial management.
- Help users monitor their daily spending.
- Improve budget planning and financial awareness.
- Apply AI-based techniques to expense categorization.
- Provide insights into future spending patterns.
- Encourage better saving and spending habits.

## 🔮 Future Enhancements

- Integration with banking APIs.
- Advanced machine learning forecasting.
- Automated financial report generation.
- Mobile application support.
- Enhanced personalized financial recommendations.

## 👩‍💻 Developer

**Project:** Smart Budgeting Application

**Domain:** Artificial Intelligence and Web Development

**Repository:** [GitHub - Smart Budgeting Application](https://github.com/Deekshitha29-art/Smart-Budgeting-Application)

---

*Developed as an academic project to demonstrate the application of Artificial Intelligence and web technologies in personal financial management.*
