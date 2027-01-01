# LegiClear

Dashboard open data sulla qualità dei decreti-legge italiani.

## Contenuto
- `dashboard.html` — dashboard interattiva (apri in browser o pubblica su GitHub Pages)
- `decreti_legge_qualita.csv` — dataset dei decreti-legge 2025-2026 con proxy di qualità
- `build_mvp.py` — script di raccolta e arricchimento dati da dati.senato.it

## Proxy usati
- Lunghezza titolo (parole)
- Flag omnibus (presenza di "e altre", "nonché", materie multiple)
- Stima materie

Non sostituiscono il giudizio del Comitato per la legislazione o della Corte costituzionale.

Dati da [dati.senato.it](https://dati.senato.it).
