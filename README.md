# Shubham Rojgar Guru — Version 7.0

## New in V7
- Admin Control Panel preview with payment verification queue
- Teacher Workspace with lesson draft form
- Student Classroom showing verified enrolments
- Video / PDF / live-class lesson catalogue structure
- Payment and enrolment status tracking
- Hindi/English switch and responsive layout
- Role selector for preview (not secure authorization)

## Run
Requires Node.js 20+:
```bash
npm install
npm run dev
```
Build website:
```bash
npm run build
```
Output is in `dist/`.

## Android build
Install Android Studio and Android SDK:
```bash
npm install
npm run build
npx cap add android
npx cap sync android
npx cap open android
```
Generate a signed APK/AAB from Android Studio. The APK is not included in this source package.

## Production requirements — do not skip
This V7 package is a front-end prototype. Browser localStorage is used for demonstration only. Before real students or money are involved:
1. Add a backend API and database for users, courses, lessons, enrolments, orders and test results.
2. Implement secure authentication and server-side role-based access control for Admin, Teacher and Student.
3. Integrate a payment gateway; create orders and verify payment signatures on the server before granting course access. Never trust a client-side status.
4. Store PDFs/videos in private object storage and issue short-lived signed URLs after checking enrolment.
5. Use a real video/live-class provider and protect class links.
6. Keep audit logs for payment verification and admin actions.
7. Add privacy policy, terms, refund policy, support contact and backups.
8. Configure HTTPS and production hosting.

App: Shubham Rojgar Guru
Business model: All courses paid
Languages: Hindi and English
