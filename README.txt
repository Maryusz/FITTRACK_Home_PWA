# FITTRACK Home

PWA per il programma Full Body A/B.

## Pubblicazione per installarla su Android
Una PWA richiede un indirizzo HTTPS (oppure localhost). Il modo più semplice:
1. Crea un repository GitHub e carica tutti i file di questa cartella.
2. In GitHub apri Settings → Pages.
3. In "Build and deployment" scegli Deploy from a branch, branch `main`, folder `/ (root)`.
4. Attendi la pubblicazione e apri l'indirizzo HTTPS ricevuto in Chrome sul Pixel.
5. Menu ⋮ → Installa app (o Aggiungi a schermata Home).

In alternativa, pubblica la cartella su Netlify o Cloudflare Pages.

## Funzioni
- Sedute A/B alternate automaticamente dopo il salvataggio.
- Inserimento ripetizioni per ogni serie e note.
- Timer recupero con vibrazione a fine timer (se supportata).
- Storico allenamenti.
- Peso e circonferenza vita con grafico del peso.
- Backup ed esportazione JSON.
- Dati salvati localmente nel browser tramite localStorage.

I dati restano sul dispositivo/browser: fai periodicamente un backup da Impostazioni.
