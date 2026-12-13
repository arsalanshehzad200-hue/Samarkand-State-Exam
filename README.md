# Samarkand State Medical University – State Exam Practice MCQs

A computer-based testing (CBT) practice website for medical state exams. The whole site is one file, `index.html`, with no build step and no server.

## Features
- **Subjects from DOCX files:** upload a DOCX in Admin and it becomes a subject, named from the file name.
- **Admin preview before import:** shows the cleaned question, cleaned options, the correct answer, option count, confidence and warnings. Every question can be edited, ticked or unticked. Questions are ticked by default, so one tap on **Import checked questions** imports everything. Warnings are advice only and do not block the import.
- **Exam screen:** questions and options are shuffled, fresh A–F labels are generated, there is a question number panel, Mark for review, and a confirmation before you submit.
- **Timer:** 15 seconds × number of questions, one countdown for the whole exam, automatic submit at zero. Refreshing the page does not restart it.
- **Results:** total, correct, incorrect, unattempted, score, percentage, time taken, and a full answer review (filter: all, incorrect, unattempted).
- **Design:** light and dark mode; works on phone, tablet and desktop.

## How the correct answer is found
The **first option after each question is always the correct answer.** Each option gets a stable ID, so shuffling never changes which answer is correct, and scoring never uses the displayed letter.

## Supported DOCX formats
- Marked options: `= correct`, `~ wrong`, `* correct`
- Labelled options: `A.`, `A)`, `a.`, `a.text`, `1.`, `1)` – the labels are removed and new ones are generated
- Unlabelled options (the question is found by its `?`, `:` or blank `____`)
- Questions with or without numbering, with or without a question mark, and fill-in-the-blank questions (wording kept exactly)
- Questions text over 2–3 lines
- Numbered statements followed by combination answers (`1,3,4`, `2.3`, `1.2,`): the statements stay in the question, the combinations are the options
- 2 to 6 options per question

## Cleaning rules
- `*`, `=` and `~` are removed from the start of an option, also when they come after a label (for example `A. *text`), and from the end of an option.
- Symbols inside a word are kept, for example `HLA-B*27`.
- Meaningful letters and numbers are kept. A label like the "E." in "E. coli" is only removed when the whole option list is a clean A, B, C… sequence.
- Questions that were already imported are cleaned automatically when the page loads.

## Put it online with GitHub Pages
1. Create a new **public** repository on github.com.
2. Upload `index.html` and `README.md` (Add file → Upload files → Commit changes).
3. Open **Settings → Pages**, choose branch `main` and folder `/ (root)`, then **Save**.
4. After about a minute the site is at `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.
5. To update the site later, upload the new `index.html` with the same name (replace the old one) and refresh the page.

## Online database (Firebase) – questions for everyone
The questions are stored in Firebase Firestore, so anyone who opens the site sees all subjects.
- **Admin:** open Admin and sign in with the admin email and password created in Firebase Authentication. Choose all your DOCX files at once and press **Import all**. They are saved online automatically.
- **Students:** need no login; they just open the site and choose a subject.
- **Security:** everyone can read the questions, but only the admin email named in the Firestore rules can add, change or delete them. The Firebase config in `index.html` is meant to be public.
- **Fallback:** if Firebase cannot be reached, the site uses the last copy saved in the browser. If no Firebase config is set, Admin uses the PIN and saves on this device only.
- **Backup:** an older method is still possible: upload a `questions.json` file to the repository.

Firestore rules (replace the email with the admin email, in both places it appears once as `isAdmin`):
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    function isAdmin() {
      return request.auth != null
        && request.auth.token.email == 'YOUR-EMAIL@gmail.com';
    }
    match /banks/{doc} {
      allow read: if true;
      allow write: if isAdmin();
    }
    match /visits/{id} {
      allow create: if request.resource.data.keys().hasAll(['t','vid','ev','dev','os','br','scr','lang'])
        && request.resource.data.keys().hasOnly(['t','vid','ev','dev','os','br','scr','lang','sub'])
        && request.resource.data.t is int
        && request.resource.data.vid is string && request.resource.data.vid.size() < 40
        && request.resource.data.ev in ['open','exam']
        && request.resource.data.get('sub', '').size() < 100;
      allow read, delete: if isAdmin();
    }
  }
}
```
In Firebase Authentication → Settings → Authorized domains, add your GitHub Pages domain (for example `username.github.io`).

## FINAL STATE MCQS MOCK
A separate exam that mixes all your subjects, like the final state exam.
- **Admin → FINAL STATE MCQS MOCK – question pool:** upload your subject files here (all 17 at once). They go into the pool and do not appear as normal practice subjects.
- **Students → Subjects → FINAL STATE MCQS MOCK → Start mock exam:** each mock picks 50 questions at random, spread as evenly as possible across the subjects (for 17 subjects: 3 from each, 2 from one), so every mock is different. Time is 45 minutes for 50 questions (54 seconds each; fewer questions get proportionally less time).
- **Harder questions:** the site cannot know which questions are truly difficult, so it scores each one by how hard it looks (long or case-style questions, "except / not" wording, combination answers, very similar options, long options) and picks mostly from the hardest 40% of each subject.
- **Results:** score, percentage, a "by subject" table (weakest first), and the subject name on every reviewed question.
- If the pool has fewer than 50 questions, all of them are used.

## Visitor list (Admin)
Every visit is saved as one anonymous line: time, "opened site" or "started exam" with the subject, device type (phone, tablet, computer), system, browser, screen size and a random device code. No name, phone number or IP address is stored. Open **Admin** to see visits today, devices today, visits in the last 7 days, exams started today and the latest 50 events. Visits by the signed-in admin are not counted. The Firestore rules above must be published for this to work. To remove old visits, open Firestore → Data → `visits` in the Firebase console.

## Using the site
1. Open **Admin** and sign in with the admin email and password. (If Firebase is not set up, the PIN is `ADMIN_PIN` near the top of the script, default `1234`.)
2. Choose a DOCX file, check the preview, then press **Import checked questions**.
3. Press **Start Practicing**, choose a subject and start the exam.
4. In Admin you can also rename a subject, delete a subject, or delete single questions.

## Current limits
- Questions you import are stored in your browser until you publish them with `questions.json` (see above). Students' results are saved only on their own device.
- Without Firebase the admin PIN is only a simple lock that can be read in the page source.
- The DOCX reader (Mammoth.js) is downloaded from the internet when you choose a file, so uploading needs a connection.
- A DOCX that uses Word's automatic numbering (numbers that are not typed text) may not be recognised. The parser relies on typed text.
- Documents with no markers, no labels and no punctuation at all cannot be split reliably. The preview flags these for checking.

## Troubleshooting
- **Blank page or "Script error":** refresh. If a message appears, press **Clear saved exam and go Home**. Your imported questions are kept.
- **Old version still showing after an update:** open the site in a private tab or clear the browser cache.
- **A question looks wrong in the preview:** edit its text there, or untick it. Check the "Original extracted text" section to see the source lines.
- **Two options are identical or an option is missing:** this is usually a typo in the source file. Edit the option text in the preview.

## Planned
Student login, shared results and leaderboards, and optional storage of the original DOCX files.
