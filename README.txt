BATHORO WEATHER — Android-installable web app (PWA)

Files:
- index.html: responsive weather dashboard
- manifest.webmanifest: install metadata
- sw.js: offline shell cache

Live data:
- Open-Meteo Forecast API for the currently published forecast window
- Open-Meteo Archive API for past dates
- No API key required

Location coordinates used: 24.73 N, 68.26 E (approximate Mirpur Bathoro).
The app intentionally shows a dash when a date has no verified provider data.
Forecast availability is limited (typically up to 16 days); it cannot truthfully
provide a live forecast for every day of a distant month.

Install on Android:
1. Upload these files to an HTTPS host (for example, your own website or a static hosting provider).
2. Open the hosted URL in Chrome on Android.
3. Chrome menu ⋮ > Install app / Add to Home screen.
4. Launch Bathoro Weather from the home screen.

Important:
This bundle is an installable PWA, not a signed APK. A native APK requires an Android
build environment and signing. This runtime does not have Android SDK/Gradle installed,
so it cannot compile or sign an APK here.
