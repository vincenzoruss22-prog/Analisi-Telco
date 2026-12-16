# Analisi del churn clienti Telco

Progetto di analisi dati su un dataset pubblico di una compagnia telefonica: quali clienti disdicono di più? Strumenti: SQL (BigQuery), Python e Tableau.

## Domanda
Quali clienti disdicono di più e in cosa si distinguono da chi resta?

## Dataset
Telco Customer Churn (Kaggle): 7.043 clienti, 21 colonne. Dati di esempio, senza informazioni personali reali.

## Come ho affrontato il problema
1. Ho controllato la qualità del file prima di caricarlo su BigQuery.
2. Ho scomposto la domanda in quattro query SQL: totale, tipo di contratto, anzianità, spesa mensile.
3. Ho ricalcolato un risultato chiave con un secondo strumento (Python).
4. Ho presentato i risultati in una dashboard Tableau.

## Risultati
- Il 26,5% dei clienti (1.869 su 7.043) ha disdetto.
- Contratto mensile: 42,7% di disdette. Un anno: 11,3%. Due anni: 2,8%.
- Anzianità fino a 12 mesi: 47,4%. Tra 13 e 36 mesi: 25,5%. Oltre 36 mesi: 11,9%.
- Chi ha disdetto paga in media di più: 74,44 al mese contro 61,27.

**Cosa ne deduco:** Il rischio maggiore è sui clienti con contratto mensile e poca anzianità.

## Come ho verificato i dati
- 11 righe di TotalCharges contenevano uno spazio al posto del valore e BigQuery rifiutava il file: ho sostituito gli spazi con valori vuoti prima del caricamento.
- BigQuery ha letto Churn come vero/falso e non come "Yes/No": ho adattato le query.
- Ho ricalcolato in Python il tasso di disdetta e coincide con quello di SQL (circa 26,5%).
- Su un risultato atteso diverso dal mio (anzianità) ho ricontrollato sul file: i miei numeri erano giusti.

## Limiti
- Sono correlazioni: i dati non spiegano il motivo delle disdette.
- Analisi descrittiva, senza modelli predittivi.
- Le fasce di anzianità (0-12, 13-36, oltre 36 mesi) le ho scelte io: cambiandole cambiano le percentuali.

## Competenze usate
- **SQL:** GROUP BY, COUNTIF, AVG, ROUND e CASE WHEN su BigQuery.
- **Python:** conoscevo già le basi (print, cicli while, piccoli script). In questo progetto ho usato per la prima volta pandas, per leggere il file e ricalcolare il tasso di disdetta.
- **Tableau Public:** dashboard con tre grafici, costruita con quanto visto nel corso Google Data Analytics.

## Possibili sviluppi
- Automatizzare le query e l'aggiornamento dei risultati con uno script Python.
- Analizzare altri fattori (tipo di servizio, metodo di pagamento).

## Uso di Claude
Ho usato Claude come assistente di lavoro: per impostare i passaggi (BigQuery, Python, Tableau, GitHub), per le strutture di partenza delle query e per il codice Python di controllo. Le query le ho adattate, completate e corrette io, e ho eseguito io tutti i passaggi, compresa la correzione degli errori (una virgola mancante nel SELECT, il tipo BOOL della colonna Churn).

Non ho preso l'output per buono: in un caso Claude aveva indicato valori attesi sbagliati per la query sull'anzianità, e il ricalcolo sul file ha confermato che erano giusti i miei.

## Dashboard
(https://public.tableau.com/views/AnalisiClientiTelco/AnalisiClientiTelco)

(Analisi%20Clienti%20Telco.png)

## Contenuto del repository
- `01_churn_totale.sql`, `02_churn_per_contratto.sql`, `03_churn_per_anzianita.sql`, `04_spesa_media.sql`: query SQL
- `01_churn_totale.csv`, `02_churn_per_contratto.csv`, `03_churn_per_anzianita.csv`, `04_spesa_media.csv`: risultati delle query
- `Controllo_dati.ipynb`: controllo in Python
