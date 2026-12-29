# KrishiMitra

A smart agriculture monitoring dashboard built with **HTML**, **CSS**, **JavaScript**, **Chart.js**, **SweetAlert2**, and **Firebase Realtime Database**, deployed on **Vercel**.

- **Live Demo:** [krishi-mitra-beige.vercel.app](https://krishi-mitra-beige.vercel.app)

## Features

- Single-page web dashboard powered by **Firebase Realtime Database**
- Real-time data visualization using **Chart.js**
- Interactive alerts and notifications via **SweetAlert2**
- Deployed as a static SPA with Vercel rewrites (`vercel.json`)

## Tech Stack

- **Frontend:** HTML5, CSS3, JavaScript
- **Data / Backend:** Firebase JS SDK (v8.10.1) Realtime Database
- **Libraries:** Chart.js, SweetAlert2
- **Hosting:** Vercel

## Project Structure

```text
KrishiMitra/
├── index.html      # Complete dashboard UI and Firebase integration
├── favicon.png     # Site favicon
└── vercel.json     # SPA rewrite rules for Vercel
```

## Run Locally

No build step is required.

1. Clone the repository:
   ```bash
   git clone https://github.com/Vanshbansal-7/KrishiMitra.git
   cd KrishiMitra
   ```
2. Open `index.html` in a modern web browser (internet connection required for Firebase and CDN libraries).

## Security Note

This app uses the client-side Firebase Web SDK configuration inside `index.html`. Ensure your **Firebase Realtime Database Security Rules** properly restrict read and write permissions in the Firebase Console.
