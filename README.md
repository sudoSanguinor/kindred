# Kindred — Our Jar of Notes

A private, real-time web app for two partners to share compliments, appreciations, and quick notes from any device. Built as a single static `index.html` hosted on **GitHub Pages** and backed by **Firebase Authentication (Google Sign-In)** and **Cloud Firestore**.

## Features

- **Instant Compliment Composer:** Send notes tagged by category (`Sweet`, `Funny`, `Proud of You`, `Thank You`, `Spicy/Cute`).
- **Real-Time Sync & Alerts:** Notes appear immediately across both devices with an unread **For Me** badge, floating toast notifications, a subtle Web Audio chime, and optional browser notifications.
- **Hearts:** Heart any note. Both of you see the count update live.
- **Comments:** Leave comments directly on any compliment.
- **Mood Colors:** Give each note a soft card color.
- **Pull from the Jar:** Draw a random note when you need a reminder.
- **Filtered Feed:** Browse **All Notes**, **For Me**, **From Me**, and **Hearted** notes, and delete your own notes when needed.
- **One-Time "What's New" Modal:** Automatically shows release notes once per user after an update is deployed, then stays hidden until the next version bump.
- **Strict Two-Person Access:** Locked down server-side via Google Sign-In and Firestore Security Rules.

## Architecture & Security

Even though the frontend lives on a public GitHub Pages URL and includes the Web `firebaseConfig` inside `<script type="module">`, **no data is exposed**:

- Firebase Web `apiKey` values identify the project—they are not secret admin credentials.
- Access is strictly enforced **server-side by Cloud Firestore Security Rules**, which require a verified Google account matching one of two hardcoded email addresses. Anyone else receives `permission-denied`.
- No service account keys, OAuth secrets, or notes are ever stored in this repository.

> **Note on Notifications:** In-app toasts, the unread badge, chime, and browser `Notification` alerts work while the tab/PWA is open. True background lock-screen push notifications (when both phones are closed) require a backend sender such as Firebase Cloud Messaging with a Cloud Function.

## Setup

### 1. Firebase Project
1. Create a project in the [Firebase Console](https://console.firebase.google.com/) and register a **Web app (`</>`)**.
2. Copy the `firebaseConfig` object and paste it into the `<script type="module">` block inside `index.html`.

### 2. Google Sign-In
1. Go to **Build → Authentication → Sign-in method** and enable **Google**.
2. Under **Authentication → Settings → Authorized domains**, add your GitHub Pages root domain (e.g., `sudosanguinor.github.io` — no `https://` or repo path).

### 3. Firestore Database & Security Rules
1. Go to **Build → Firestore Database**, create a database in **production mode**, and open the **Rules** tab.
2. Publish the following rules with your two lowercase Gmail addresses:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /compliments/{docId} {
      allow read: if isPartner();
      allow create: if isPartner()
        && request.resource.data.authorEmail == request.auth.token.email;
      allow update: if isPartner()
        && request.resource.data.diff(resource.data).affectedKeys().hasOnly(['likes']);
      allow delete: if isPartner()
        && resource.data.authorEmail == request.auth.token.email;

      match /comments/{commentId} {
        allow read: if isPartner();
        allow create: if isPartner()
          && request.resource.data.authorEmail == request.auth.token.email;
        allow delete: if isPartner()
          && resource.data.authorEmail == request.auth.token.email;
      }
    }

    function isPartner() {
      return request.auth != null
        && request.auth.token.email_verified == true
        && request.auth.token.email in [
          'your.email@gmail.com',
          'her.email@gmail.com'
        ];
    }
  }
}
```

The `update` rule only lets hearts change, so neither partner can edit the text of a note after it is sent. Changing the rules in this README does not change your live project: publish them in the Firebase Console.
