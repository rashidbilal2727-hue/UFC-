# ClipForge GitHub Pages Starter

This repository contains the **frontend only** for ClipForge.

## What works on GitHub Pages
- Dark transparent liquid-glass interface
- Video URL field
- Local video file selection and preview
- Select 1–10 Shorts
- Select clip style and output aspect ratio
- Ad placement placeholder

## What does NOT work yet
GitHub Pages is static hosting. It cannot run FFmpeg, download/process YouTube videos, run AI analysis, store generated clips, or keep API secrets safe. The Generate action will clearly tell you when no backend is configured.

## Publish on GitHub Pages
1. Create a GitHub account and a new public repository named `clipforge`.
2. Upload `index.html`, `privacy.html`, `terms.html`, and this README.
3. Open repository **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose branch `main`, folder `/ (root)`, then Save.
6. Wait for GitHub Pages to publish and open the URL shown there.

## Connect a backend later
1. Deploy a backend server separately (for example, on a suitable app-hosting provider).
2. The backend must implement `POST /api/jobs` and accept either:
   - JSON: `{ "source_url": "...", "count": 3, "format": "9:16", "style": "auto" }`
   - multipart form-data: `video` file plus `count`, `format`, `style`.
3. The backend should return JSON such as `{ "job_id": "abc123", "message": "Job queued" }`.
4. Set CORS on the backend to allow your GitHub Pages domain.
5. In `index.html`, set `const API_BASE = "https://your-backend-domain";`
6. Never place private AI/API keys in `index.html` or any public GitHub repository.

## Important YouTube note
Do not assume any public YouTube URL can be downloaded. Process only content you own or are authorized to use, and use an authorized source/import method that complies with platform terms.

## Ads and Premium
The ad box is only a placeholder, not a live ad. Add an ad provider only after approval and policy review. Premium payments, account access, usage limits, and credit checks must be implemented on the backend; hiding an ad in frontend code is not a secure subscription system.
