***

<h1>Manule D'Uso della Chat</h1>

***

<p>Questa applicazione sfrutta il protocollo <b>UDP</b> per comunicare con il server e viceversa. Nei prossimi Sottocapitoli potete trovare la teoria e le istrzuioni per creare un DatagramSocket, una classe in Java che ci permette di communicare in rete con il protocollo UDP.</p>

***

<h2>La Classe DatagramSocket</h2>

<p>La Classe <b>DatagramSocket</b> ci permette di usare una connessione "Connection-less" per mandare e ricevere pachetti. I pachetti possono essere create usando la Classe <b>DatagramPacket</b>, che vedremo nel prossimo sottocapitolo. <br> Per Creare un DatagramSocket bastera scrivere:</p>

`DatagramSocket ds = new DatagramSocket();`

<p>Cosi facendo creiamo un nuovo <b>DatagramSocket</b> bindato a una <b>porta casuale</b>, gentilmente offerta dal Sistema Operativo. Invece per creare un DatagramSocket nel quale decidiamo noi la porta bastera aggiungere la porta come paramentro:<p>

`DatagramSocket ds = new DatagramSocket(1077);`

<p>Cosi abbiamo creato un DatagamSocket bindato a una porta da noi scelta. Una cosa molta importante da notare e che questa porta potrebbe essere già stata riservata ad un altro socket, in tal caso il costruttore ci lancerà un eccezione che dobbiamo gestire con un <b>try-catch</b>, in entrambi i due casi visti sopra: <p>

`try {` <br> `DatagramSocket ds = new DatagramSocket();`<br>` } catch (Exception ex) {`<br> `System.out.println("Errore")` <br> `}`

<h2>La Classe DatagramPacket</h2>