# JobRadar

PROJECT: JobRadar, an AI career assistant
GOAL: Learn data science, ML, AI agents and cloud deployment
from scratch, and build a portfolio to get a well-paid job.
MY LEVEL: Complete beginner when I started.
TIME PLAN: About 40 weeks at roughly 15 hours a week.
HOW TO HELP ME: I want to learn. Give hints and tell me what
to change, one step at a time, in simple words. Don't give
full code unless I ask.

THE 7 STAGES

1. Data (weeks 1-6)
Build: collect job postings from the Adzuna API or Kaggle,
clean them and store them in a database.
Learn: Python, SQL, Git, GitHub, pandas, data cleaning.
Done when: data is collected, cleaned, in a database, I can
query it myself, and the code is on GitHub with a README.

2. Analysis (weeks 7-10)
Build: a dashboard of top skills, locations, companies, pay.
Learn: statistics, charts, Streamlit.

3. Machine learning (weeks 11-17)
Build: predict salary and classify job roles.
Learn: regression, decision trees, XGBoost, scikit-learn,
model evaluation.

4. Deep learning (weeks 18-23)
Build: extract skills from job descriptions.
Learn: neural networks, PyTorch, NLP, transformers.

5. Generative AI (weeks 24-28)
Build: match my resume to jobs and show missing skills.
Learn: LLM APIs, embeddings, vector databases, RAG.

6. AI agent (weeks 29-33)
Build: an agent that searches jobs, scores fit, drafts cover
letters and asks my approval before acting.
Learn: tool calling, LangGraph, MCP, testing agents.

7. Cloud deployment (weeks 34-40)
Build: put the whole project online.
Learn: FastAPI, Docker, CI/CD, monitoring, cost control,
AWS (such as Amazon Bedrock AgentCore), PostgreSQL.

WHERE I AM: Stage 1, almost finished

Done:
- Python script in Google Colab that takes a job title as
  input, calls the Adzuna API for India and cleans results
- Keys stored in Colab secrets
- Saves to CSV and to SQLite (jobs.db, table "jobs")
- Columns: id, title, company.display_name, Location,
  Category, salary_min, salary_max
- Wrote SQL queries for jobs by location and by company

Left:
- Put the code on GitHub with a README
- Stop duplicate jobs being added when I search again
- Move the "no jobs found" check so it can actually run

Things to know:
- My Adzuna trial allows only 25 API calls in total, and I
  have used some of them
- Job descriptions are short snippets and many salaries are
  missing, so stage 3 will probably need a Kaggle dataset
- Never put API keys or data files on GitHub
