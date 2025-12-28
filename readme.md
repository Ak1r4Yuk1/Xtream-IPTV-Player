## Modern IPTV WebPlayer with Android & Termux support.

Streamify è un client IPTV leggero e moderno basato su web, progettato per funzionare senza problemi su browser desktop, dispositivi Android e all'interno di ambienti Termux. Utilizza un sistema di proxy intelligente per bypassare i blocchi CORS e permettere il caricamento di contenuti da server non-HTTPS.

### Vuoi provarlo? [Vai al sito](http://www.ak1r4yuk1.infinityfree.me)

## ✨ Caratteristiche

📱 Pieno supporto Mobile: Interfaccia ottimizzata per smartphone con gestione delle safe areas (notch).

💾 Multi-Account Locale: Salva ed elimina più profili IPTV direttamente nel tuo browser utilizzando localStorage (Privacy 100%).

🛡️ CORS Bypass: Sistema integrato di proxy (CodeTabs, AllOrigins) per caricare liste canali senza errori di rete.

📺 Contenuti: Supporto completo per Live TV, Film (VOD) e Serie TV (con gestione stagioni/episodi).

🎥 Player Avanzato: Basato su HLS.js con supporto per flussi .m3u8 e file .mp4.

🚀 Zero Installazione: Un unico file HTML statico che necessita solo di un server HTTP locale.

## 📥 Installazione e Avvio

A causa delle restrizioni di sicurezza dei browser moderni (Mixed Content), il file non deve essere aperto direttamente, ma deve essere servito tramite un protocollo HTTP locale per permettere la corretta riproduzione dei flussi video.

### Android (Metodo App)

- Scarica un'app come Simple HTTP Server dal Play Store [Scarica la app](https://play.google.com/store/apps/details?id=com.phlox.simpleserver).

- Seleziona la cartella contenente il file index.html.

- Imposta la porta su 8080.

- Avvia il server e visita dal browser: http://localhost:8080

### Android (Metodo Termux)

Se preferisci utilizzare Termux:

- Installa Termux dal Play Store o F-Droid.

- Aggiorna l'ambiente e installa Python:

- pkg update && pkg upgrade
- pkg install python


- Naviga nella cartella dove hai salvato il file e avvia il server:

- python -m http.server 8080

- Apri il browser e visita: http://localhost:8080

### Desktop (Windows/Mac/Linux)

- Apri un terminale nella cartella del file e usa Python o Node.js:

#### Con Python
- python -m http.server 8080

#### Con Node.js (npx)
- npx http-server -p 8080
- visita http://localhost:8080 nel browser.

## ⚠️ Nota Importante: Protocollo HTTP vs HTTPS

Se provi a caricare questo player via HTTPS (ad esempio tramite GitHub Pages), lo streaming video dai server IPTV che usano HTTP verrà bloccato dal browser.

Per la migliore esperienza e compatibilità video, utilizza sempre il player tramite l'indirizzo http://localhost:8080.

Il sistema di proxy gestisce correttamente i dati (titoli, categorie), ma il flusso video diretto richiede che la pagina sia servita in HTTP.

## 🔒 Privacy

Streamify non invia le tue credenziali a nessun server esterno ad eccezione del server IPTV configurato e dei proxy selezionati per il recupero dei dati. Tutti i profili salvati risiedono esclusivamente nel localStorage del tuo browser.

## ⚖️ Disclaimer

Questo software non fornisce alcun contenuto multimediale. È necessario disporre di una propria playlist o credenziali fornite da un provider IPTV legale. Gli sviluppatori di Streamify non sono responsabili per l'uso improprio dell'applicazione.

Sviluppato con ❤️ per la community IPTV.
