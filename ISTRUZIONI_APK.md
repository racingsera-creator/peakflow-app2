# PeakFlow v2 — Pacchetto Android (.APK Builder)

Archivio completo con grafica rinnovata, registrazione utente con scheda medica e **Contatti SOS**, navigazione offline, tracciamento GPS live, foto EXIF e Community.

## Come ottenere subito il file `.APK` (2 minuti, senza installare Android Studio):

### Opzione 1: Compilazione automatica su GitHub Actions
1. Crea un repository gratuito su **GitHub** e carica tutti i file estratti da questo `.zip`.
2. Vai su **Actions** > **Build PeakFlow Android APK** > **Run workflow**.
3. Scarica l'artefatto **`PeakFlow-Android-APK`** e installa `app-debug.apk` sul tuo telefono Android.

### Opzione 2: Generazione `.APK` istantanea con PWABuilder
1. Carica la cartella `www/` su **Netlify Drop** (`app.netlify.com/drop`) per ottenere un link `https://...`.
2. Incolla il link su **PWABuilder.com** > **Package for Stores > Android** e scarica direttamente il tuo `.apk`.
