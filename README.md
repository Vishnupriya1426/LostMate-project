# LostMate - AI Powered Lost & Found System

## Overview

LostMate is a dynamic, Firebase-ready web application designed to help users recover lost items. It leverages **TensorFlow.js** for image recognition and **Fuse.js** for fuzzy text matching to connect "Lost" reports with "Found" items efficiently.

## Features

- **AI-Powered Matching**: Uses MobileNet (TensorFlow.js) to compare image similarity.
- **Smart Text Search**: Fuse.js integration for typo-tolerant keyword matching.
- **Firebase Backend**:
  - **Authentication**: Google & Email/Password login.
  - **Firestore**: Real-time database for items and users.
  - **Storage**: Secure image hosting.
- **Responsive UI**: Glassmorphism design, mobile-first, and accessible.
- **Privacy Focused**: Contact details are only revealed on potential matches.

## Setup & Deployment

### 1. Prerequisites

- Node.js & npm installed.
- A Firebase Project created in the [Firebase Console](https://console.firebase.google.com/).
- Firebase CLI installed: `npm install -g firebase-tools`

### 2. Configuration

1.  Open `js/firebase-config.js`.
2.  Replace the placeholder values with your actual Firebase configuration (found in Project Settings > General > Your apps > SDK setup and configuration).
    ```javascript
    export const FIREBASE_CONFIG = {
      apiKey: "AIzaSy...",
      authDomain: "your-project.firebaseapp.com",
      projectId: "your-project",
      storageBucket: "your-project.appspot.com",
      messagingSenderId: "...",
      appId: "...",
    };
    ```
3.  Open `.firebaserc` and replace `YOUR_PROJECT_ID` with your actual project ID.

### 3. Local Development

1.  Login to Firebase:
    ```bash
    firebase login
    ```
2.  Start the local server:
    ```bash
    firebase serve
    # OR
    npx serve .
    ```
3.  Open `http://localhost:5000` (or the port shown).

### 4. Deployment

To deploy the application to Firebase Hosting:

```bash
firebase deploy --only hosting,firestore,storage
```

**Note:** The first time you deploy, ensure you have enabled **Authentication**, **Firestore**, and **Storage** in your Firebase Console.

## Data Flow

1.  **User A (Finder)** finds an item (e.g., a Blue Backpack).
2.  User A logs in and posts the item on the **"I Found Something"** page.
    - Image is analyzed client-side (TensorFlow.js) to create an embedding vector.
    - Image is uploaded to Firebase Storage.
    - Item details + embedding are stored in Firestore.
3.  **User B (Owner)** visits **"I Lost Something"** page.
4.  User B enters details (and optionally uploads a reference photo).
5.  The system queries Firestore for candidates (filtered by date/location).
6.  Client-side logic calculates a match score based on:
    - **Image Similarity (50%)**
    - **Text Match (30%)**
    - **Location Distance (12%)**
    - **Date Proximity (8%)**
7.  User B sees a list of matches.
8.  User B clicks **"Email Owner"** or **"Call Owner"** to contact User A.

## Developer Notes

- **Firestore Costs**: This app performs client-side ranking. It fetches candidate items (limit 100-200) and ranks them locally. For large-scale production, consider server-side vector search (e.g., Pinecone or Firebase Extensions).
- **Document Size**: Image embeddings are arrays of ~1024 floats. This adds size to Firestore documents. Be mindful of the 1MB document limit.
- **Security**: `firestore.rules` are provided as a starter. Review and tighten them for production.

## License

MIT
