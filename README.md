# THE VOICE – AGRO EDITION
Simulator educațional neoficial, offline. Android nativ cu WebView; nu necesită Python.
## APK cu GitHub Actions
Creează un repository GitHub. Încarcă toate fișierele păstrând structura directoarelor, inclusiv .github/workflows/build.yml. În Actions selectează Genereaza APK > Run workflow (dacă nu a pornit deja la push). După o execuție verde, descarcă artefactul THE-VOICE-AGRO-APK, extrage ZIP-ul și instalează app-debug.apk. Android poate solicita permisiunea de instalare din sursa folosită. APK-ul este semnat automat cu cheia de debug, pentru testare, nu pentru Play Store. Nu încărca date reale ale elevilor în repository. Datele din aplicație sunt locale.
## Test web
Deschide app/src/main/assets/index.html într-un browser cu JavaScript. Setările și rezultatele sunt locale dacă browserul permite stocarea locală.
