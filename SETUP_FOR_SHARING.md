# SmartAiG Attendance: setup guide

Web portal (React + Vite + Firebase) for student/teacher enrollment and attendance, fed by a T800 biometric/RFID device through a small Node backend.

## What is in this zip
- `src/`: the web portal (Students, Teachers, Attendance, Devices, API Management)
- `backend/`: Node 22 service that receives T800 TCP packets and writes to Firestore, plus the REST API
- `firestore.live.rules`, `firestore.indexes.json`, `firebase.live.json`: Firestore rules, indexes and hosting config
- `.env.example`: variable names for the portal (no values)

Secrets are NOT included: no `.env.local`, no service-account files, no API keys. Ask the owner for them separately, or use your own Firebase project.

## Run the portal locally
Requirements: Node 20+ (backend needs Node 22).

```powershell
npm install
copy .env.example .env.local
# fill .env.local with your Firebase web app config
npm run dev
```
Open http://localhost:5173.

## Use your own Firebase project
1. Create a Firebase project, enable Authentication (Email/Password), Firestore and Hosting.
2. Put the web app config in `.env.local` (`VITE_FIREBASE_*`), set `VITE_DEFAULT_TENANT_ID` (for example `school-main`) and `VITE_PUBLIC_API_BASE_URL` (your backend URL).
3. Deploy rules and indexes:
```powershell
firebase deploy --only firestore:rules,firestore:indexes --config firebase.live.json --project <your-project-id>
```
4. Create the first admin user in the Firebase console, then give them the custom claims `role: super_admin` and `admin: true` (Admin SDK `setCustomUserClaims`). Without a claim an account can read and write nothing. Sign-up is closed, so accounts are created by an administrator.
5. Build and host:
```powershell
npm run build
firebase deploy --only hosting --config firebase.live.json --project <your-project-id>
```

## Backend (T800 device receiver)
```powershell
cd backend
npm install
copy .env.example .env      # fill in the values
npm run build
npm start
```
- Needs a Firebase service-account credential (or Application Default Credentials) with Firestore access.
- Set `DEFAULT_TENANT_ID` to the same tenant as the portal. Documents without `tenantId` are hidden from the API.
- Open TCP port 8001 for the device, and put HTTPS (for example Caddy) in front of the REST API.
- Point the T800 server address/port at the machine running the backend.

## Live deployment (for reference)
Portal: https://school-project-717c3.web.app. Access needs an account created by the owner.

## Security notes
- Never commit or send `.env`, `.env.local`, service-account JSON or `sca_live_...` API keys.
- Rotate any API key that was ever pasted into chat or email.
