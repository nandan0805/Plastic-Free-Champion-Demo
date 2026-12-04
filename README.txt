PLASTIC-FREE CHAMPION — COLLEGE CAMPUS WEB APP (DEMO PROTOTYPE)

College: K R Pet Krishna Government Engineering College, Krishnarajpet
Tagline: Creating a plastic-free environment in our college campus.

RUN LOCALLY
1. Extract the ZIP file.
2. Open the Plastic_Free_Champion_Web_App folder.
3. Open index.html in Chrome, Edge or Firefox. For best results, use VS Code + Live Server.
4. Register a student account, then submit a report with at least two photos.

DEMO ADMIN LOGIN
Email: admin@plasticfreecampus.edu
Password: Admin@123
Select "Administrator" in the Login as dropdown.
Change/remove these demo credentials before any real deployment.

FEATURES IN THIS VERSION
- Public landing page and campus-wide complaint counters.
- Student registration/login and separate admin login.
- Student dashboard, profile photo, USN, branch, semester and DOB fields.
- Personal dashboard counts for total, pending, ongoing, completed and rejected reports, plus quick submit, profile access, report history, notifications and logout.
- Separate student progress report calculated only from the signed-in student's own reports.
- Six-month submission activity, genuine verification and completed contribution metrics, completion rate, and a per-report status timeline.
- Verified completion rate is completed genuine reports divided by all genuine verified reports; under-verification reports are included in the Pending count.
- Before-and-after images for completed student reports.
- Progress report print/export flow. Choose "Save as PDF" in the browser print dialog to download a PDF.
- Complaint submission with branch, semester, location, category, priority, description and 2–5 photos.
- Unique PFC report IDs and public report status lookup.
- Admin verification (unverified/genuine/fake), status changes, target date and remarks.
- Admin completion photo upload; before/after comparison on completed reports.
- Public notification bar and admin announcements.
- Local activity log and report counts.

IMPORTANT LIMITATIONS — READ BEFORE REAL USE
This is a front-end demonstration prototype. It stores users, reports and photos in the browser's localStorage. Data is local to the browser/device and is NOT shared with other students or admins. Browser storage can be cleared and has limited capacity. Do not use real personal information or sensitive photos in this demo.

The demo login is NOT secure authentication. Passwords are stored locally for demonstration only; admin credentials are visible in this source code. The public status tracker is suitable only for demo data. There is no server-side validation, access control, database security or reliable cloud backup.

BEFORE COLLEGE-WIDE DEPLOYMENT
Connect Firebase Authentication, Cloud Firestore and Firebase Storage; implement Firestore/Storage security rules and role-based admin authorization; protect admin account creation; validate uploads server-side; add email verification/password reset; add privacy notice and consent; configure backups; deploy over HTTPS. Never rely on a hidden button or a client-side role check to protect admin data.

TECH STACK
HTML5, CSS3, Vanilla JavaScript and browser localStorage. No build step required.

STUDENT DASHBOARD AND PROGRESS REPORT CHECK
1. Open index.html in a browser or use VS Code Live Server.
2. Register a student account and sign in. The dashboard should show five personal status counts, recent reports, notifications, profile access, quick report submission and logout.
3. Open Progress report in the student sidebar. Check the six-month chart, status counts, verified contribution metrics and each report timeline.
4. Submit a report with at least two JPG, PNG or WEBP images. Its timeline begins with Report submitted and its monthly activity count increases for the current month.
5. In a separate browser session, sign in as admin@plasticfreecampus.edu with the demo password above. Mark the report Genuine, then change its status. For Completed, add a completion photo and save the update.
6. Sign back in as the student. The dashboard notification and report timeline should reflect the admin update; the completed before/after comparison should appear in Progress report.
7. Select Export PDF and choose Save as PDF in the browser print dialog. The export contains only the signed-in student's report records.

All accounts, report histories, timelines, notifications and images remain browser-local in localStorage. Use the same browser profile to see the same demo data. This project has no Firebase, server database, or multi-device sync.
For reports saved before timeline tracking was added, the progress view shows the submission record and a current-state snapshot; earlier status changes were not stored and cannot be reconstructed.

COLLEGE DEMO / STATIC HOSTING
This project can be hosted as a static website (for example with GitHub Pages) without a build step. Upload the four project files from this folder to the hosting provider. Keep the demo banner visible. Every visitor gets their own browser-local data; users on different devices cannot see one another's submissions. For a classroom walkthrough, create sample student/admin data in the same browser profile and use the demo login details above. Do not present this prototype as a live campus complaint service.
