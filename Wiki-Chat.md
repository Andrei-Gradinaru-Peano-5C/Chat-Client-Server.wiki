***

<h1>Manule D'Uso della Chat</h1>

***

<p>In questa Wiki potrete trovare le istruzioni d'suo, del client e del server, ed la teoria del protocollo usato. Questa applicazione sfrutta il protocollo <b>UDP</b> per comunicare con il server e viceversa. Nei prossimi Sottocapitoli potete trovare la teoria e le istrzuioni per creare un DatagramSocket, una classe in Java che ci permette di communicare in rete con il protocollo UDP.</p>

***

<h2>Client</h2>

<p>Appena avviamo il client ci verra richesto l'username, che deve essere di almeno 4 lettere</p>

![Richiesta Username](https://github.com/Andrei-Gradinaru-Peano-5C/Chat-Client-Server/blob/master/RichiestaUsername.JPG)

<p>Una volta Inserito un Username Valido si aprirà l'interfaccia grafica del Client, nella quale potremmo visualizzare ed 
 inviare messaggi</p>

![ClientVuoto](https://github.com/Andrei-Gradinaru-Peano-5C/Chat-Client-Server/blob/master/ClientVuoto.JPG)

<p>Per inviare un messaggio basterà inserire un messaggio nell'apposito JTextField in basso e premere INVIO oppure il puslante "Send". Cosi Facendo stabiliamo una connessione con il server</p>

![](https://github.com/Andrei-Gradinaru-Peano-5C/Chat-Client-Server/blob/master/ConfermaInvio.JPG)

<p>Se la l'indirizzo del Server e giusto ed la nostra connessione a internet e funzionante, riceveremo una conferma dell'avvenuto spedimento del messaggio, ovvero la conferma che il pacchetto e stato ricevuto e mandato tutti gli utenti collegati fino a quel momento, ma dato l'uso del protocollo UDP non possiamo esserne certi che tutti lo abbiamo ricevuto. Se e la prima volta che ci colleghiamo al Server ci verranno anche spediti gli ultimi 10 messaggi ricevuti dal Server (Se presenti)</p>

![History showcase](https://github.com/Andrei-Gradinaru-Peano-5C/Chat-Client-Server/blob/master/HsitoryShowcase.JPG)

<h2>Server</h2>

<p>Il Server ci permette di far comunicare tra di loro i client. Il server va sempre impostato su un Indirizzo IP ed una porta ben Nota a tutti, in modo tutti possano connettersi. Di Default la porta e impostata su 7000, ma si può cambiare con una piccola modifica la codice nella parte evidenziata:</p>

![Change prot](https://github.com/Andrei-Gradinaru-Peano-5C/Chat-Client-Server/blob/master/ServerPortChange.JPG)

<p>Nella console del Server possiamo osservare i messaggi ricevuti/inviati dai vari utenti, nonché altre dorme di feedback:</p>

![Server feedback](https://github.com/Andrei-Gradinaru-Peano-5C/Chat-Client-Server/blob/master/ServerOutput.JPG)

* 0 (Un qualsiasi numero partendo da 0) indica i numeri di utenti attualmente connessi
* chatserver.Client@a56fsew (locazione memoria nuovo client), solo quando un nuovo utente si connette
* Send History : 0 (Un numero da 0 a 9) indica che il numero di messaggi mandato al nuovo utente connesso, solo quando un nuovo utente si connette
* [Username] : messagge (quando si riceve un messaggio da un client) 

***

<h2>La Classe DatagramSocket</h2>

<p>La Classe <b>DatagramSocket</b> ci permette di usare una connessione "Connection-less" per mandare e ricevere pachetti. I pachetti possono essere create usando la Classe <b>DatagramPacket</b>, che vedremo nel prossimo sottocapitolo. <br> Per Creare un DatagramSocket bastera scrivere:</p>

`DatagramSocket ds = new DatagramSocket();`

<p>Cosi facendo creiamo un nuovo <b>DatagramSocket</b> bindato a una <b>porta casuale</b>, gentilmente offerta dal Sistema Operativo. Invece per creare un DatagramSocket nel quale decidiamo noi la porta bastera aggiungere la porta come paramentro:<p>

`DatagramSocket ds = new DatagramSocket(1077);`

<p>Cosi abbiamo creato un DatagamSocket bindato a una porta da noi scelta. Una cosa molta importante da notare e che questa porta potrebbe essere già stata riservata ad un altro socket, in tal caso il costruttore ci lancerà un eccezione che dobbiamo gestire con un <b>try-catch</b>, in entrambi i due casi visti sopra: <p>

`try {` <br> `DatagramSocket ds = new DatagramSocket();`<br>` } catch (Exception ex) {`<br> `System.out.println("Errore")` <br> `}`

<h2>La Classe DatagramPacket</h2>

<p>Questa classe permette di creare pacchetti da inviare/ricevere tramite un DatagramSocket. Un DatagramPacket contiene un buffer(contenete i dati), L'InetAddress e la porta del mittente (se ricevuto) oppure del destinatario (se da mandare).</p>

`byte buffer = new byte[8192]`<br>
`DatagramPacket dp = new DatagramPacket(buffer, buffer.length);`

<p>Nel esempio sopra e stato creato un pacchetto per ricevere, se vogliamo farne uno per mandare basterà specificare la port e l'IP del destinatario:</p>

`String mess = "Ciao"; //Messaggio da mandare`<br>
`byte buffer = new byte[mess.length];`<br>
`buffer = mess.getBytes("UTF-8");`<br>
`DatagramPacket dp = new DatagramPacket(buffer, buffer.length, InetAddress.getByName("127.0.0.1"), 1077);`

<p>Ora il pachetto e pronto per essere spedito, bastara mandarlo tramtie un DatagramSocket grazie al metodo send():</p>

`DatagramSocket ds = new DatagramSocket(1077);`
`ds.send(dp);`

<p>per restare in ascolto di un pacchetto basterà invece usare il metodo receive(), e trasformare il buffer nel formato dati a noi interessato</p>

`ds.receive(dp);`<br>
`String mess = new String(dp.getData(),"UTF-8"); // il nostro messaggio`