# 🔥 Firebase Setup Guide for LostMate

This guide will walk you through setting up Firebase for the LostMate project step-by-step.

---

## 📋 Prerequisites

- A Google account (Gmail)
- The LostMate project files on your computer

---

## Part 1: Create Firebase Account & Project

### Step 1: Go to Firebase Console

1. Open your browser and go to: **https://console.firebase.google.com/**
2. Click **"Get Started"** or **"Go to Console"**
3. Sign in with your Google account

### Step 2: Create a New Project

1. Click **"Add project"** (or **"Create a project"**)
2. **Project Name**: Enter `LostMate` (or any name you prefer)
3. Click **"Continue"**
4. **Google Analytics**:
   - You can toggle this OFF for now (not required for this project)
   - Or keep it ON if you want analytics
5. Click **"Create project"**
6. Wait for the project to be created (takes ~30 seconds)
7. Click **"Continue"** when ready

---

## Part 2: Enable Required Services

### Step 3: Enable Authentication

1. In the left sidebar, click **"Build"** → **"Authentication"**
2. Click **"Get started"**
3. Go to the **"Sign-in method"** tab
4. Enable **Email/Password**:
   - Click on **"Email/Password"**
   - Toggle **"Enable"** to ON
   - Click **"Save"**
5. Enable **Google Sign-In**:
   - Click on **"Google"**
   - Toggle **"Enable"** to ON
   - Enter a **Project support email** (your email)
   - Click **"Save"**

### Step 4: Enable Firestore Database

1. In the left sidebar, click **"Build"** → **"Firestore Database"**
2. Click **"Create database"**
3. **Security Rules**: Select **"Start in test mode"** (we'll update rules later)
4. Click **"Next"**
5. **Location**: Choose a location close to you (e.g., `us-central`, `asia-south1`)
6. Click **"Enable"**
7. Wait for the database to be created

### Step 5: Enable Storage

1. In the left sidebar, click **"Build"** → **"Storage"**
2. Click **"Get started"**
3. **Security Rules**: Click **"Next"** (accept default test mode)
4. **Location**: Use the same location as Firestore
5. Click **"Done"**

---

## Part 3: Get Your Firebase Configuration

### Step 6: Register Your Web App

1. In the Firebase Console, go to **Project Overview** (home icon in sidebar)
2. Under **"Get started by adding Firebase to your app"**, click the **Web icon** `</>`
3. **App nickname**: Enter `LostMate Web App`
4. **Firebase Hosting**: Check the box ✅ "Also set up Firebase Hosting"
5. Click **"Register app"**
6. You'll see a code snippet with your Firebase configuration. **KEEP THIS PAGE OPEN!**

### Step 7: Copy Your Firebase Config

You'll see something like this:

```javascript
const firebaseConfig = {
  apiKey: "AIzaSyXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",
  authDomain: "lostmate-xxxxx.firebaseapp.com",
  projectId: "lostmate-xxxxx",
  storageBucket: "lostmate-xxxxx.appspot.com",
  messagingSenderId: "123456789012",
  appId: "1:123456789012:web:abcdef1234567890",
  measurementId: "G-XXXXXXXXXX",
};
```

**COPY ALL THE VALUES** (we'll paste them in the next step)

---

## Part 4: Configure Your LostMate Project

### Step 8: Update firebase-config.js

1. Open your project folder: `d:\lostmate`
2. Navigate to: `js\firebase-config.js`
3. Open the file in your code editor
4. **REPLACE** the placeholder values with your actual Firebase config:

**BEFORE:**

```javascript
export const FIREBASE_CONFIG = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT.firebaseapp.com",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_PROJECT.appspot.com",
  messagingSenderId: "SENDER_ID",
  appId: "APP_ID",
  measurementId: "G-XXXX",
};
```

**AFTER** (example with your real values):

```javascript
export const FIREBASE_CONFIG = {
  apiKey: "AIzaSyXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",
  authDomain: "lostmate-xxxxx.firebaseapp.com",
  projectId: "lostmate-xxxxx",
  storageBucket: "lostmate-xxxxx.appspot.com",
  messagingSenderId: "123456789012",
  appId: "1:123456789012:web:abcdef1234567890",
  measurementId: "G-XXXXXXXXXX",
};
```

5. **SAVE** the file

### Step 9: Update .firebaserc

1. Open: `d:\lostmate\.firebaserc`
2. **REPLACE** `YOUR_PROJECT_ID` with your actual project ID

**BEFORE:**

```json
{
  "projects": {
    "default": "YOUR_PROJECT_ID"
  }
}
```

**AFTER** (example):

```json
{
  "projects": {
    "default": "lostmate-xxxxx"
  }
}
```

3. **SAVE** the file

---

## Part 5: Deploy Security Rules

### Step 10: Deploy Firestore Rules

1. Open **PowerShell** or **Command Prompt** in your project folder
2. Navigate to your project:

   ```powershell
   cd d:\lostmate
   ```

3. Install Firebase CLI (if not already installed):

   ```powershell
   npm install -g firebase-tools
   ```

4. Login to Firebase:

   ```powershell
   firebase login
   ```

   - A browser window will open
   - Sign in with your Google account
   - Allow Firebase CLI to access your account

5. Initialize Firebase (if needed):

   ```powershell
   firebase init
   ```

   - Use **SPACEBAR** to select: `Firestore`, `Hosting`, `Storage`
   - Press **ENTER**
   - Select your project from the list
   - Accept all defaults (press ENTER for each question)

6. Deploy Firestore and Storage rules:
   ```powershell
   firebase deploy --only firestore:rules,storage:rules
   ```

---

## Part 6: Test Your Setup

### Step 11: Test Locally

1. Make sure your local server is running:

   ```powershell
   npx serve .
   ```

2. Open your browser and go to: **http://localhost:3000**

3. Click **"Login"** and try:

   - **Sign up with Email/Password**
   - **Sign in with Google**

4. If login works, your Firebase is connected! ✅

### Step 12: Deploy to Firebase Hosting (Optional)

1. Build and deploy your app:

   ```powershell
   firebase deploy --only hosting
   ```

2. After deployment, you'll get a URL like:

   ```
   https://lostmate-xxxxx.web.app
   ```

3. Open that URL in your browser to see your live app!

---

## 🎯 Summary of Files You Modified

| File                    | What to Change                                           | Example                       |
| ----------------------- | -------------------------------------------------------- | ----------------------------- |
| `js/firebase-config.js` | Replace ALL placeholder values with your Firebase config | `apiKey: "AIzaSy..."`         |
| `.firebaserc`           | Replace `YOUR_PROJECT_ID` with your project ID           | `"default": "lostmate-12345"` |

---

## 🔒 Security Notes

1. **Never commit your API keys to public GitHub repos!**

   - Add `js/firebase-config.js` to `.gitignore` if using Git
   - Or use environment variables for production

2. **Update Firestore Rules for Production:**
   - The current rules are in "test mode" (anyone can read/write)
   - Your `firestore.rules` file has better rules - deploy them with:
     ```powershell
     firebase deploy --only firestore:rules
     ```

---

## 🆘 Troubleshooting

### Issue: "Firebase not defined" error

- **Solution**: Make sure you updated `js/firebase-config.js` with your real config

### Issue: "Permission denied" when uploading images

- **Solution**: Deploy storage rules:
  ```powershell
  firebase deploy --only storage:rules
  ```

### Issue: Login doesn't work

- **Solution**:
  1. Check that Authentication is enabled in Firebase Console
  2. Make sure Email/Password and Google are enabled
  3. Clear browser cache and try again

---

## ✅ Checklist

- [ ] Created Firebase project
- [ ] Enabled Authentication (Email + Google)
- [ ] Enabled Firestore Database
- [ ] Enabled Storage
- [ ] Registered Web App
- [ ] Copied Firebase config to `js/firebase-config.js`
- [ ] Updated `.firebaserc` with project ID
- [ ] Deployed Firestore and Storage rules
- [ ] Tested login locally
- [ ] (Optional) Deployed to Firebase Hosting

---

**You're all set! 🚀 Your LostMate app is now connected to Firebase!**
