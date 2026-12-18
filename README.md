# Global Port
Job portal with job seeker, recruiter and admin dashboards. Node.js, Express, JSON file storage.

## Run
    npm install
    npm start
Open http://localhost:3000. The admin password is printed on the first run (or set ADMIN_PASSWORD).


## Screenshots

![Login page](screenshots/login.png)
![Dashboard](screenshots/dashboard.png)
![Resume builder](screenshots/resume.png)
![Ask a question](screenshots/ask.png)

## Resume ranking
Recruiters set preferred skills, then click Rank resumes. Set ANTHROPIC_API_KEY before `npm start` for AI scoring (resume text is sent to the API); otherwise keyword matching is used. Scores only sort applicants; the recruiter decides.

## Automation
New applications are scored automatically. Scores of 70+ are shortlisted with a proposed interview date, which the recruiter can change to Rejected. Seekers get job recommendations by skill match, plus AI resume tips when an API key is set.

## Chatbot and resume maker
The chatbot uses AI when an API key is set, otherwise a few built-in answers. The resume maker builds a plain single-column text resume.

## Limitations
Demo project: JSON file instead of a database, sessions reset on restart. No payments or networking.
