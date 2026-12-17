# AI Resume Screening Agent

An n8n-based recruitment automation workflow that collects applications, extracts resume text, evaluates candidate fit against a job description using an LLM, and routes results for HR review.

## Features

- Candidate application form for name, email, job role, LinkedIn profile, and resume upload.
- PDF text extraction from uploaded resumes.
- Job requirements lookup from Google Sheets by selected job role.
- LLM-generated structured ATS-style score (0–100) and short evaluation summary.
- Conditional routing to shortlisted or rejected candidate sheets.
- Gmail notifications to HR and applicants.

## Built With

- **n8n** for workflow orchestration and form collection
- **Google Sheets** for job descriptions and screening results
- **OpenRouter** for LLM-based resume evaluation
- **Gmail** for notifications

## Workflow

1. A candidate completes the n8n form and uploads a PDF resume.
2. The workflow reads matching job requirements from Google Sheets and extracts the PDF text.
3. A Merge node combines the information for AI analysis.
4. The AI chain produces an ATS-style score and a short summary.
5. The If node sends candidates with a score **greater than 70** to the shortlisted sheet; candidates scoring **70 or below** go to the rejected sheet.
6. Gmail sends the relevant notifications.

> **Important:** The AI score is an indicative assessment and should be reviewed by a human recruiter. It should not be treated as an objective or definitive hiring decision.

## Repository Files

- `AI_Resume_Screening_Agent.json`: exported n8n workflow. Review for sensitive data before publishing.

## How to Use

1. Download the workflow JSON from this repository.
2. Import the JSON into your n8n instance.
3. Configure your own **OpenRouter**, **Google Sheets**, and **Gmail** credentials.
4. Replace the placeholder Google Sheets document IDs/URLs with your own sheets.
5. Set up the required sheet columns for job descriptions (`Job_Role`, `Required_Skills`, `Experience`, `Job_Description`) and screening outputs.
6. Test the form with sample, non-sensitive candidate data before publishing your workflow.

## Notes and Current Limitations

- The present workflow uses a fixed screening threshold of **70** (`> 70` is shortlisted).
- The score is model-generated, not a certified ATS metric.
- The current `CV` column maps uploaded file metadata, **not a publicly accessible resume URL**. Consider uploading resumes to secure file storage and recording authorized links separately.
- Test notification field mappings and missing job-role matches before real use.
- Real applications contain personal information. Do not commit candidate resumes, personal data, `*.env` files, or credentials to GitHub.

## Intended Use

Portfolio and educational demonstration of AI-powered recruiting automation. Human review is essential for any real hiring process.
