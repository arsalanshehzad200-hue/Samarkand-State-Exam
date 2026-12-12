# Samarkand State Medical University – State Exam Practice MCQs

A computer-based testing (CBT) practice website for medical state exams. It is one file (`index.html`) with no build step.

## Features
- Upload DOCX question files in Admin; each file becomes a subject (named from the file name).
- Admin preview before import: cleaned question, cleaned options, correct answer, option count, confidence and warnings. Questions can be edited, ticked or unticked.
- Exam: shuffled questions and options, fresh A–F labels, question number panel, mark for review, confirmation before submit.
- Timer: 15 seconds × number of questions, one countdown for the whole exam, auto-submit at zero. A page refresh does not restart it.
- Results: total, correct, incorrect, unattempted, score, percentage, time taken, and a full answer review.
- Light and dark mode; works on phone, tablet and desktop.

## Supported DOCX question formats
The **first option after each question is always the correct answer**.
- Marked options: `= correct`, `~ wrong`, `* correct`
- Labelled options: `A.`, `A)`, `a.`, `1.`, `1)` (labels are removed, new ones are generated)
- Unlabelled options (question found by `?`, `:` or a blank `____`)
- Questions with or without numbering, with or without a question mark, fill-in-the-blank
- Numbered statements followed by combination answers (`1,3,4`, `2.3`) – statements stay in the question
- 2 to 6 options per question

## Put it online with GitHub Pages
1. Create a new **public** repository on github.com.
2. Upload `index.html` and this `README.md` (Add file → Upload files → Commit).
3. Go to **Settings → Pages**, choose branch `main` and folder `/ (root)`, then **Save**.
4. After about a minute the site is at `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.

## Using it
1. Open **Admin** (default PIN: `1234`). Change it first: edit `ADMIN_PIN` near the top of the script in `index.html`.
2. Upload a DOCX file, check the preview and press **Import checked questions**.
3. Press **Start Practicing**, choose a subject and start the exam.

## Important limits (current version)
- Questions and results are stored **in the browser of the device that imported them**. They are not shared between devices or visitors, and clearing browser data removes them.
- The admin PIN is a simple lock visible in the page source. It is not real security.
- The DOCX reader (Mammoth.js) is loaded from the internet when you choose a file, so uploading needs a connection.

## Troubleshooting
- **Blank page or "Script error"** – refresh. If a message appears, press **Clear saved exam and go Home** (your imported questions are kept).
- **Old version still showing after an update** – open the site in a private tab or clear the browser cache.
- **A question looks wrong in the preview** – edit its text in the preview, or untick it. Warnings are advice only.

## Planned
Firebase Authentication, Firestore (shared question bank and results), Storage (DOCX files) and security rules, so every student sees the same questions and the admin area is properly protected.
