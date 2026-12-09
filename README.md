# The Temple – Esperienza AR "Dicembre al Temple"

QR code → fotocamera con mirino ad angoli bianchi → inquadrando la pagina parte il **video** → a fine video compare **THE TEMPLE** con la gif "clicca qui" → tocco sul logo → si apre **Dicembre al Temple** con le 3 locandine e parte **Jingle Bells**.

## File (tutti nella stessa cartella)

```
index.html                  Esperienza AR + landing "Dicembre al Temple" (CSS e JS già dentro)
qr.html                     Genera il QR code del sito
aframe.min.js               Libreria A-Frame 1.5.0
mindar-image-aframe.min.js  Libreria MindAR 1.2.5 (ricompilata per telefoni datati)
qrcode.js                   Generatore QR
targets.mind                Target (la pagina del Temple)
video_temple.mp4            Video
video_poster.jpg            Anteprima video
jingle_bells.mp3            Musica della landing (in loop)
clicca-qui.gif              Gif "clicca qui"
logo_temple.png             Logo
apple-touch-icon.png        Icona
dicembre-1.jpg / dicembre-2.jpg / dicembre-3.jpg   Locandine
unifrakturcook-700.woff2 / .woff                   Carattere gotico del titolo
```

## Musica
- Il tocco su "Avvia esperienza" sblocca sia l'audio del video sia la musica (obbligatorio su iPhone).
- La musica parte quando si tocca il logo THE TEMPLE e gira in loop.
- In basso a destra c'è il pulsante per spegnerla o riaccenderla.
- Si mette in pausa se si blocca il telefono o si cambia app.
- Link diretto alla landing: `index.html#dicembre`. Qui la musica parte al primo tocco sulla pagina, perché i browser non permettono l'audio senza un tocco.

## Pubblicazione su GitHub Pages
1. Crea un repository **pubblico** su github.com.
2. **Add file → Upload files**: seleziona tutti i file insieme → **Commit changes**.
3. **Settings → Pages**: Branch = `main`, cartella `/(root)` → **Save**.
4. Dopo 1–2 minuti il sito è su `https://TUO-UTENTE.github.io/NOME-REPO/`.
5. Apri `.../qr.html` e scarica il QR da stampare.

La fotocamera funziona solo in https (GitHub Pages lo è già).

## Compatibilità
iOS 12+ (Safari) · iOS 14.3+ (Chrome e browser interni) · Android 7+ (Chrome, Samsung Internet).
Se il QR si apre dentro Instagram/Facebook senza fotocamera, la pagina invita ad aprirla in Safari/Chrome.

## Modifiche frequenti
- **Video**: sostituisci `video_temple.mp4` (H.264 verticale 720×1280). Se cambia formato, aggiorna `height` di `#video-plane` in `index.html` (= altezza ÷ larghezza).
- **Musica**: sostituisci `jingle_bells.mp3` mantenendo lo stesso nome.
- **Pagina da inquadrare**: ricompila su https://hiukim.github.io/mind-ar-js-doc/tools/compile e sostituisci `targets.mind`.
- **Titolo tutto maiuscolo**: in `index.html` aggiungi `text-transform: uppercase;` alla regola `.title`.
