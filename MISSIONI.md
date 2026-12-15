# Missioni (app Risultati 2.0.0)

Le missioni e le carte premio stanno in `missioni.json`. L'app Risultati lo legge dal sito a ogni apertura: per aggiungere una missione basta modificare questo file (oggi lo fa Claude, domani la dashboard).

## Una missione
```json
{ "id": "M002", "sigle": ["A07"], "titolo": {"it": "…", "fr": "…"},
  "dal": "2026-12-15", "al": "2027-01-31",
  "richieste": [ {"app": "frazioni-somma", "n": 3}, {"app": "mcm", "n": 1, "votoMin": 6} ],
  "premio": "pirite" }
```
- `sigle`: una sigla, un elenco, oppure `"*"` per tutta la classe.
- `app`: il nome scritto nel codice DG2 (`frazioni-somma`, `frazioni-moltiplicazione`, `frazioni-divisione`, `mcm`). Un'app futura funziona subito con il suo nome, anche se non è ancora nell'elenco `APPS` dell'app Risultati.
- `dal` / `al`: contano solo le sedute finite in questi giorni (compresi). `al` è facoltativo.
- `votoMin`: facoltativo. Senza, conta ogni seduta chiusa (l'app dà il codice solo dopo 10 esercizi).
- `premio`: id di una carta. Se manca, vince la prima carta non ancora vinta.

## Regole di conteggio
- Un codice conta per **una sola** missione. Le missioni si riempiono in ordine di `dal`.
- Una missione scaduta e non compiuta libera i suoi codici.
- I progressi si calcolano dai codici salvati in quel dispositivo: niente stato in più da perdere.

## Carte
Elenco `carte`: `id`, `nome`, `info` (una frase semplice), `colore`, `forma` (`esagono`, `cubo`, `ottaedro`, `tondo`, `prisma`) oppure `img` (percorso di un'immagine, es. `img/carte/quarzo.png`). Le carte si aggiungono solo in fondo.
