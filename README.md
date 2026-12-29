# KrishiMitra

> A smart agriculture monitoring web dashboard powered by **HTML5**, **Chart.js**, **SweetAlert2**, and **Firebase Realtime Database**, deployed on **Vercel**.

**Live Demo:** [krishi-mitra-beige.vercel.app](https://krishi-mitra-beige.vercel.app)

---

## Project Overview

KrishiMitra is a lightweight, single-page monitoring dashboard designed to visualize live agricultural data stored in **Firebase Realtime Database** with interactive charts and alerts. It requires no build step and runs directly in the browser or on Vercel.

---

## Key Features

- **Real-Time Firebase Integration** — Connects directly to Firebase Realtime Database (`firebase-app.js` / `firebase-database.js` v8.10.1).
- **Live Data Visualization** — Interactive charts powered by **Chart.js**.
- **Interactive Notifications** — Clean user feedback and alerts via **SweetAlert2**.
- **Zero-Build Deployment** — Deployed directly to Vercel using SPA rewrites in `vercel.json`.

---

## Technology Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | HTML5, CSS3, JavaScript |
| **Backend / Data** | Firebase JS SDK v8.10.1 (Realtime Database) |
| **Visualization & UI** | Chart.js, SweetAlert2 |
| **Hosting** | Vercel (`vercel.json` SPA rewrites) |

---

## Data Flow Architecture

```mermaid
flowchart LR
    Sensor["Field / IoT Data Source"] --> RTDB[("Firebase Realtime Database")]
    RTDB -->|"Live SDK Listener"| App["KrishiMitra Web Dashboard<br/>(index.html)"]
    App --> Charts["Chart.js Visualizations"]
    App --> Alerts["SweetAlert2 Alerts"]
```

---

## Folder Structure

```text
KrishiMitra/
├── index.html      # Complete dashboard UI, styling, Chart.js & Firebase integration
├── favicon.png     # Site icon
├── vercel.json     # Vercel SPA rewrite configuration
├── .gitignore      # Ignores OS/env/Vercel temporary files
└── README.md
```

---

## Installation & How to Run

No package installation or build step is required.

1. **Clone the repository**
   ```bash
   git clone https://github.com/Vanshbansal-7/KrishiMitra.git
   cd KrishiMitra
   ```
2. **Open locally**
   Open `index.html` in any modern web browser (an internet connection is required for Firebase and CDN scripts).

---

## Important Security Note

This app uses the client-side **Firebase Web SDK** inside `index.html`. While Firebase Web API keys are public app identifiers by design, always ensure your **Firebase Realtime Database Security Rules** in the Firebase Console restrict unauthorized reads and writes. Never commit private service-account keys to Git.

---

## Project Status

**Active (Academic / Demo Project)** — Live dashboard deployed on Vercel.

## Future Improvements

- Split CSS and JavaScript out of `index.html` into modular files
- Add Firebase Authentication for write controls
- Include hardware firmware documentation (if pairing with ESP8266/sensors)
- Add UI screenshots and compress `favicon.png`

## Author

- **Vansh Bansal** — [Portfolio](https://the-backstory-portfolio.vercel.app) | [GitHub](https://github.com/Vanshbansal-7) | [LinkedIn](https://www.linkedin.com/in/vansh-bansal0210)
