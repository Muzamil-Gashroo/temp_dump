# Smart HelpDesk — Campus Complaint & Help-Request Management System

> **University of Kashmir · Institute of Technology, Zakura Campus**  
> **Program:** Four-Year Undergraduate Program — Design Your Degree (Semester 4)  
> **Authors:** Aiman Amin (`24170145124`) & Taranum Gulzar (`24170145119`)
> [ Project Website Link ] (https://muzamil-gashroo.github.io/temp_dump/)

---

## 1. Brief About the Project

**Smart HelpDesk** is a 9-page, zero-dependency web application built to replace verbal, paper-based, and scattered campus facility complaints with one transparent digital system.

Students can report issues (broken furniture, unclean washrooms, lighting faults, water supply leaks, Wi-Fi drops, lab PC failures), receive a unique reference ID (e.g., `HD-2026-007`), and track every status update from submission to resolution. Administrators manage the entire queue from a dedicated command center—filtering tickets, assigning departments, updating statuses, posting remarks, and exporting CSV reports.

### Current Version (Local Prototype)
The current build (`index.html` / `Smart_HelpDesk_9Page.html`) runs **100% locally in the browser** using `localStorage`—no cloud setup, no API keys, and no internet connection required. It includes:

- **Page 1 — Home & 3D Campus Scanner:** Procedural 40-channel WebGL point-cloud hero (`window.CampusScan`) with drag-to-orbit, sweeping safety-orange beam, active ticket bounding boxes, live ticker, snapshot KPIs, and workflow overview.
- **Page 2 — Interactive 2D Campus Map:** Clickable zone blueprint (Academic Blocks A & B, Computer Lab 1, Library Wing, Block B Washroom, Drinking Point) showing live open ticket counts.
- **Page 3 — Public Ticket Tracker:** Search any ticket ID without logging in, inspect its timeline, and click **▲ Me Too** to upvote pressing issues.
- **Page 4 — Departments & SLA Directory:** Contact info, hours, scope, and response-time SLAs for all 6 campus maintenance units.
- **Page 5 — Campus Analytics Hub:** Live bar charts by Category, Status, Priority, Department Workload, and Monthly Volume + CSV export.
- **Page 6 — Help & FAQ:** Interactive accordion guide for demo and exhibition use.
- **Page 7 — Authentication:** Role-separated Student and Admin sign-in screens + local Student registration.
- **Page 8 — Student Portal:** Personal KPI dashboard, complaint submission form (with priority, zone, and locally compressed photo upload), and history table.
- **Page 9 — Admin Command Center:** Multi-filter queue (ID/location, category, status, priority), department dispatch, status updates, student-visible remarks, CSV export, and **Reset Demo Data**.
- **Extra Utilities:** Sticky top navigation bar, **Ctrl + K / Cmd + K** Command Palette, and slide-over ticket timeline drawer.

---

## 2. Quick Start & Demo Accounts

1. Open `index.html` (renamed from `Smart_HelpDesk_9Page.html`) in any modern browser, **or** deploy it directly to GitHub Pages.
2. Use the built-in local accounts:

| Role | Email | Password | Notes |
| --- | --- | --- | --- |
| **Student** | `student@demo.in` | `student123` | Pre-loaded with sample complaints |
| **Student 2** | `student2@demo.in` | `student123` | Second demo student account |
| **Admin** | `admin@demo.in` | `admin123` | Full queue & department management |

> **Note:** Because the current prototype uses browser `localStorage`, data is isolated to each browser/device. Use **Reset Demo Data** in the footer or Admin portal to restore defaults anytime.

---

## 3. Deploying Live on GitHub Pages

1. Rename `Smart_HelpDesk_9Page.html` to **`index.html`**.
2. Create a new **Public** repository on GitHub (e.g., `smart-helpdesk`).
3. Click **Add file → Upload files**, upload `index.html` and this `README.md`, and click **Commit changes**.
4. Go to **Settings → Pages → Build and deployment**:
   - Source: `Deploy from a branch`
   - Branch: `main` / `/ (root)`
   - Click **Save**.
5. After 1–2 minutes, your site will be live at `https://<your-username>.github.io/smart-helpdesk/`.

---

## 4. Roadmap: Adding a Real Backend & Connecting to the Cloud

To turn this local prototype into a live, multi-user university system where students and admins share real-time data across devices, replace the local storage helpers (`getTickets()`, `saveTickets()`, `getUsers()`, `saveUsers()`) with a cloud backend.

The **original project proposal** recommends **Firebase (Authentication + Cloud Firestore)** for zero/low-cost academic deployment. Below is the complete architecture, database schema, security rules, and integration blueprint.

### Architecture Overview

```text
[ Browser Frontend (HTML/CSS/JS) ]
         │
         ├──► Firebase Authentication   (Email/Password login + role claims)
         │
         └──► Cloud Firestore           (Central NoSQL database + Security Rules)
                   ├── users/{uid}
                   ├── tickets/{ticketId}
                   │     └── history/{eventId}
                   ├── departments/{deptId}
                   └── counters/tickets
```

---

## 5. Cloud Firestore Database Schema

### 5.1 `users` Collection
**Document ID:** Firebase Auth `uid`

| Field | Type | Description |
| --- | --- | --- |
| `uid` | `string` | Matches Firebase Auth user ID |
| `name` | `string` | Full name (e.g., `"Aamir Wani"`) |
| `email` | `string` | University/student email |
| `roll` | `string` | Enrollment / Roll number (e.g., `"24170145124"`) |
| `dept` | `string` | Academic department or `"Estate & Maintenance"` |
| `role` | `string` | `"student"` or `"admin"` (used by Security Rules) |
| `createdAt` | `timestamp` | Account creation time |

### 5.2 `tickets` Collection
**Document ID:** Unique ticket ID (e.g., `"HD-2026-001"`)

| Field | Type | Description |
| --- | --- | --- |
| `id` | `string` | Human-readable unique ID (`HD-YYYY-NNN`) |
| `cat` | `string` | Category (Water Supply, Washroom Cleanliness, etc.) |
| `zone` | `string` | Map zone key (`blockA`, `lab`, `blockB`, `washroom`, `water`, `library`) |
| `loc` | `string` | Specific room/floor location |
| `priority` | `string` | `"Low"` \| `"Normal"` \| `"High"` \| `"Urgent"` |
| `desc` | `string` | Detailed complaint description (min 15 chars) |
| `status` | `string` | `"Submitted"` \| `"Under Review"` \| `"In Progress"` \| `"Resolved"` |
| `dept` | `string` | Assigned unit (`"Unassigned"`, `"Electrical"`, `"IT Services"`, etc.) |
| `createdByUid` | `string` | Firebase Auth `uid` of the student who submitted it |
| `createdByEmail` | `string` | Email of the submitting student |
| `upvotes` | `number` | Community "Me Too" upvote count |
| `photoDataUrl` | `string` | Optional compressed JPEG base64 string (kept small for free tier) or Cloud Storage URL |
| `createdAt` | `timestamp` | Server timestamp of submission |
| `updatedAt` | `timestamp` | Server timestamp of last status change |

#### Subcollection: `tickets/{ticketId}/history`
Stores an immutable audit trail of every status change and admin remark.

| Field | Type | Description |
| --- | --- | --- |
| `status` | `string` | Status set at this step |
| `note` | `string` | Admin remark or automatic assignment message |
| `updatedBy` | `string` | UID or display name of the person who made the update |
| `createdAt` | `timestamp` | Server timestamp of this event |

### 5.3 `departments` Collection (Optional Lookup)
**Document ID:** `deptId` (e.g., `electrical`, `it_services`)
- `name`: `string`
- `slaHours`: `number` (e.g., `12`, `24`, `48`)
- `ext`: `string`
- `email`: `string`
- `hours`: `string`
- `scope`: `string`

### 5.4 `counters/tickets` Document
Used inside a Firestore **Transaction** so two students submitting at the same second never get the same ticket ID:
```json
{
  "year": 2026,
  "lastNumber": 6
}
```

---

## 6. How to Connect Firebase (Step-by-Step)

### Step 1: Create the Firebase Project
1. Go to the [Firebase Console](https://console.firebase.google.com/) and create a project (e.g., `smart-helpdesk-zakura`).
2. Enable **Authentication → Sign-in method → Email/Password**.
3. Enable **Firestore Database → Create database** (choose a nearby region such as `asia-south1 (Mumbai)` and start in **Production mode**).
4. In **Project Settings → Your apps → Web (`</>`)**, register your app and copy the `firebaseConfig` object.

### Step 2: Add Firebase SDK to `index.html`
Create a `firebase-config.js` file (or place inside a `<script type="module">` tag):

```javascript
import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.0/firebase-app.js";
import { getAuth } from "https://www.gstatic.com/firebasejs/10.12.0/firebase-auth.js";
import { getFirestore } from "https://www.gstatic.com/firebasejs/10.12.0/firebase-firestore.js";

const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT.firebaseapp.com",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_PROJECT.appspot.com",
  messagingSenderId: "YOUR_SENDER_ID",
  appId: "YOUR_APP_ID"
};

export const app = initializeApp(firebaseConfig);
export const auth = getAuth(app);
export const db = getFirestore(app);
```

### Step 3: Enforce Role-Based Access with Firestore Security Rules
In **Firestore Database → Rules**, paste these rules so students can only read/create their own tickets while only admins can assign departments or change statuses:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    function isSignedIn() {
      return request.auth != null;
    }
    function isAdmin() {
      return isSignedIn() &&
        get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role == 'admin';
    }

    match /users/{uid} {
      allow read: if isSignedIn() && (request.auth.uid == uid || isAdmin());
      allow create: if isSignedIn() && request.auth.uid == uid
                    && request.resource.data.role == 'student';
      allow update: if isAdmin();
    }

    match /tickets/{ticketId} {
      allow read: if isAdmin() ||
                  (isSignedIn() && resource.data.createdByUid == request.auth.uid);
      allow create: if isSignedIn()
                    && request.resource.data.createdByUid == request.auth.uid
                    && request.resource.data.status == 'Submitted';
      allow update, delete: if isAdmin();

      match /history/{eventId} {
        allow read: if isAdmin() ||
          get(/databases/$(database)/documents/tickets/$(ticketId)).data.createdByUid == request.auth.uid;
        allow write: if isAdmin() ||
          (isSignedIn() && request.resource.data.status == 'Submitted');
      }
    }

    match /counters/{docId} {
      allow read, write: if isSignedIn();
    }
  }
}
```

### Step 4: Replace Local Functions with Firestore Calls
Map the existing local storage layer in `index.html` to Firestore:

| Existing Local Function | Cloud Firestore Replacement |
| --- | --- |
| `getUsers()` / `authForm` | `signInWithEmailAndPassword()` & `createUserWithEmailAndPassword()` + `setDoc(doc(db, 'users', uid), ...)` |
| `getTickets()` | `getDocs(query(collection(db, 'tickets'), ...))` or real-time `onSnapshot()` |
| `newTicketForm` submit | `runTransaction()` to increment `counters/tickets`, generate `HD-YYYY-NNN`, and `setDoc()` ticket + initial history entry |
| `updateTicketForm` submit | `updateDoc(doc(db, 'tickets', id), { dept, status, updatedAt })` + `addDoc()` into `history` subcollection |
| Upvote button (`data-upvote`) | `updateDoc(doc(db, 'tickets', id), { upvotes: increment(1) })` |

### Step 5: Promote Your First Admin Account
1. Register normally through the web app (or add a user in **Firebase Console → Authentication**).
2. In **Firestore → `users/{uid}`**, change the `role` field from `"student"` to `"admin"`.

---

## 7. Alternative Cloud Backend Option (REST API)
If you prefer a traditional backend instead of Firebase (useful for backend/cloud engineering portfolios):
- **API:** Node.js (Express) or AWS **API Gateway + Lambda** exposing stateless REST endpoints:
  - `POST /api/auth/register` & `POST /api/auth/login` (JWT auth)
  - `GET /api/tickets` (filtered by student UID or all for admin)
  - `POST /api/tickets` (creates ticket + generates ID)
  - `PATCH /api/tickets/:id` (admin-only department/status update)
  - `POST /api/tickets/:id/upvote`
- **Database:** PostgreSQL / Supabase or AWS **DynamoDB**.
- **Frontend:** Replace `localStorage` calls with `fetch('https://your-api-domain/api/...')`.

---

## 8. Limitations & Ethical Notes
- This is an **academic exhibition prototype** built with illustrative sample data.
- Smart HelpDesk records, routes, and tracks complaints—it does not guarantee physical repairs without institutional maintenance staff and approval.
- Any real university deployment must follow institutional data-protection policies, keep only authorized admin accounts, and avoid storing sensitive personal information unnecessarily.
