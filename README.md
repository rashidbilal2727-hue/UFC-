# ClipForge — Free browser edition

This update keeps the site static-hosting friendly and adds local browser-based clip export.

## What works
- Premium liquid-glass responsive interface for mobile and desktop.
- Import a direct video-file URL (host must allow CORS) or select/drag-and-drop a local video.
- Preview source video and inspect duration/resolution.
- Split the source into 1–10 evenly spaced segments.
- Export each segment as WebM using the browser's MediaRecorder API.
- Preview each result, download clips individually, or package all clips into a ZIP.
- Source video is processed locally in the browser; it is not sent to a ClipForge backend.

## Important limitations (please read)
- This is **not AI highlight detection**. The selected count divides the source video into evenly spaced clips. The mood selector is visual only and does not change the content.
- It does not download YouTube/share-page links. URL import only works for direct video-file URLs from hosts that allow browser CORS access. Otherwise use a local video file you own or are authorized to process.
- Browser/device support varies. Current Chrome desktop is recommended. Android Chrome may work but long/high-resolution videos can run out of memory or take time.
- Export is generally `.webm`, not MP4. Some social platforms may require MP4 conversion in a separate editor.
- ZIP export uses JSZip from jsDelivr. If the CDN cannot load, individual downloads still work.
- This version has no account system, cloud storage, server, payment, or AI API. Do not advertise those features as available.

## Deploy on GitHub Pages
Replace the repository's existing `index.html`, `privacy.html`, and `terms.html` with these files. Keep them at the repository root. Commit changes to the published branch and wait for GitHub Pages to update.

## Security notes
- No API keys or secrets are present in the frontend.
- Do not add private API keys to GitHub Pages.
- Browser-local processing reduces upload exposure, but it is not a substitute for a security audit or a legal review.
