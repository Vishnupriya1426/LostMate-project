# 🚀 LostMate - Development Guide

## Quick Start (Auto-Reload Development)

### **Run the Development Server**

1. **Open Terminal/PowerShell** in your project folder:

   ```powershell
   cd d:\lostmate
   ```

2. **Start the development server:**

   ```powershell
   npm run dev
   ```

3. **Open your browser** and go to:

   ```
   http://localhost:3000
   ```

4. **That's it!** 🎉
   - The page will **automatically reload** when you save any file
   - Just like VS Code Live Server!

---

## 📝 Development Workflow

### **Making Changes**

1. **Edit any file** in VS Code (HTML, CSS, JS)
2. **Press Ctrl+S** to save
3. **Browser automatically refreshes** - no manual reload needed!

### **Stopping the Server**

- Press **Ctrl+C** in the terminal to stop the server

### **Restarting the Server**

- Just run `npm run dev` again

---

## 🔥 Firebase Configuration (When Ready)

When you're ready to connect Firebase:

1. **Get your Firebase config** from Firebase Console
2. **Open:** `d:\lostmate\js\firebase-config.js`
3. **Replace** the placeholder values with your real Firebase config
4. **Save** the file
5. **Browser auto-refreshes** with Firebase connected!

---

## 🌐 Deploy to Firebase Hosting (Optional)

When you want to deploy your app online:

```powershell
# Install Firebase CLI (one time only)
npm install -g firebase-tools

# Login to Firebase
firebase login

# Deploy
firebase deploy
```

---

## 💡 Tips

- **Auto-reload works for:**

  - HTML files (index.html, login.html, etc.)
  - CSS files (css/styles.css)
  - JavaScript files (js/\*.js)

- **If auto-reload stops working:**

  - Stop the server (Ctrl+C)
  - Run `npm run dev` again

- **Multiple browsers:**
  - You can open http://localhost:3000 in multiple browsers
  - All will auto-reload when you save files

---

## 🎯 Current Status

✅ **Live Server with Auto-Reload** - Running on http://localhost:3000
✅ **Premium UI** - Glassmorphism design
✅ **Responsive** - Works on mobile, tablet, desktop
⏳ **Firebase** - Ready to connect (just update firebase-config.js)

---

**Happy Coding! 🚀**
