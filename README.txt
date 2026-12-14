ROBLOX AI STUDIO 3.1 — PERSONAL BROWSER VIDEO BUILDER

WHAT'S INCLUDED
- Procedural Three.js 3D town and animated block-style characters.
- Gemini storyboard generation using model discovery instead of hard-coded model IDs.
- Built-in fallback storyboard if AI is unavailable.
- Public Roblox username lookup and avatar thumbnail display.
- Optional Gemini text-to-speech tracks; two preset voices are alternated.
- Captions are composited into the recorded video.
- WebM recording with generated audio tracks when TTS succeeds.
- Optional MP4 conversion in the browser using ffmpeg.wasm.

RUN IT
This app uses JavaScript modules and must be opened from an HTTPS website or a local web server. Do not double-click index.html as file://.

EASIEST ONLINE DEPLOYMENT (GITHUB PAGES)
1. Sign in to GitHub and create a new public repository.
2. Extract this ZIP and upload the contents of the roblox_ai_studio_3_1 folder (index.html and README.txt) to the repository root.
3. In the repository, open Settings > Pages.
4. Under Build and deployment, choose Deploy from a branch, select main and /(root), then Save.
5. Wait for GitHub Pages to publish, then open the website URL it shows.
6. On the website, paste your own Gemini API key and press "Use key this session".
7. Generate a storyboard, then press "Generate AI voice tracks" if your Google project has access to a TTS model.
8. Press "Render video with audio (WebM)". Keep the page open until the download starts.
9. Optionally press "Convert last video to MP4". First use downloads FFmpeg WebAssembly and may take a while. A computer is recommended for long videos.

LOCAL TEST
If using a computer with Python installed, open a terminal in the extracted folder and run:
  python -m http.server 8000
Then visit http://localhost:8000 in Chrome.

API KEY SECURITY
- The key is held in sessionStorage and sent directly from your browser to Google. This is only for personal testing.
- Do not put a shared API key in public website source and do not send your key to anyone.
- Clear the key when using a shared device.
- A production multi-user service needs a secure backend/proxy, authentication, rate limits, abuse protection, and job storage.

HONEST LIMITATIONS
- This is a personal browser-based story-video builder, not a cinematic AI text-to-video model.
- The scene is a procedural 3D block world; characters are block-style rigs, not imported official Roblox avatar meshes.
- Roblox username lookup displays a public avatar thumbnail only. Exact 3D avatar import is not included; Roblox's 3D avatar endpoint is Beta and requires authenticated API access.
- Character motion is procedural and basic, not motion capture or full-body rig animation.
- TTS availability and free-tier eligibility depend on Google's current model access, account verification, and quotas. If TTS is unavailable, video can still be rendered without AI voice.
- Browser recording and MP4 conversion depend on Chrome support, memory, and device performance. A phone may struggle with long MP4 conversion.
- Music, sound-effects library, automatic lip-sync, detailed scene props, and true Roblox animation assets are not included yet.
- GitHub Pages can host the static front-end for free, but it does not provide a secure backend for shared API keys or long-running video jobs.
