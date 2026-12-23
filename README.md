# SpecSwap

![PWA Ready](https://img.shields.io/badge/PWA-Ready-blue) ![Firebase](https://img.shields.io/badge/Backend-Firebase%20Firestore-orange) ![Deployment](https://img.shields.io/badge/Hosted%20on-Vercel-black)

**SpecSwap** is a lightweight Progressive Web App (PWA) designed for buying, selling, and discovering eyewear and frames locally. Built with a mobile-first approach, it runs directly in the browser and can be installed on Android and desktop devices as an app.

**Live Demo:** <https://specswap.vercel.app>

---

## Features

* **Mobile-First PWA:** Installable via "Add to Home Screen" with offline asset caching powered by a service worker.
* **Shared Listings:** Real-time eyewear listing storage powered by Firebase Firestore.
* **Zero-Build Architecture:** Pure HTML, CSS, JavaScript, and web manifest—fast to load, easy to deploy, and simple to maintain.
* **Privacy Ready:** Includes a dedicated `privacy.html` page for web and app store compliance.

---

## Project Structure

```text
├── index.html           # Main application UI and logic
├── firebase-config.js   # Client-side Firebase configuration
├── manifest.json        # PWA metadata, theme, and install settings
├── sw.js                # Service worker for offline/asset caching
├── privacy.html         # Privacy policy page
├── icon.svg             # Scalable vector app icon
├── icon-192.png         # 192×192 PWA icon
├── icon-512.png         # 512×512 PWA icon
└── README.md            # Project documentation
```

---

## Tech Stack

* **Frontend:** HTML5, CSS3, Vanilla JavaScript
* **Database:** Firebase Firestore (Web SDK)
* **App Platform:** Progressive Web App (Web App Manifest + Service Worker)
* **Hosting:** Vercel (with GitHub auto-deploys)

---

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/<your-username>/specswap.git
cd specswap
```

### 2. Configure Firebase

1. Create a project in the [Firebase Console](https://console.firebase.google.com/).
2. Navigate to **Build → Firestore Database → Create database** (select **Production mode** and a nearby region such as `asia-south1`).
3. In the **Rules** tab, publish the following starter rules:

```firestore
rules_version = '2';
service cloud.firestore {
  match /databases/{db}/documents {
    match /listings/{id} {
      allow read: if true;
      allow create: if request.resource.size < 1000000;
      allow update: if request.resource.data.diff(resource.data).affectedKeys().hasOnly(['reports']);
      allow delete: if true;
    }
  }
}
```

> **Security Note:** App-level PIN checks protect deletion in the UI, but they do not replace server-side authorization. Before scaling publicly, integrate **Firebase Authentication** and restrict the `delete` rule to authenticated owners.

4. Register a **Web App** in **Project settings → Your apps** and update `firebase-config.js` with your project credentials.

### 3. Run Locally

Because this is a static PWA, serve the folder over a local HTTP server (avoid opening `index.html` via `file://` so the service worker registers properly):

```bash
# Using Python
python -m http.server 8000

# Or using Node.js
npx serve .
```

Then open `http://localhost:8000` in your browser.

---

## Deployment

### Web (Vercel)

Push your changes to the `main` branch on GitHub. With Vercel connected to this repository (Root Directory left blank), deployments update [specswap.vercel.app](https://specswap.vercel.app) automatically.

### Android (Google Play via PWABuilder)

1. Open [pwabuilder.com](https://www.pwabuilder.com/) and enter `https://specswap.vercel.app`.
2. Choose **Package for stores → Android** to generate the `.aab` bundle.
3. Back up your signing key securely.
4. Upload the `.aab` to the [Google Play Console](https://play.google.com/console), add store assets, and link your privacy policy (`https://specswap.vercel.app/privacy.html`).

---

## License

This project is open for personal and educational viewing. Replace this line with an `MIT` license if you want others to fork and reuse the code freely.