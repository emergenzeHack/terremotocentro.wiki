*In questa pagina trovi le informazioni utili a compilare ogni foglio e indicazioni utili a moderare le informazioni e i post nel gruppo Facebook. Stiamo ancora scrivendo questa pagina, l'issue di riferimento per contribuire è il [#93](https://github.com/emergenzeHack/terremotocentro/issues/93)*

Per gestire la maggior parte dei dati che trovi sul sito, usiamo [questo spreadsheet online](https://docs.google.com/spreadsheets/d/1-OIq4Cmb-eURusfbAVmaJONSSAqJGh7NB0dTxduwwcg/edit#gid=1997631888) su piattaforma Google Docs. Sono gestiti in questo modo:

 - il bollettino (foglio `Bollettino`)
 - le raccolte fondi (foglio `Raccolte fondi`)
 - le richieste dai territori colpiti dal sisma (foglio `Fabbisogni`)
 - le raccolte di beni di prima necessità in corso (foglio `Donazioni`)
 - le disponibilità di alloggi e ospitalità (foglio `Alloggi`)
 - l'elenco delle vittime (foglio `Elenco vittime`)
 - la rassegna stampa (foglio `Press`)

*(`TODO`: dimentico qualcosa?)*

## Per contribuire al meglio

- **Unisciti al nostro gruppo Telegram** [seguendo questo link](https://telegram.me/joinchat/BgW6eEBsI3rLKsJk9L7FJg)! Coordinandoti con gli altri membri della community sarai sicuro di dare un contributo utile a tutti. Domande e suggerimenti sono sempre ben accetti.

- **Riposati**! Quello che stai facendo è importante, ma devi fare delle pause ogni tanto. Meglio staccarsi da computer per un po' e tornare ad aiutarci belli riposati.

- **Sii preciso**! Più informazioni riesci a raccogliere su una particolare iniziativa e meglio è. Cerca di compilare tutte le colonne e inserisci più informazioni possibili. Aggiungere un link è importante, perché consente di andare a verificare l'attendibilità delle notizie raccolte oltre a mantenere un immediato canale di comunicazione con la fonte. Segui il più possibile le istruzioni riportate qui sotto, per mantenere l'uniformità dei contenuti. Usa le maiuscole responsabilmente (MAI COSÌ, solo quando la grammatica lo prescrive).

Grazie per la tua disponibilità! :top: :top: 

## Il gruppo Facebook

La principale sorgente di informazioni è il nostro gruppo Facebook ["TerremotoCentroItalia"](https://www.facebook.com/groups/1758670357733881/). L'issue relativo è il [#43](https://github.com/emergenzeHack/terremotocentro/issues/43).

È pubblico, accessibile a tutti e va monitorato costantemente per non perdere di vista nessuna comunicazione importante. Per aiutarci abbiamo un [feed RSS](https://feeds.feedburner.com/GruppoFacebookTerremotocentroitalia) che raccoglie tutti i post scritti.

Segnala casi di *spam* o i post volutamente a taglio politico o strumentale ad altri scopi. Il post segnalato deve essere rimosso se chi amministra / modera il gruppo conferma che non è appropriato. Approva tutti gli utenti che fanno richiesta di iscrizione.

Per evitare doppioni, una volta inserite le informazioni nel Google Sheet, segnala con un commento che il post è stato preso in carico. Ad esempio, puoi scrivere: *Ok, inserito in http://terremotocentroitalia.info/donazioni/, apparirà a breve* - ricordati di cambiare il link perché si riferisca alla sezione opportuna del nostro sito.

## Il foglio "Raccolte fondi"

- Non preporre "IBAN" o "BIC" alle informazioni nei relativi campi: l'intestazione di colonna sarà inserita automaticamente dal template del sito!

- "Descrizione": usa il campo solo per eventuali informazioni aggiuntive sulla destinazione del denaro, oppure a metodi per donare che non siano bonifico o bollettino postale (ad esempio, numeri di telefono, versamenti online, consegna di persona, etc). **Assolutamente non inserire qui l'IBAN, il numero di conto corrente postale** o altre info che hanno già una colonna dedicata.

- "Intestazione": intestazione del conto, se diversa dal contenuto del campo "Chi". Se disponibile, indica anche l'indirizzo dell'intestatario.

- "IBAN": compila il campo come segue, indicando tutti gli IBAN disponibili, se più di uno. La banca d'appoggio non è fondamentale, ma inseriscila se indicata.

    IT01A 23456 78901 234567890123, presso Banca XY, filiale ZZ

- "Conto Corrente Postale" e "Causale": sfruttare gli appositi campi. ANCORA NIENTE MAIUSCOLE, grazie :wink: 

- "Link": **è importante che tu inserisca una fonte**, per garantire la verificabilità delle informazioni; meglio il sito ufficiale della raccolta, piuttosto che articoli di giornale/riviste.

## Informazioni tecniche

Lo script [`csvupdate.sh`](https://github.com/emergenzeHack/terremotocentro/blob/master/scripts/csvupdate.sh) provvede a caricare su Github gli aggiornamenti fatti.

I dati presenti sul sito sono scaricati da uno [sheet *mirror*](https://docs.google.com/spreadsheets/d/1WL5BuoKQRM560VNctYOeDeineLeBwP7vtFlwltasASM/) dello sheet di lavoro. Il mirror aggiunge alcuni identificativi interni. **Per aggiungere colonne, devi andare anche a modificare il mirror** di conseguenza, modificando l'istruzione che importa i dati dal foglio di lavoro.

*(`TODO`: l'aggiornamento avviene in tempo reale? o solo ogni 5-10 minuti? chi fa girare lo script?)*