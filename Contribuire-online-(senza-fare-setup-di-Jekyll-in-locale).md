È possibile contribuire al progetto (e testare le vostre modifiche, prima di creare la pull request) direttamente online, senza clonare il repository e fare il setup di ruby e Jekyll in locale. 

Per lavorare online bisogna:
* Creare un fork del repository principale del progetto
* Andare nei settings del fork e selezionare il branch master come "Source" nella sezione Github Pages
* Fare un commit (anche vuoto, aggiungendo uno spazio al README)

In questo modo verrà generata la Github Page associata al vostro fork all'indirizzo https://vostronick.github.io/terremotocentro. Adesso potete lavorare modificando i file direttamente dall'editor di Github e, una volta risolta la issue, creare la pull request. 

# Possibili problemi
* La pagina generata non ha CSS e JS corretti (404 dei file). SOLUZIONE: tutti gli URL del sito sono generati a partire da `url` e `baseUrl` del file `_config.yml` modificarli con l'url della vostra pagina e `/terremotocentro` come baseUrl. NON COMMITTARE LA MODIFICA AL CONFIG.YML.