# The Temple – Esperienza AR "Dicembre al Temple"

QR code → fotocamera con mirino ad angoli bianchi → inquadrando la pagina parte il **video** → a fine video compare **THE TEMPLE** con la gif "clicca qui" → tocco sul logo → **Dicembre al Temple** con le 3 locandine e la musica → pulsante **TORNA ALLA REALTÀ AUMENTATA** per rivedere il video.

## File (tutti nella stessa cartella)

```
index.html                  Esperienza AR + landing (CSS e JS già dentro)
qr.html                     Genera il QR code del sito
aframe.min.js               Libreria A-Frame 1.5.0
mindar-image-aframe.min.js  Libreria MindAR 1.2.5 (ricompilata per telefoni datati)
qrcode.js                   Generatore QR
targets.mind                Target (la pagina del Temple)
video_temple.mp4            Video
video_poster.jpg            Anteprima video
musica.mp3                  Musica della landing: Boney M – Feliz Navidad (in loop)
clicca-qui.gif              Gif "clicca qui"
logo_temple.png             Logo
apple-touch-icon.png        Icona
dicembre-1.jpg / dicembre-2.jpg / dicembre-3.jpg   Locandine
unifrakturcook-700.woff2 / .woff                   Carattere gotico del titolo
```

## Cambiare la musica
Carica su GitHub il tuo file MP3 chiamato esattamente **musica.mp3**: sostituisce quello attuale.
Consigliato: MP3 128 kbps, sotto i 3 MB.

## Pubblicazione su GitHub Pages
1. Crea un repository **pubblico** su github.com.
2. **Add file → Upload files**: seleziona tutti i file insieme → **Commit changes**.
3. **Settings → Pages**: Branch = `main`, cartella `/(root)` → **Save**.
4. Dopo 1–2 minuti il sito è su `https://TUO-UTENTE.github.io/NOME-REPO/`.
5. Apri `.../qr.html` e scarica il QR da stampare.

Dopo un aggiornamento, se il telefono mostra ancora la versione vecchia, ricarica la pagina o aprila in una scheda di navigazione in incognito.

## Compatibilità
iOS 12+ (Safari) · iOS 14.3+ (Chrome e browser interni) · Android 7+ (Chrome, Samsung Internet).
Il video è codificato a 576×1024 (profilo Baseline, senza B-frame): una dimensione che tutti i decoder video Android gestiscono.
Su Android il video viene disegnato in un modo compatibile con tutti i processori grafici (evita il rettangolo nero).

## Versione e diagnostica
- In basso nella schermata iniziale c'è scritto **versione 5**: se non lo vedi, il telefono sta usando una copia vecchia (aspetta 10 minuti o apri in incognito).
- Aggiungendo **?debug** all'indirizzo (es. `https://TUO-UTENTE.github.io/NOME-REPO/?debug`) compare in alto un riquadro verde con versione, scheda grafica, dimensione del video e fotogrammi: utile da fotografare se qualcosa non va.
- Se modifichi i file, cambia `?v=5` in `index.html` (es. `?v=6`) così i telefoni scaricano i file nuovi.

## Modifiche frequenti
- **Video**: sostituisci `video_temple.mp4` (H.264 Baseline verticale 576×1024). Se cambia formato, aggiorna `height` di `#video-plane` in `index.html` (= altezza ÷ larghezza) e `width`/`height` di `canvas-video`.
- **Pagina da inquadrare**: ricompila su https://hiukim.github.io/mind-ar-js-doc/tools/compile e sostituisci `targets.mind`.
- **Titolo tutto maiuscolo**: in `index.html` aggiungi `text-transform: uppercase;` alla regola `.title`.
