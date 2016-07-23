## Confronto con i dati pubblicati sul sito

Tra i dati pubblicati sul sito di [AMAT](http://www.amat.pa.it/index.php?Itemid=140) e il file GTFS ci sono delle discrepanze. Alcune sono delle lacune e verranno risolte (così da email ricevuta il 22/07/2016), altre non lo sono.

Alcuni elementi utili forniti da AMAT:

- La linea `NAVETTA CIVICO`, in realtà, è una navetta interna all'Ospedale Civico, per la quale si dubita possa esserci un reale interesse della collettività per quel che riguarda la pianificazione degli spostamenti cittadini-
- La `NAVETTA EXPRESS` indicata sul sito AMAT coincide con quella che nel feed GTFS viene denominata con il nome breve `EXPR`; i requisiti espressi nel documento General Transit Feed Specification non consentono di denominarla con un nome più lungo
- le linee `224P`, `628P` ed in generale le linee il cui nome termina con il carattere “P” designano i cosiddetti “prolungamenti” delle corrispondenti linee da cui esse stesse sono ricavate. Alcune linee, come la 224 e la 628, effettuano alcune corse in prolungamento verso un terzo terminale ma poiché il documento General Transit Feed Specification non prevede tale possibilità ed al fine di comprendere le corse di prolungamento nel feed GTFS, in modo da non escludere gli orari di tali corse nei vari ed eventuali trip planner, si è pensato di raggrupparle all'interno di nuove linee fittizie, le cui denominazioni sono ricavate dai nomi delle linee di provenienza, con l’aggiunta del carattere “P” finale. Le corse in prolungamento, sul sito AMAT, sono indicate con il carattere *. 