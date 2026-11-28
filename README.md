# Torneo Tennis Singolo – Ortigia

Sito statico (GitHub Pages) con database JSON nel repository.

## Struttura
| File | Funzione |
|---|---|
| `index.html` | Pagina pubblica, **sola lettura** (si aggiorna ogni 60 s) |
| `admin.html` | Area admin: modifica risultati, salva su GitHub, storico |
| `assets/app.js` | Logica condivisa (classifiche, tabellone, rendering) |
| `assets/admin.js` | Login, salvataggio atomico, rilevamento modifiche, storico |
| `assets/style.css` | Stile |
| `data/torneo.json` | **Database**: stato del torneo |
| `data/log.json` | **Storico modifiche** (data, utente, tipo, riferimento, prima, dopo) |

## Pubblicazione
1. Carica tutti i file nel repository `Ortigia/index` (branch `main`), mantenendo le cartelle `assets/` e `data/`.
2. *Settings → Pages → Build and deployment*: Source = *Deploy from a branch*, Branch = `main`, cartella `/ (root)`.
3. Sito pubblico: `https://ortigia.github.io/index/` · Admin: `https://ortigia.github.io/index/admin.html`

## Token admin (una tantum)
1. GitHub → *Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token*.
2. *Repository access*: **Only select repositories** → `Ortigia/index`.
3. *Repository permissions*: **Contents = Read and write** (Metadata = Read, automatico).
4. Scadenza consigliata: 90 giorni. Copia il token (`github_pat_…`).
5. Apri `admin.html`, incolla il token, premi **Accedi**.

Il token è conservato solo nella sessione del browser (si cancella alla chiusura della scheda) e non è mai scritto nel codice.

## Uso
- Le modifiche (punteggi, nomi, formato) restano locali finché non premi **Salva**.
- **Salva** crea un unico commit con `torneo.json` + `log.json`: o si salva tutto o niente.
- Se un altro admin ha salvato nel frattempo, il salvataggio viene bloccato (conflitto): usa **Annulla modifiche** per ricaricare.
- Dopo il salvataggio, GitHub Pages pubblica in circa 1–2 minuti.
- Scheda **Storico modifiche**: tutte le modifiche, filtrabili per testo e tipo.
- Funzioni solo admin: rimescola, importa, reset, rigenera tabellone, formato orari.

## Sicurezza
- La scrittura è protetta da GitHub: senza token valido nessuno può modificare i dati.
- Il repository è pubblico: `torneo.json` e `log.json` sono leggibili da chiunque.
- Non attivare su `main` regole di *branch protection* che richiedono pull request: bloccherebbero i salvataggi dall'admin.
- Se l'account non permette token fine-grained, usa un token classico con scope `public_repo`.
