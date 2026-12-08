# NextStep: Career Aptitude & College Recommendation

NextStep helps students who have just finished school choose a stream. A 30-question aptitude quiz scores their
answers against five career streams, explains the best fit (degrees, careers, entrance exams, higher studies), and
recommends colleges from a dataset of 26 institutions in Jammu & Kashmir, with their programmes, cut-offs and facilities.

## Features

- **Aptitude quiz**: 30 questions scored against Science, Arts & Humanities, Commerce, Computers and Vocational streams
  ([`scoring.js`](frontend/src/AptitudeTest/scoring.js)); the result shows the best-fit stream and why.
- **College matching**: the quiz result is cross-referenced with 26 colleges (degree programmes, cut-offs and
  eligibility, medium of instruction, facilities) to list the ones that offer that stream.
- **Accounts and saved results**: Firebase Authentication for sign-up and sign-in; profiles, assessments and results
  are stored in Cloud Firestore (users, assessments, quizzes, results) through `react-firebase-hooks`.
- **Emails**: welcome and profile-update emails sent with EmailJS.
- **Protected routes**: the assessment and profile pages require a signed-in user.

## Tech stack

React 19, React Router 7, Tailwind CSS, Firebase Authentication, Cloud Firestore, EmailJS.

## Project structure

```text
frontend/
├── public/data/          # question bank, career paths and college dataset
└── src/
    ├── AptitudeTest/     # quiz flow and scoring
    ├── components/
    │   ├── Assessment/   # assessment intro, questions, results, college recommendations
    │   ├── Auth/         # sign-in, sign-up, profile, protected routes
    │   └── Email/        # email templates
    ├── contexts/         # auth context
    ├── services/         # Firestore and email helpers
    └── colleges.json     # 26 colleges with programmes, cut-offs and facilities
```

## Run locally

```bash
cd frontend
npm install
npm start          # http://localhost:3000
```

Firebase and EmailJS settings are read from `frontend/.env` (not committed). Create a Firebase project with
Authentication (email/password) and Firestore enabled, then set:

```env
REACT_APP_FIREBASE_API_KEY=
REACT_APP_FIREBASE_AUTH_DOMAIN=
REACT_APP_FIREBASE_PROJECT_ID=
REACT_APP_FIREBASE_STORAGE_BUCKET=
REACT_APP_FIREBASE_MESSAGING_SENDER_ID=
REACT_APP_FIREBASE_APP_ID=
REACT_APP_EMAILJS_USER_ID=
REACT_APP_EMAILJS_SERVICE_ID=
```
