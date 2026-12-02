# aplomb-sito

Il sito pubblico di Aplomb, **aplombhq.com**. Questo repository è pubblico: contiene solo i file del sito, e nient'altro.

## La regola

**Qui non si modifica niente a mano.** L'originale delle pagine è l'area di disegno su claude.ai, «Aplomb — il sito, la home». Questo repository è la copia pubblicata: si rifà dall'area di disegno a ogni aggiornamento, e una modifica fatta qui verrebbe cancellata.

Per aggiornare il sito, Lorenzo lo chiede in una conversazione con Claude («aggiorna il sito»), che rilegge l'area di disegno e riscrive i file qui. GitHub Pages pubblica da solo il ramo principale.

## I file

| File | Che cos'è |
|---|---|
| `index.html` | la home |
| `in-sala.html`, `in-cucina.html`, `in-cantina-e-al-bar.html`, `gestione-dei-costi.html`, `come-funziona.html` | le cinque pagine d'area |
| `img/` | il logo e il monogramma |
| `CNAME` | il dominio, aplombhq.com |
| `.nojekyll` | dice a GitHub Pages di pubblicare i file così come sono |

## Mai qui dentro

Password, chiavi, dati dei clienti, documenti di lavoro. I documenti stanno in `lorenzogenga/aplomb-documenti`, privato.
