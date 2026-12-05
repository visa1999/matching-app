# Resume Matcher

Upload resumes, paste a job description, and get a match score for each candidate in seconds.

## Features
- Extracts keywords and the job title from a pasted job description
- Reads `.pdf` and `.docx` resumes (several at once) and LinkedIn profile text
- Scores each candidate by keyword match and lists matched and missing skills
- Drafts a LinkedIn InMail message for top candidates
- Exports results and full history to CSV
- Light and dark theme

## Stack
Python, Streamlit, pandas, PyPDF2, docx2txt

## Run it
```bash
pip install -r requirements.txt
streamlit run app.py
```

To turn on the hiring manager dashboard, set a password first:

```bash
export ADMIN_PASSWORD=your-password
```
