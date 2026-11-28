# CampusCare – College Grievance Portal

A GitHub Pages-compatible frontend using Vanilla JavaScript and Firebase Authentication, Cloud Firestore and Firebase Storage. No MongoDB or Express server is required.

## 1. Configure Firebase
1. Create a project at https://console.firebase.google.com/.
2. Add a Web App and copy its Firebase config into `js/firebase-config.js`.
3. Replace `YOUR-COLLEGE-DOMAIN.AC.IN` in `js/firebase-config.js` with the domain only, e.g. `college.edu`.
4. In Firebase Authentication, enable Email/Password and Email verification.
5. Create a Cloud Firestore database.
6. In Firestore Rules, paste `firestore.rules` and replace `YOUR-COLLEGE-DOMAIN\\.AC\\.IN` with your escaped domain, e.g. `college\\.edu`.
7. Enable Firebase Storage and publish `storage.rules`.

## 2. Admin provisioning (important)
This starter app checks the Firebase Authentication custom claim `admin: true`. Never let a public user set their own admin role. The claim must be assigned by a trusted project owner using the Firebase Admin SDK in a trusted environment (for example, a one-time local script or Cloud Function). Do not put Admin SDK credentials in this GitHub repository or browser JavaScript.

Example trusted Node.js Admin SDK operation (run only in a secured environment by the project owner):
```js
await getAuth().setCustomUserClaims("ADMIN_USER_UID", { admin: true });
```
After setting the claim, the admin should sign out and sign in again. Replace `ADMIN_USER_UID` with the intended admin account UID.

For a real institutional deployment, have the IT team own admin provisioning and verify the institution's exact email-domain policy.

## 3. Run locally
Because JavaScript modules are used, open the folder through a local static server (not by double-clicking HTML). For example, in VS Code install the Live Server extension, right-click `index.html`, and choose **Open with Live Server**.

## 4. Publish using GitHub Pages
1. Create a GitHub repository and upload all project files.
2. Open Settings → Pages.
3. Choose Deploy from a branch, select `main` and `/ (root)`, then Save.
4. Add your published domain to Firebase Authentication → Settings → Authorized domains.
5. Open the Pages URL and test registration, email verification, login, submission and admin status updates.

## 5. Notes and limitations
- Replace the placeholder Firebase configuration and domain before use.
- This is a functional starter, not a security-audited production system.
- The app uses Firebase custom claims for admin authorization; provision admins securely.
- Firestore indexes may be requested by Firebase when queries are first run; follow the generated console link.
- For production use, consider Cloud Functions for trusted ID generation, email notifications, duplicate detection, audit logging and moderation.
- Email verification is a link, not OTP.
