# Frank Legacy — V1.3.2
A dependency-free, local-first video slideshow editor. No API keys, external services or billing required.

## Run on Windows
Extract the ZIP. Open a terminal in the FrankLegacy folder and run `py -m http.server 8080`. Open http://localhost:8080 in Chrome or Edge. Keep the server running while using the editor. Alternatively deploy the folder to a static HTTPS host. On phones, open the HTTPS address and use the browser's Add to Home Screen / Install option where supported. A local server on a PC is not automatically accessible at localhost on a phone.

## Workflow
Add photographs (each becomes a slide); optionally import audio (each becomes a track). Select a slide in the timeline and edit its caption, duration, fit, motion, transition and effects. Use the arrows or desktop drag-and-drop to reorder. Audio tracks have source trim start/end, timeline offset, gain and fades. Preview excerpts, choose photo-driven, audio-driven or custom duration. Select portrait, landscape or square and export. Use the Save button and download a complete project backup. Restore backups on other devices.

## Export and limitations
Canvas renders at actual selected dimensions: portrait Full HD 1080x1920, landscape 1920x1080, square 1080x1080. Export uses real-time Canvas capture and MediaRecorder; MP4 is attempted when supported, otherwise WebM. Browser codec support, frame rate, actual bitrate and sustained performance depend on device. Keep the tab visible during recording; long exports or 4K can exceed phone memory or drop frames. No guaranteed MP4 conversion or offline deterministic frame-by-frame encoding. The interface shows progress and a downloadable result. This is a functional initial implementation, not a full nonlinear editor: one photo per slide, no video-clip visual track, no keyframes, no automatic ducking, no advanced noise removal, no cloud sync, no built-in audio recordings. Import compatible recordings yourself. Audio extraction from video depends on browser audio decoding support. Text/branding are editable; no logo overlay in this version. Project backups are JSON with base64-embedded media, not ZIP; assets not used in that project are not included. Local library persists in IndexedDB on the same browser/origin; backups are necessary because browser data may be cleared. No cross-device sync. Offline PWA requires successful first load via HTTPS or localhost. Mobile installation/export varies by browser. Browser interaction and actual video export need device testing; JavaScript syntax checked during generation.

## Version 1.1
Adds editable two-tone hashtags, optional top/bottom brand band, per-slide caption positioning, alignment, size, visibility and contrast-safe panel styles. Existing IndexedDB projects migrate on opening; use the same browser origin to retain media. Default automatic caption uses a solid dark panel with white text. Custom colours may require manual contrast adjustment. Use Apply caption settings to all slides to copy style without overwriting individual captions.

## Version 1.2
Caption-only editing with dedicated font size, family and weight. No automatic opening or closing title; old headline text is merged into captions. Trademark always drawn at bottom after transitions, with size and font controls, automatic two-line layout for large text. Install button, PNG PWA icons and Windows launcher included. Browser-specific export limitations above remain.

## Version 1.3.0 — Frank Legacy
New original FL monogram icon (not a photograph), application name and installation metadata. Audio can be saved to the library without adding a track, looped to video end, trimmed to fit, previewed and stopped. Existing database name and project backup format retained for same-origin migration. No automatic beat detection or ducking.

## GitHub Pages
Create an empty repository named frank-legacy, push the contents of this folder to main, and enable Pages from main / root. All application assets use relative paths. The public repository contains code only; uploaded media remains in the local browser. The hosted origin has separate storage from localhost: export and import project backups to migrate. A backup only includes assets used by that project; download unused audio separately from the library.

## Version 1.3.2
Visible photo/audio upload buttons, saved media shortcut, mobile bottom navigation, collapsible panels and compact preview. Same project storage and HD rendering engine. Refresh online twice or close and reopen installed app after deployment; do not clear site data.

## V1.3.2 session recovery
Draft changes are journaled immediately in localStorage and committed to IndexedDB in a short debounce. Project and last-session metadata are committed together. The last selected slide, seek position and panels are restored on launch. Closing or backgrounding attempts an immediate commit. Imported media must finish saving before closing. Browser storage can be cleared or evicted; export backups regularly. No cross-device sync.
