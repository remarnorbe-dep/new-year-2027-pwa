# Happy New Year 2027 · Mobile-First PWA

A zero-build, Vercel-ready animated New Year greeting PWA from **rdn**.

## 1. Add your image
Save your portrait photo as:
```text
assets/photo.jpg
```
*(Or drop a PNG/WebP and update the `src` in `index.html` and `sw.js`.)*

## 2. Preview locally
```bash
cd ~/Projects/new-year-2027-pwa
npx serve .
```

## 3. Deploy to Vercel
```bash
cd ~/Projects/new-year-2027-pwa
npx vercel --prod
```
Or push this folder to GitHub and import it in Vercel (Framework Preset: **Other**, no build command needed).
