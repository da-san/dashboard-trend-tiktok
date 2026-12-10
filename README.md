# Dashboard trend TikTok — pubblicazione su GitHub Pages

La dashboard è una pagina statica singola (`index.html`), pensata per GitHub Pages: nessun backend, nessun build step.

## Come pubblicarla (una volta sola)

1. Su GitHub crea un repository pubblico, per esempio `dashboard-trend-tiktok`.
2. Carica il file `index.html` di questa cartella nella root del repository (branch `main`).
3. Nel repository vai in **Settings → Pages**, scegli **Deploy from a branch**, branch `main`, cartella `/ (root)`, e salva.
4. Dopo qualche minuto la dashboard è online all'indirizzo `https://TUO-USERNAME.github.io/dashboard-trend-tiktok/`.

## Come si aggiorna

Ogni giorno alle 13:00 Muse aggiorna la scansione trend, la dashboard e questo `index.html`. Per aggiornare il sito pubblicato basta ricaricare il nuovo `index.html` nel repository (o fare commit e push se lavori da terminale). In alternativa, chiedi a Muse di farlo dal browser con il tuo account GitHub: ti chiederà conferma prima di pubblicare.

## Nota sui dati

Le percentuali di popolarità sono un indice stimato (frequenza delle domande su Reddit, engagement social, formati TikTok performanti, attualità), non statistiche ufficiali di TikTok.
