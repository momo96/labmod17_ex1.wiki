# TUTORIAL FORCHETTA
1.	## INSERIMENTO IMMAGINE OGGETTO
### Dopo aver scelto l’oggetto da modellare, scattare tre fotografie che rappresentino l’oggetto in tre viste perpendicolari tra loro (PV, PL e PO).
### Creare un Box senza grande spessore in cui inserire l’immagine, cliccare dunque su Material Editor e selezionare nella finestra il tasto Standard e inserire tramite Bitmap l’immagine scattata dell’oggetto. Fare per i tre piani lo stesso procedimento.
2.	## INIZIO MODELLAZIONE
### Scegliere un piano in cui iniziare a modellare (nel caso presentato è stato scelto PO) e disegnare un Piano per semplicità è meglio creare più piani in cui dividere l’oggetto. Tenendo selezionato il piano appena disegnato selezionare nella finestra laterale Modify. Da questa finestra cercare il modificatore Edit Poly. Questa azione permette di lavorare sulle componenti del piano disegnato, io ho lavorato sui Vertici. Lavorando sui vertici è possibili modificare l’andamento del piano seguendo la linea guida dell’immagine di riferimento.![](https://raw.githubusercontent.com/momo96/labmod17_ex1/master/img/tutorial/A.JPG)
3.	## MODELLAZIONE E UNIONE
### Dopo aver realizzato il primo dente dell’oggetto, eseguire il medesimo procedimento per gli altri elementi dell’oggetto. Realizzati gli elementi di base (nel mio caso ho creato 7 piani… 3 per il manico in ferro e 4 per i denti della forchetta) si possono unire attraverso il comando Move tenendo attivo lo snap vertex per essere agevolati e più precisi nell’unione.![](https://raw.githubusercontent.com/momo96/labmod17_ex1/master/img/tutorial/B.JPG)![](https://raw.githubusercontent.com/momo96/labmod17_ex1/master/img/tutorial/D.JPG)![](https://raw.githubusercontent.com/momo96/labmod17_ex1/master/img/tutorial/E.JPG)
4.	## CURVATURA
### Uniti i piani che formano l’oggetto posso modificare lo spessore selezionando nella finestra Edit Poly il comando Extrude. Per capire di quanto estrudere bisogna osservare lo spessore dell’oggetto nell’immagine di riferimento (PO).
### Estruso l’oggetto procedo con la curvatura delle parti. Seleziono dunque solo una parte alla volta e attraverso il comando Rotate, senza snap angle attivi, cercare di ruotare il piano seguendo una curva il più simile possibile all’originale.
### Laddove è necessario che un piano abbia un’angolazione diversa tra inizio e fine, seleziono solo i Quads dove avviene il cambio di pendenza e ruotare solamente quelli.![](https://raw.githubusercontent.com/momo96/labmod17_ex1/master/img/tutorial/F.JPG)
5.	## MANICO
### Per realizzare il manico della forchetta partire da un cilindro e attraverso Edit Poly mantenere solo un quarto del cilindro iniziale. Modificando ora le basi attraverso l’estrusione del vertice centrale e di modificare i quads laterali con il comando Scale per conferire all’oggetto una superfice affusolata alle estremità.
### Creato un quarto del manico si può creare l’intero manico attraverso il comando Mirror. Specchiando prima lungo asse Y e il risultato ottenuto lungo l’asse Z, si è in grado di ottenere il manico completo.![](https://raw.githubusercontent.com/momo96/labmod17_ex1/master/img/tutorial/G.JPG)
6.	## POSIZIONAMENTO DEL MANICO
### Disporre il risultato precedente nella corretta posizione attraverso gli snaps toggle. Da ricordare che il manico dovrà seguire la stessa angolatura del piano precedetemente ruotato.
7.	## SWIFT LOOP
### Dopo aver applicato il Turbosmooth all’oggetto si può notare la necessità di applicare dei nuovi loop alle parti create per rendere la curva più rigorosa ed evitare delle eccessive smussature.
### I loop nuovi possono essere aggiunti dal comando Edit Poly e selezionando il tasto Swift Loop, i loop che si aggiungono sono creati sia in orizzontale che in verticale. La posizione e la densità può variare in base all’effetto desiderato. Nel mio caso ho scelto di creare i denti della forchetta più spigolosi e il resto un po’ più morbido.![](https://raw.githubusercontent.com/momo96/labmod17_ex1/master/img/tutorial/H.JPG)
8.	## FINALE
### Applicare dunque il turbosmooth con le modifiche applicate ai loop nel punto precedente e proseguire con il render.![](https://raw.githubusercontent.com/momo96/labmod17_ex1/master/img/tutorial/I.JPG)

