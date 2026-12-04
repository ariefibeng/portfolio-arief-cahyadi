# portfolio-arief-cahyadi

Portfolio website for Arief Cahyadi — Virtual Assistant & Remote Operations, Jasa All BPJS Ketenagakerjaan, and PT company setup services.

- **Live site:** https://ariefibeng.web.app
- **Hosting:** Firebase Hosting (project `sartu-app`, site `ariefibeng`)
- **Design:** CC Media style — deep navy `#0F2B46`, cream `#F6F1E7`, gold `#C9A96A`, Oswald headlines
- **Single file:** the whole site is `public/index.html` (plus `firebase.json`)

## Important — do not remove

- `<meta name="google-site-verification" ...>` — Google Search Console ownership tag
- `<link rel="canonical" href="https://ariefibeng.web.app/" />`
- Light-only styling (`color-scheme: only light`) — the site must never follow the phone's dark mode

## Deploy

```bash
firebase deploy --only hosting
```

(from this folder, with the Firebase CLI logged in as arief.cahyadi70@gmail.com)
