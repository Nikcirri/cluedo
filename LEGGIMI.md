# Taccuino del Detective, versione app

Stesso taccuino dell'artifact, ma pronto per stare su un sito tuo (GitHub Pages, gratis).
Così chi lo apre può fare "Aggiungi alla schermata Home" e averlo come un'app vera:
icona propria, niente barra del browser, funziona anche senza connessione.

## File

- `index.html` il taccuino
- `manifest.webmanifest` nome, icona e modalità a tutto schermo dell'app
- `sw.js` tiene una copia per l'uso offline
- `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` icone

## Pubblicarlo a mano su GitHub Pages

1. Su github.com crea un repository nuovo, **pubblico**, per esempio `taccuino-cluedo`.
2. "Add file" → "Upload files" e trascina tutti i file di questa cartella (puoi lasciare fuori questo LEGGIMI). Poi "Commit changes".
3. Settings → Pages → Source: "Deploy from a branch", branch `main`, cartella `/ (root)`, Save.
4. Dopo un paio di minuti il taccuino è su `https://<tuo-utente>.github.io/taccuino-cluedo/`.

Con un account GitHub gratuito Pages funziona solo su repository pubblici. Nei file non c'è niente di personale:
i segni di ogni partita restano salvati solo sul telefono di chi gioca.

## Sul telefono

- **iPhone:** apri il link in Safari → Condividi → Aggiungi alla schermata Home. Dall'icona si apre senza barre.
- **Android:** Chrome → menu ⋮ → Installa app (o Aggiungi a schermata Home).

## Aggiornamenti

Se cambi `index.html`, cambia anche `taccuino-v1` in `taccuino-v2` dentro `sw.js`,
così i telefoni prendono subito la versione nuova.
