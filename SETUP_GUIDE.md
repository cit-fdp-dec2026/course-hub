# Course Hub Starter Kit: Dashboard (setup guide)

Contents: `Course_Hub_Starter_Kit_Dashboard.xlsx` (Google track), `csv/` (Notion track), `Sample_Syllabus.txt`.
Sample data is an illustrative course (Introductory Statistics). Menu names may differ slightly in your account; verify before the session.

## A. Google track (about 5 minutes)
1. Upload `Course_Hub_Starter_Kit_Dashboard.xlsx` to Google Drive (folder `Course Hub`).
2. Open it with Google Sheets, then File > Save as Google Sheets.
3. Check the **Course Dashboard** tab shows: 12 weeks planned, 2 of 3 lecture notes ready, 5 assessments, weightage 100 (OK), 0 gaps, "On track".
4. Check that drop-downs (Bloom level, Status) still work, and that formulas in grey cells were kept.
5. Share: Share > "Anyone with the link" > Viewer, so participants can use File > Make a copy. Copy the link for QR 2.

## B. Notion track (about 15 minutes)
1. Create a page "Course Hub". For each CSV in `csv/`: add a database via Import > CSV (or `/import`), and name it after the file (without the number).
2. Dashboard database: this is the front door. Keep columns Course, Code, Level, Semester, Contact hrs / week. Make **Course** the title property.
3. In Syllabus Plan, Lecture Notes, Assessments and Outcomes, change the **Course** property type to **Relation** pointing to the Course Dashboard database. Check that every row linked to the right course; fix any that did not match.
4. In Dashboard, add **Rollup** properties to reproduce the Google counts: Weeks planned (count of Syllabus Plan), Lecture notes ready (count where Status = Ready), Assessments (count), Weightage total (sum of Weightage (%)).
5. Add a formula property **Weightage check** (equals 100 or not) and a **Status** select (On track, Needs attention).
6. Set Bloom level and Status as **Select** properties (options: Remember, Understand, Apply, Analyze, Evaluate, Create / Not started, Draft, Ready, Needs review).
7. Add views to the Dashboard: Table (default), Board grouped by Status.
8. Put Prompt Library and Student Communication under the same page as linked databases.
9. Enable sharing: Share > duplicate-as-template option (or "Share to web" with duplicate enabled). Copy the link for QR 1.

## C. Test before the session
- Open both links from a non-admin phone and laptop.
- Confirm sample data loads and AI options appear (Notion AI depends on plan; Gemini on edition).
- Keep a pre-filled backup copy for anyone who gets stuck.

## D. What each tab is for
| Tab | Purpose |
|---|---|
| Course Dashboard | One row per course; auto-counts and status |
| Syllabus Plan | Week-wise plan with CO, Bloom level, activity, assessment |
| Outcomes | Course outcomes, PO mapping, alignment check (taught and tested) |
| Lecture Notes | Notes linked to units; AI-assisted and reviewed flags |
| Assessments | Outcome-linked assessments; weightage must total 100 |
| Student Comms | Draft messages. Never include personal student data |
| Prompt Library | Six starter prompts, with last-tested and what-worked columns |

## Guardrails
No identifiable student data. Review all AI output. Follow your institution's AI policy.
