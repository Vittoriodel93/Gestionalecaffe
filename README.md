# CaffèGest

Gestionale web per negozi di caffè, rivenditori, torrefazioni e distributori.

## Demo

Il repository contiene una pagina di presentazione (`index.html`) e la demo interattiva in `demo/index.html`. Pubblicare la root del repository su Netlify (publish directory `.`); la demo sarà raggiungibile da `/demo/`.

## Pagina di presentazione\n\nLa homepage presenta CaffèGest, le principali aree funzionali e un collegamento diretto alla demo. La grafica è responsive e non richiede risorse esterne.\n\n## Funzioni presenti nella demo

- Dashboard con riepilogo di magazzino, vendite e prodotti sotto scorta.
- Catalogo prodotti con categorie, codici, barcode, prezzi, IVA, unità di misura e scorta minima.
- Carico e scarico manuale con storico movimenti e controllo della giacenza disponibile.
- Acquisti fornitori: registrazione ordini, DDT e fatture di acquisto; gli ordini restano in attesa e la merce viene caricata automaticamente alla ricezione.
- Anagrafiche clienti e fornitori con dati fiscali e recapiti.
- Registrazione vendite con scarico automatico del magazzino.
- Fatture e DDT dimostrativi con anteprima stampabile e funzione Stampa / Salva PDF.
- Pagamenti e prima nota semplificata.
- Statistiche, esportazione CSV prodotti e backup/ripristino JSON.
- Dati salvati nel browser tramite localStorage.

## Avvio

Non è richiesta una compilazione: pubblicare la cartella principale come sito statico (Netlify: publish directory `/`, senza build command) oppure aprire `index.html`.

## Limiti della versione demo

Questa versione è un prototipo front-end e non sostituisce un gestionale fiscale in produzione. I dati restano nel browser/dispositivo utilizzato e non sono condivisi tra postazioni. Le fatture generate sono anteprime dimostrative, non fatture elettroniche XML: per l'invio allo SDI servono backend, dati fiscali completi e integrazione con un intermediario/servizio autorizzato. Non sono ancora implementati database SQL, multiutenza, sincronizzazione cloud, gestione lotti/scadenze, permessi e ciclo acquisti completo multi-riga con riconciliazione documentale.

## Sviluppi successivi

1. Backend e database SQL con backup automatici.
2. Completare il ciclo acquisti con documenti multi-riga, riconciliazione ordine/DDT/fattura e gestione resi al fornitore.
3. Ciclo vendite completo, resi, note di credito, scadenzario e pagamenti parziali.
4. Fatturazione elettronica tramite provider SDI.
5. Più punti vendita e magazzini separati, utenti e ruoli.
6. App Windows installabile con archivio locale SQL.
