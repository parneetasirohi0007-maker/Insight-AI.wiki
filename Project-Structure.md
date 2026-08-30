# InsightAI – Project Structure

The InsightAI project is organized into different files and folders to keep the application clean and maintainable.

## 📁 Main Structure

```text
InsightAI/
│
├── app.py
├── README.md
├── requirements.txt
├── .gitignore
│
├── data/
│   └── dataset files
│
├── notebooks/
│   └── analysis notebooks
│
├── src/
│   └── source code
│
├── models/
│   └── machine learning models
│
├── sql/
│   └── SQL queries
│
└── dashboard/
    └── dashboard files
```

## 📄 Important Files

### app.py

The main Streamlit application file responsible for running the InsightAI web application.

### README.md

Contains the main project documentation, setup instructions, features, and project information.

### requirements.txt

Contains the Python libraries and dependencies required to run the project.

### .gitignore

Specifies files and folders that should not be uploaded to GitHub, such as virtual environments, cache files, and environment variables.

## 📂 Folders

### data/

Contains datasets used for analysis.

### notebooks/

Contains Jupyter notebooks used for experimentation and data analysis.

### src/

Contains reusable Python source code.

### models/

Used for storing machine learning models and related files.

### sql/

Contains SQL queries used for data analysis and database operations.

### dashboard/

Contains dashboard-related files and components.

## 🔄 Application Flow

**Dataset → Data Processing → Analysis → SQL/Database → Visualization → Streamlit Dashboard → Business Insights**
