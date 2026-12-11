# 💫 About Me:
<br> 🔭 I'm currently working on:<br>Real-Time project that is related to AI and Python <br><br>👯 I'm looking to collaborate on:<br>AI/ML, Computer Vision, Python and Full-Stack Development projects.<br><br>🤝 I'm looking for help with:<br>LLMOps, Generative AI, Cloud Deployment.<br><br>🌱 I'm currently learning:<br>LLM, Software Testing, and Advanced Python.<br><br>💬 Ask me about:<br>Python, Machine Learning, Computer Vision, OpenCV, YOLOv8, MediaPipe, Data Structures & Algorithms and AI project development.


## 🌐 Socials:
[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?logo=linkedin&logoColor=white)](https://linkedin.com/in/Vyshnavi Julapelly) [![Codepen](https://img.shields.io/badge/Codepen-000000?logo=codepen&logoColor=white)](https://codepen.io/JULAPELLY VYSHNAVI) [![email](https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white)](mailto:vyshnavijulapelly@gmail.com) 

# 💻 Tech Stack:
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54) ![Java](https://img.shields.io/badge/java-%23ED8B00.svg?style=for-the-badge&logo=openjdk&logoColor=white) ![Oracle](https://img.shields.io/badge/Oracle-F80000?style=for-the-badge&logo=oracle&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white) ![MySQL](https://img.shields.io/badge/mysql-4479A1.svg?style=for-the-badge&logo=mysql&logoColor=white) ![OpenCV](https://img.shields.io/badge/opencv-%23white.svg?style=for-the-badge&logo=opencv&logoColor=white) ![Anaconda](https://img.shields.io/badge/Anaconda-%2344A833.svg?style=for-the-badge&logo=anaconda&logoColor=white) ![Canva](https://img.shields.io/badge/Canva-%2300C4CC.svg?style=for-the-badge&logo=Canva&logoColor=white) ![Figma](https://img.shields.io/badge/figma-%23F24E1E.svg?style=for-the-badge&logo=figma&logoColor=white) ![Matplotlib](https://img.shields.io/badge/Matplotlib-%23ffffff.svg?style=for-the-badge&logo=Matplotlib&logoColor=black) ![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white) ![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white) ![GitHub](https://img.shields.io/badge/github-%23121011.svg?style=for-the-badge&logo=github&logoColor=white) ![Git](https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white)
# 📊 GitHub Stats:
![](https://github-readme-stats.shion.dev/api?username=Vyshnavijulapelly&theme=dark&hide_border=false&include_all_commits=false&count_private=false)<br/>
![](https://streak-stats.demolab.com/?user=Vyshnavijulapelly&theme=dark&hide_border=false)<br/>
![](https://github-readme-stats.shion.dev/api/top-langs/?username=Vyshnavijulapelly&theme=dark&hide_border=false&include_all_commits=false&count_private=false&layout=compact)

---
[![](https://komarev.com/ghpvc/?username=Vyshnavijulapelly&icon=0&color=0)](https://visitcount.itsvg.in)

# Employee Attrition Prediction System

**Live demo:** [Open PeoplePulse](https://employee-attrition-prediction-ufg1.onrender.com) (sign-in required).

A local-first Flask workforce dashboard with 11 authenticated pages for overview, analytics, employee records, individual risk prediction, model insights, retention recommendations, evaluation, reports, local Q&A, and settings. Data handling, model training, and chart generation use the Python standard library; no pandas, NumPy, scikit-learn, Matplotlib, or external AI service is required.

> **Important:** If `data/employee_data.csv` is absent, the application creates deterministic synthetic demo data in memory. The demo is for software demonstration only; it is not real workforce data and should not be used to make employment decisions.

## Run locally

Requires Python 3.10 or later.

For a quick local run, start `python app.py` in an interactive terminal. If authentication variables are missing, the app prompts for a username and password and generates a temporary session key for that run.

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt

$env:PEOPLEPULSE_USERNAME = Read-Host "Login username"
$securePassword = Read-Host "Login password (at least 12 characters)" -AsSecureString
$env:PEOPLEPULSE_PASSWORD = [System.Net.NetworkCredential]::new("", $securePassword).Password
$env:PEOPLEPULSE_SECRET_KEY = python -c "import secrets; print(secrets.token_urlsafe(48))"

python app.py
```

Open <http://127.0.0.1:5000>.

For non-interactive or deployed use, configure these environment variables; the app has no default credentials. They apply only to the current PowerShell session; use a secret manager in deployed environments. Set `PEOPLEPULSE_COOKIE_SECURE=true` when serving the app over HTTPS. The local HTTP development server leaves this unset.

The dashboard, predictions, and generated charts require sign-in. Login forms use CSRF tokens, sessions are HTTP-only and expire after eight hours, and the development server runs with debug mode off by default.

## Use your own data

Create a `data` folder in the project root if needed, then place a CSV file at
`data/employee_data.csv`. It must contain these columns:

| Column | Type / accepted values |
|---|---|
| `Age` | Whole number, years |
| `MonthlyIncome` | Whole number, 50,000–200,000 |
| `DistanceFromHome` | Whole number, km |
| `YearsAtCompany` | Whole number |
| `JobSatisfaction` | Whole number, 1–4 |
| `WorkLifeBalance` | Whole number, 1–4 |
| `NumCompaniesWorked` | Whole number |
| `StockOptionLevel` | Whole number, 0–3 |
| `Department` | Research & Development, Sales, or Human Resources |
| `JobRole` | One of the options shown in the predictor |
| `OverTime` | Yes or No |
| `BusinessTravel` | Travel_Rarely, Travel_Frequently, or Non-Travel |
| `MaritalStatus` | Single, Married, or Divorced |
| `Attrition` | Yes/No or 1/0 |

The app validates required columns and target labels. Out-of-range existing monthly incomes are linearly rescaled into 50,000–200,000 in memory, preserving their ordering; the original CSV is not rewritten. New or predicted employee inputs must already be in range. Missing feature values are imputed in the model pipeline. Optional `EmployeeID` (or `EmployeeNumber`) and `EmployeeName` (or `Name`) columns are used in the directory. Without an ID column, the app assigns row-based IDs; without a name column, records remain anonymous. The selected CSV is read when the app starts; restart the server after changing it.

The employee directory is initialized from the source CSV on first run, then its roster is saved locally in `data/employee_roster.json`. Source records labeled with attrition are initially marked **Not active**; other records and newly added employees are marked **Active**. Use **Add employee** to create a record, or change its working status on the profile when someone leaves or returns. Inactive records remain in the directory, while active-only risk counts exclude them. New records do not receive a fabricated historical attrition outcome. Roster changes do not rewrite the source training CSV or historical model metrics. If you replace the source CSV and want to rebuild the roster from it, stop the app and back up or move `employee_roster.json` first.

The current data format is a single snapshot, so historical trends are explicitly marked unavailable rather than fabricated. Aggregate exports do not include employee names or individual predictions.

## Pages

1. **Overview** — employee totals, attrition rate, income KPI, risk-band counts, and current outcome chart.
2. **Analytics** — attrition summaries by department, age group, job role, and income quartile.
3. **Employee Management** — searchable and filterable directory; add employees and toggle their working status between active and not active without deleting their records.
4. **Risk Predictor** — estimates a profile’s attrition probability.
5. **High-Risk Employees** — model-estimated high, medium, and low bands; thresholds are configurable in Settings.
6. **AI Insights** — local grouped linear Shapley contributions to model log-odds and global permutation importance.
7. **Retention Center** — transparent, rules-based team-level review ideas, not individual interventions.
8. **Model Performance** — held-out accuracy, precision, recall, F1, ROC AUC, ROC curve, and confusion matrix.
9. **Reports** — aggregate CSV and PDF downloads.
10. **AI Assistant** — local question matching for supported workforce aggregates; no employee data is sent to an AI provider.
11. **Settings** — account details and a session-scoped high-risk display threshold.

## Modeling workflow

1. Split data into stratified training and held-out test sets.
2. Impute numeric and categorical values; scale numeric values and one-hot encode categories.
3. Train a regularized Logistic Regression model with batch gradient descent, using 3-fold cross-validation to report mean F1-score.
4. Fit the model on the training partition and report accuracy, precision, recall, F1-score, ROC AUC, and a confusion matrix on the held-out test set.
5. Show permutation importance and an employee-level probability estimate. Charts are generated as SVG files.

The explanation page calculates grouped linear Shapley contributions against training-data feature averages; it is not the SHAP package and assumes independent feature contributions. The assistant uses local intent matching rather than a generative language model. These components do not establish causes. This pure-Python implementation replaces the previous scikit-learn model-selection workflow; its metrics are not directly comparable with results from that implementation. The synthetic data only demonstrates the workflow. Validate data quality, fairness, calibration, and suitability with qualified stakeholders before any real-world use. A risk estimate is not a finding about an employee and must not be used as the sole basis for employment action.



<!-- Proudly created with GPRM ( https://gprm.itsvg.in ) -->
