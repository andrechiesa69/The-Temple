# The Temple – Esperienza AR "Dicembre al Temple"

Inquadri il QR code → si apre la fotocamera con il mirino ad angoli bianchi → inquadrando la pagina del Temple parte il **video** sopra la pagina → a fine video compare **THE TEMPLE** con la gif "clicca qui" → si apre la landing **Dicembre al Temple** con le 3 locandine.

## File (tutti nella stessa cartella, nessuna sottocartella)

```
index.html                  Esperienza AR (CSS e JS già dentro)
dicembre.html               Landing "Dicembre al Temple" (CSS già dentro)
qr.html                     Genera il QR code del sito
aframe.min.js               Libreria A-Frame 1.5.0
mindar-image-aframe.min.js  Libreria MindAR 1.2.5 (ricompilata per telefoni datati)
qrcode.js                   Generatore QR
targets.mind                Target (la pagina del Temple)
video_temple.mp4            Video
video_poster.jpg            Anteprima video
clicca-qui.gif              Gif "clicca qui"
logo_temple.png             Logo
apple-touch-icon.png        Icona
dicembre-1.jpg / dicembre-2.jpg / dicembre-3.jpg   Locandine
unifrakturcook-700.woff2 / .woff                   Carattere gotico del titolo
```

## Pubblicazione su GitHub Pages

1. Su github.com crea un nuovo repository **pubblico** (es. `temple-ar`).
2. **Add file → Upload files**: trascina **tutti i file** insieme, poi **Commit changes**.
3. **Settings → Pages → Build and deployment**: Source = *Deploy from a branch*, Branch = `main` / `(root)` → **Save**.
4. Dopo 1–2 minuti il sito è online su `https://TUO-UTENTE.github.io/temple-ar/`.
5. Apri `https://TUO-UTENTE.github.io/temple-ar/qr.html` e scarica il QR code da stampare.

> La fotocamera funziona solo in **https**: GitHub Pages lo è già. Aprendo `index.html` dal computer con doppio clic non funziona.

## Compatibilità

| Sistema | Browser | Note |
|---|---|---|
| iOS 12+ | Safari | Il QR aperto dalla Fotocamera di iPhone apre Safari: ok |
| iOS 14.3+ | Chrome / app con browser interno | ok |
| Android 7+ | Chrome / Samsung Internet | ok |

- Se il QR viene aperto dentro Instagram/Facebook e la fotocamera non è disponibile, la pagina invita ad aprirla in Safari/Chrome.
- Il primo tocco su **"Avvia esperienza"** serve a iOS per consentire l'audio del video.
- Se l'audio viene bloccato comunque, il video parte muto con il pulsante "Tocca per attivare l'audio".

## Modifiche frequenti

- **Cambiare video**: sostituisci `video_temple.mp4` (consigliato H.264, verticale 720×1280, sotto i 5 MB). Se cambia il formato, aggiorna `height` di `#video-plane` in `index.html` (altezza = altezza video ÷ larghezza video).
- **Cambiare la pagina da inquadrare**: ricompila il target su https://hiukim.github.io/mind-ar-js-doc/tools/compile e sostituisci `targets.mind`.
- **Titolo in maiuscolo**: in `dicembre.html` (nel blocco `<style>`) aggiungi `text-transform: uppercase;` a `.title` (il gotico in maiuscolo è meno leggibile).
- **Cambiare link finale**: `LANDING_URL` nello script di `index.html` e `href` di `#cta-link` in `index.html`.
