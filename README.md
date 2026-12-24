# AI Data Analyst Agent

Upload a CSV file, ask a question in plain English, and get the answer with a table and a chart.

I built this project to practise data analysis and LLMs together in one working app. It runs without any API key.

## What you can ask

- Which city has the highest total sales?
- Show monthly sales trend
- Which product category is performing best?
- Is there a relation between price and quantity sold?
- Compare sales of Lahore and Karachi

## Features

- Upload your own CSV, or try the sample data
- Data quality report: missing values, duplicate rows and column summaries
- Suggested questions based on the columns in your file
- Bar, line, scatter and histogram charts
- Question history for the current session
- Optional live mode using your own Groq API key

## Screenshot

I will add a screenshot here soon.

## How to run

You need Python 3.10 or newer.

```bash
git clone https://github.com/amir6862/ai-data-analyst-agent.git
cd ai-data-analyst-agent
python -m venv venv
```

Activate the environment:

```bash
# Windows
venv\Scripts\activate

# Linux or Mac
source venv/bin/activate
```

Then install the packages and start the app:

```bash
pip install -r requirements.txt
streamlit run app.py
```

## How it works

In demo mode, the app looks for column names and words like "total", "average" or "trend" in your question. It then does the calculation with pandas. If it does not understand a question, it says so and suggests some examples.

In live mode, a language model rewords harder questions and explains the result. The numbers in the main answer are still calculated by pandas. Your question, column names and result tables are sent to Groq in this mode.

## Limitations

- Demo mode understands only simple question types
- It cannot filter by date or number, for example "sales after March"
- Only CSV files are supported

## Project files

| File | What it does |
|---|---|
| `app.py` | The Streamlit page |
| `analysis.py` | Data quality report and question answering |
| `charts.py` | Charts |
| `live_mode.py` | Optional Groq calls |
| `make_sample_data.py` | Creates the sample data |
| `sample_data.csv` | Sample sales data |
| `student_data.csv` | Sample student data |

The sample data is randomly generated for demo purposes. It is not from a real company or real students.

## Author

Amir Abbas
AI/ML Engineer, BS Artificial Intelligence
GitHub: [amir6862](https://github.com/amir6862)
