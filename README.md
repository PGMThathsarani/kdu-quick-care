# KDU QuickCare

A campus health web app that connects students with doctors at General Sir John Kotelawala Defence University (KDU). Students can find a doctor, chat with them and request an appointment. Doctors can reply and approve or reject requests.

![QuickCare home page](docs/home.jpg)

## Features

**Students**

- Search for doctors by name, email or specialization
- Start a chat with a doctor and send messages in real time
- Request an appointment with a title, description and date
- See their appointments update live as pending, approved or rejected
- Get a notification when a doctor approves or rejects a request

**Doctors**

- See their student chats in one place and reply in real time
- View pending and approved appointments, and approve or reject requests
- Get a notification when a student requests an appointment

**Accounts**

- Email and password login with Firebase Authentication
- The sign-up form accepts only `@kdu.ac.lk` email addresses
- Students and doctors have separate dashboards, protected by role

## Built with

| Area | Tools |
| --- | --- |
| Interface | React 19, Vite, Tailwind CSS, shadcn/ui, Radix UI |
| Routing | React Router |
| State | Zustand |
| Login and data | Firebase Authentication, Cloud Firestore |

## How it works

There is no separate server. The React app talks directly to Firebase.

- **Live updates:** chats, appointments and notifications use Firestore `onSnapshot` listeners, so new data appears without a page refresh.
- **Roles:** each user has a `role` in the `Users` collection. `ProtectedRoute` checks it before showing a page.

| Firestore collection | What it stores |
| --- | --- |
| `Users` | Name, email, role and doctor specialization |
| `chats` | One document for each student and doctor pair, with a `messages` subcollection |
| `Appointments` | Appointment requests and their status |
| `notifications` | Alerts for doctors about new requests, and for students about decisions |

## Run it locally

You need [Node.js](https://nodejs.org) 20.19 or newer (or 22.12 or newer) and a [Firebase](https://firebase.google.com) project with Email/Password sign-in and Cloud Firestore turned on.

1. Clone the project and install the packages:

   ```bash
   git clone https://github.com/PGMThathsarani/kdu-quick-care.git
   cd kdu-quick-care
   npm install
   ```

2. Create a file named `.env.local` in the project folder with your Firebase settings:

   ```
   VITE_FIREBASE_API_KEY=
   VITE_FIREBASE_AUTH_DOMAIN=
   VITE_FIREBASE_PROJECT_ID=
   VITE_FIREBASE_STORAGE_BUCKET=
   VITE_FIREBASE_MESSAGING_SENDER_ID=
   VITE_FIREBASE_APP_ID=
   ```

3. Start the app:

   ```bash
   npm run dev
   ```

This repository does not include Firestore security rules. Add your own before using the app with real data.

## Not finished yet

These pages show the design but do not save anything:

- **Emergency:** shows the student's location on a map, but does not send it, and the arrival time is a sample
- **Reports:** uses sample files and does not upload
- **Rate us:** does not send the feedback

## My part

This was a team project. I built the frontend and connected it to Firebase.

[Maneesha Thathsarani](https://pgmthathsarani.github.io/portfolio/)
