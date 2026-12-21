ClayCanvas Pro — Offline PWA Package
====================================

Files included:
- index.html      (ClayCanvas Pro + PWA tags + Service Worker registration)
- manifest.json   (App name, standalone full-screen mode, dark theme)
- sw.js           (Offline cache for app + Tailwind, Three.js, Lucide)
- icon.svg        (Vector app icon)
- icon-192.png    (Phone home screen icon)
- icon-512.png    (High-res splash/install icon)

Quickest Way to Put It on Your Phone (2 minutes, Free):
1. Go to https://app.netlify.com/drop (or Cloudflare Pages / GitHub Pages).
2. Drag and drop this UNZIPPED folder onto the page.
3. Open the generated https:// link on your iPhone (Safari) or Android (Chrome).
4. Wait ~2 seconds once so the Service Worker caches everything for offline use.
5. On iPhone Safari: Share -> Add to Home Screen.
   On Android Chrome: Menu (⋮) -> Install app / Add to Home screen.

Now it launches full-screen like a native app and works completely offline
(including 3D View and IndexedDB auto-save)!

To share with friends:
- Just send them that https:// URL. Whenever you upload an updated index.html,
  their installed app refreshes automatically next time they're online.
