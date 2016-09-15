# Issue tracking su GitHub

Tutte le informazioni relative alle issue sono caricate su github.

Possiamo dividere le informazioni in:
* non tecniche: non hanno bisogno di tool per l'interpretazione. Esempio: il titolo, le immagini, la descrizione
* tecniche: necessitano di un'interpretazione per essere fruite correttamente. Esempio: le coordinate geografiche

Le informazioni **non tecniche** vengono memorizzate direttamente all'interno dei campi della issue.

Le informazioni **tecniche** vengono memorizzate in **formato YAML** (ratio: YAML è molto più leggibile a occhio nudo) all'interno di una coppia di tag HTML:
`<pre><yamldata>STRINGA YAML</yamldata></pre>`

Un issue codificata in questo modo si può vedere qui:
[https://github.com/emergenzeHack/terremotocentro_segnalazioni/issues/52](https://github.com/emergenzeHack/terremotocentro_segnalazioni/issues/52)

Uno script che interpreta questi dati e li salva su un CSV è qui:
[https://github.com/emergenzeHack/terremotocentro/blob/master/scripts/github2CSV.py](https://github.com/emergenzeHack/terremotocentro/blob/master/scripts/github2CSV.py)