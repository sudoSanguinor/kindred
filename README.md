# Kindred — Our Jar of Notes

A private, real-time web app for two partners to share compliments, appreciations, and quick notes from any device. Built as a single static `index.html` hosted on **GitHub Pages** and backed by **Firebase Authentication (Google Sign-In)** and **Cloud Firestore**.

## Features

- **Instant Compliment Composer:** Send notes tagged by category (`Sweet`, `Funny`, `Proud of You`, `Thank You`, `Spicy/Cute`) with mood color accents.
- **Real-Time Sync:** Notes appear immediately across both devices with floating toast notifications.
- **Filtered Feed & Favorites:** Browse **All Notes**, **For Me**, **From Me**, and **Favorites**, heart your favorites, and delete your own notes.
- **Pull from the Jar:** Randomly draw a past note whenever you want a quick pick-me-up.
- **Strict Two-Person Access:** Locked down server-side via Google Sign-In and Firestore Security Rules.

## Architecture & Security

Even though the frontend lives on a public GitHub Pages URL and includes the Web `firebaseConfig`, **no data is exposed**:

- Firebase Web `apiKey` values identify the project—they are not secret admin credentials.
- Access is strictly enforced **server-side by Cloud Firestore Security Rules**, which require a verified Google account matching one of two hardcoded email addresses. Anyone else receives `permission-denied`.
- No service account keys, OAuth secrets, or notes are ever stored in this repository.

## Setup

### 1. Firebase Project
1. Create a project in the [Firebase Console](https://console.firebase.google.com/) and register a **Web app (`</>`)**.
2. Copy the `firebaseConfig` object and paste it into the `<script type="module">` block at the top of `index.html`.

### 2. Google Sign-In
1. Go to **Build → Authentication → Sign-in method** and enable **Google**.
2. Under **Authentication → Settings → Authorized domains**, add your GitHub Pages root domain (e.g., `sudosanguinor.github.io` — no `https://` or repo path).

### 3. Firestore Database & Security Rules
1. Go to **Build → Firestore Database**, create a database in **production mode**, and open the **Rules** tab.
2. Publish the following rule with your two lowercase Gmail addresses:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /compliments/{docId} {
      allow read, write: if request.auth != null
        && request.auth.token.email_verified == true
        && request.auth.token.email in [
          'your.email@gmail.com',
          'her.email@gmail.com'
        ];
    }
  }
}