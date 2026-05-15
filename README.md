# 🌤️ PH Weather — Philippines Weather Tracker PWA

A beautiful, installable Progressive Web App for real-time weather tracking across the Philippines.

## ✨ Features
- 📍 **Auto location detection** — detects your nearest Philippine city
- 🔍 **City search** — search all major PH cities & provinces
- 🌡️ **°C / °F toggle** — switch temperature units anytime
- ⏱️ **Hourly forecast** — 12-hour hourly breakdown
- 📅 **7-day forecast** — weekly weather outlook
- 🌀 **Typhoon tracker** — PAR typhoon monitoring section
- 🗺️ **Location map** — visual Philippines map with your pin
- 📲 **Installable as app** — works like a native app on phone & desktop
- 🔄 **Offline support** — caches data via service worker

## 🚀 Deploy & Install

### Option 1: GitHub Pages (Free)
1. Create a GitHub repo and upload all files
2. Go to Settings → Pages → Deploy from main branch
3. Visit `https://yourusername.github.io/ph-weather/`
4. On mobile: browser will prompt "Add to Home Screen" — tap it!
5. On desktop Chrome/Edge: click the install icon in the address bar

### Option 2: Netlify (Free, Easiest)
1. Go to https://netlify.com → "Add new site" → "Deploy manually"
2. Drag the entire `ph-weather-pwa/` folder into the upload area
3. Your site is live instantly at a `.netlify.app` URL
4. Install it as an app from that URL!

### Option 3: Local (for testing)
```bash
# Python
python3 -m http.server 8080
# Then open http://localhost:8080
```
> ⚠️ Must be served over HTTP/HTTPS (not file://) for PWA features to work.

## 📁 File Structure
```
ph-weather-pwa/
├── index.html       ← Main app (all HTML, CSS, JS)
├── manifest.json    ← PWA install config
├── sw.js            ← Service worker (offline + caching)
└── icons/
    ├── icon-192.png ← App icon (small)
    └── icon-512.png ← App icon (large)
```

## 📲 Installing on Mobile
1. Open the deployed URL in **Chrome** (Android) or **Safari** (iOS)
2. **Android**: Tap the "Install" banner that appears, or tap ⋮ → "Add to Home Screen"
3. **iOS**: Tap the Share button → "Add to Home Screen"
4. The app appears on your home screen like a native app!

## 🔧 Connecting Real Weather Data
Currently uses simulated data. To connect real data, replace the city `baseTemp` values in `index.html` with API calls to:
- **OpenWeatherMap** (free tier): https://openweathermap.org/api
- **WeatherAPI**: https://www.weatherapi.com
- **PAGASA** (official PH): https://www.pagasa.dost.gov.ph

---
Made with ❤️ for the Philippines 🇵🇭
