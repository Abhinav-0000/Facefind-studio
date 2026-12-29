<<<<<<< HEAD
# FaceFind Studio

**FaceFind Studio** is a client-side AI face recognition web app that scans local photo folders or public Google Drive folders to find photos of a specific person—directly in the browser with no backend uploads.

## Why FaceFind Studio Is Different

Most face-recognition photo finders (Google Photos, Apple Photos, Waldo Photos, Kwikpic, Honcho) rely on **cloud storage and server-side processing**. FaceFind Studio takes a privacy-first, client-side approach:

| Feature | Typical Market Apps (Google Photos, Kwikpic, etc.) | FaceFind Studio |
| :--- | :--- | :--- |
| **Where AI Runs** | On the company's cloud servers | Client-side in your browser (WebGL) |
| **Data Privacy** | Photos are uploaded, indexed, and stored externally | Photos are scanned locally in memory—no upload to a third-party app server |
| **Setup & Lock-in** | Requires account signup, app install, or re-uploading galleries | Zero setup, no account; works on existing Drive links or local folders |
| **Pricing Model** | Subscriptions, storage limits, or per-event fees | Free to host on static platforms (GitHub Pages / Netlify) with zero backend costs |
| **Matching Control** | Black-box algorithm (you can't adjust strictness) | Transparent Euclidean distance slider (`0.40` strict to `0.65` loose) |

### Key Differentiators
- **Zero-Server Privacy:** Runs `ssdMobilenetv1` and `faceRecognitionNet` directly inside the browser using WebGL, so personal or family event photos stay within the user's own browser session.
- **No Migration Required:** Plugs directly into an existing shared public **Google Drive link** or a **local folder**—no moving or re-uploading galleries.
- **Tunable Transparency:** Users can adjust the Euclidean distance threshold (`0.40` strict to avoid lookalikes, `0.65` loose to catch side-profiles or dim lighting).

### Known Trade-offs
- **Large Album Speed:** Because inference uses the user's local device GPU rather than a cloud cluster, scanning thousands of high-resolution photos generally takes longer than pre-indexed cloud services.
- **Session-Based Scanning:** Without persistent caching (such as `IndexedDB`), descriptors are recomputed on page reload.

## Features
- **Privacy-First Client-Side ML:** Runs `ssdMobilenetv1`, 68-point facial landmark alignment, and 128-D face embeddings (`faceRecognitionNet`) inside the browser using `face-api.js` and WebGL.
- **Multi-Angle Reference Matching:** Upload multiple reference photos to build a combined facial signature.
- **Adjustable Strictness:** Tune the Euclidean distance threshold (`0.40` strict to `0.65` loose).
- **Local Folder & Google Drive Support:** Scan local folders offline or connect a public Google Drive folder via Drive API v3.
- **One-Click ZIP Export:** Download all matched photos in a single `.ZIP` archive via JSZip.

## Tech Stack
- HTML5, Tailwind CSS (CDN), Vanilla JavaScript
- `face-api.js` (WebGL-accelerated face detection & recognition)
- Google Drive API v3
- JSZip

## Run Locally
Because browsers block certain features on `file://` URLs, run it with a local server:
1. Open the folder in **VS Code**.
2. Right-click `index.html` and click **Open with Live Server** (or run `python -m http.server 8000` in your terminal and visit `http://localhost:8000`).

## Google Drive Setup (Optional)
1. Set your Google Drive folder sharing to **Anyone with the link can view**.
2. Enable **Google Drive API** in Google Cloud Console and create an API key.
3. Paste the folder URL and API key into the **Google Drive** tab.

## Author
Built by **Abhinav Rai**
=======
# Facefind-studio
Client-side AI face recognition photo finder for local folders and public Google Drive links (WebGL, face-api.js, JSZip).
>>>>>>> 8436fbddd3585957b14dd4a40d0a3582ff493a61

