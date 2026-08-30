# InsightAI – Setup & Installation

## 📋 Prerequisites

Before running InsightAI, make sure the following are installed:

* Python 3.x
* Git
* Visual Studio Code
* A GitHub account

## 📥 Clone the Repository

Clone the InsightAI repository using Git:

```bash
git clone <repository-url>
cd InsightAI
```

## 🐍 Create Virtual Environment

Create a Python virtual environment:

```bash
python -m venv venv
```

Activate the virtual environment on Windows:

```powershell
venv\Scripts\activate
```

## 📦 Install Dependencies

Install the required Python packages:

```bash
pip install -r requirements.txt
```

## 🔐 Environment Variables

Sensitive information such as API keys and database credentials should be stored in environment variables.

Create a `.env` file in the project directory:

```text
API_KEY=your_api_key
DATABASE_URL=your_database_url
```

**Do not upload `.env` to GitHub.**

## ▶️ Run the Application

Start the Streamlit application using:

```bash
streamlit run app.py
```

The application will open in your web browser.

## 📊 Upload Dataset

After opening the application:

1. Upload a CSV or Excel dataset.
2. Preview the data.
3. Check missing values and statistics.
4. Explore visualizations.
5. Review the generated business insights.

## ⚠️ Troubleshooting

If the application does not start, check:

* Python is installed correctly.
* The virtual environment is activated.
* All dependencies are installed.
* The `.env` file contains the required variables.
* The dataset format is supported.

## 🚀 Deployment

The project can be deployed using a cloud platform that supports Streamlit applications.

## 🔒 Security

Never commit passwords, API keys, database credentials, or other secrets to the GitHub repository.
