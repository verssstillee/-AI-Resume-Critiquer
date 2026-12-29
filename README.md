📄 AI Resume Critiquer
🌐 Live Demo

Try the application here:

🚀 AI Resume Critiquer – Live Application

Experience AI-powered resume analysis, ATS scoring, skill gap detection, and downloadable PDF reports.

AI-Powered Resume Analysis & ATS Optimization

AI Resume Critiquer is an intelligent resume analysis application built using Python, Streamlit, and Groq AI. It analyzes uploaded resumes, evaluates ATS compatibility, identifies strengths and weaknesses, and provides actionable recommendations to improve job application success.

🚀 Features

* 🔐 User Registration and Login
* 🤖 AI-Powered Resume Analysis using Groq
* 📊 ATS Compatibility Score
* 🎯 Job Match Score
* 💻 Technical and Soft Skills Identification
* ⚠️ Strengths and Weaknesses Analysis
* 🔍 Missing Skills Detection
* 💡 Personalized Resume Improvement Recommendations
* 📥 Downloadable PDF Analysis Reports
* 📚 Individual Resume Analysis History
* 👨‍💻 Admin Dashboard
* 📊 User Activity Monitoring
* 🔒 Password Hashing and Authentication

🛠️ Technologies Used

Technology	Purpose
Python	Programming Language
Streamlit	Web Application Interface
Groq API	AI Resume Analysis
GPT-OSS-20B	Language Model
PyPDF2	PDF Text Extraction
SQLite	Database Management
ReportLab	PDF Report Generation
HTML & CSS	UI Styling

⚙️ Installation

1. Clone the Repository

git clone https://github.com/verssstillee/-AI-Resume-Critiquer.git

2. Navigate to the Project

cd -AI-Resume-Critiquer

3. Install Dependencies

pip install -r requirements.txt

4. Configure Groq API Key

Create a .env file in the project directory:

GROQ_API_KEY=your_groq_api_key
ADMIN_USERNAME=your_admin_username

Never upload your .env file or API key to GitHub.

5. Run the Application

streamlit run main.py

📂 Project Structure

AI-Resume-Critiquer/
│
├── main.py
├── logo.png
├── requirements.txt
├── pyproject.toml
├── README.md
├── .gitignore
└── __init__.py

🔍 How It Works

1. Register or log in to the application.
2. Upload your resume in PDF or TXT format.
3. Enter your target job role.
4. Optionally provide a job description.
5. Click Analyze My Resume.
6. View your ATS score and resume analysis.
7. Review improvement recommendations.
8. Download your PDF analysis report.

🔐 Security

* Password hashing using PBKDF2-HMAC-SHA256.
* Random salt generation.
* Secure password comparison.
* SQLite-based user management.
* API key stored using environment variables or Streamlit Secrets.

🎯 Project Objective

The objective of AI Resume Critiquer is to help students and job seekers improve their resumes through artificial intelligence, identify missing skills, and optimize their resumes for Applicant Tracking Systems (ATS).

👨‍💻 Developer

Mohammad Shahid

Engineering Student | AI & Machine Learning Enthusiast

GitHub: @verssstillee

⸻

⭐ If you find this project useful, consider giving it a star!
