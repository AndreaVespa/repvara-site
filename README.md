# REPVARA — sito ufficiale

Sito statico in italiano con pagina prodotto, assistenza e informativa sulla privacy.

## Struttura

- `index.html` contiene la presentazione e le funzioni.
- `assistenza.html` contiene la guida per primi passi, backup e notifiche.
- `privacy.html` descrive l'app e la navigazione sul sito.
- `style.css` raccoglie i token e il layout responsive.
- Immagini e font vengono serviti localmente. La licenza del font è in `SpaceGrotesk-OFL.txt`.

Il sito non usa JavaScript, form di invio, analytics, backend o API esterne. Non richiede chiavi o credenziali.

## Anteprima

Aprire `index.html` nel browser oppure servire la cartella con un server statico locale. Le FAQ usano gli elementi HTML `details` e `summary` e funzionano senza JavaScript.

## Pubblicazione

GitHub Pages è configurato sul ramo `main` alla radice del repository. Le modifiche sui rami di lavoro non modificano il sito pubblicato.

Prima di pubblicare, controllare che tutti i file destinati al repository siano contenuti pubblici del sito. Le credenziali dell'app e della firma non appartengono a questo progetto.

Il collegamento App Store va aggiunto quando la pagina pubblica dell'app è verificabile. Nessun servizio a pagamento è configurato.

## Immagini

Le schermate provengono dall'interfaccia Flutter della versione iOS iniziale e usano dati sintetici. Il grafico `frequenza.png` è un dettaglio di `progressi.png`. I mockup sono cornici CSS. I caratteri di sistema dei render possono differire da quelli visualizzati su un iPhone.

## Accessibilità

Il sito comprende un collegamento per saltare al contenuto, navigazioni con nomi accessibili, focus visibile, target ampi e supporto alla preferenza di movimento ridotto. Le verifiche automatiche non sostituiscono le prove con tecnologie assistive.
