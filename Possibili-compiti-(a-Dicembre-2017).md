Documento in continua evoluzione, per ora è scritto coi piedi, prendete tutto con le pinze e chiedete se volete chiarimenti su qualche sezione! In ogni caso ampliate le vostre conoscenze via Google, e prendete appunti per le fonti che trovate, potrebbero tornarvi utili sia a breve che a lungo termine, e non solo a voi personalmente 

 
Sulla Peacock 4 implementeremo un sistema elettronico modulare, basato su CAN bus. Un abbozzo “completo” è tracciato schematicamente / cripticamente in questo disegno: https://goo.gl/sFEc2H  

# CAN bus 

Can bus costituisce uno standard per la costruzione di reti wired per la trasmissione delle informazioni tra sistemi che operano in tempo reale.  

Il bus fisicamente consiste in una coppia di fili intrecciati, chiusa a entrambe le estremità su una resistenza da 120 ohm. 

I nodi che si collegano ad una rete CAN bus sono generalmente costituiti da almeno tre parti: 

1. Una CPU (arduino, raspberry, stm32 ecc...) - La CPU è quella che "usa" o "genera" i dati che vengono trasmessi. 

1. Un controller CAN - Il controller è un dispositivo hardware dedicato che gestisce il bus rispettando lo standard, la comunicazione con la CPU avviene tramite dei buffer. Spesso il controller è integrato nello stesso chip del microcontrollore, ma esistono controller separati che comunicano alla CPU via SPI (esempio MCP2515 disponibili in officina). 

1. Un transceiver CAN - Il transceiver converte tra i livelli logici TTL del controller e i segnali differenziali (bilanciati) che possono viaggiare sul bus. Questo è sempre esterno al micocontroller (tranne che in questo caso https://www.nxp.com/docs/en/brochure/75017050.pdf, https://it.rs-online.com/web/p/microcontroller/7413939/ , da prendere in considerazione). 

Documento tecnico redatto da Texas Instruments, descrive l'implementazione a livello hardware, l'indirizzamento, le priorità, la risoluzione dei conflitti... http://www.ti.com/lit/an/sloa101b/sloa101b.pdf 

Un aspetto di cui dobbiamo occuparci in fase di progettazione è la fattibilità di fare passare la quantità di dati di cui abbiamo bisogno su un solo bus, dovremo fare dei conti e un po’ di prove. 

Un altro aspetto interessante è l'utilizzo di protocolli di livello più alto che si appoggino sul CAN bus, già standardizzati, alcuni nomi: 
https://en.wikipedia.org/wiki/CAN_bus#CAN-based_higher-layer_protocols 

# Motore 

La gestione del motore ha priorità su qualunque altra cosa per quanto riguarda il reparto elettronica. 
Il motore è un KTM 690 LC4. È correntemente montato al banco prova con il suo cablaggio originale e qualche modifica (abominevole il modo in cui controlliamo la valvola a farfalla). Appena si torna dalle vacanze il cablaggio andrà rifatto da zero, contestualmente all'inserimento e configurazione della centralina Motec M800 (http://www.motec.com/filedownload.php/M400_M600_M800_M880_Manual_A5.pdf?docid=1087) su cui i motoristi fanno affidamento. Andrebbe progettato in 3D il cablaggio, appoggiato alla scansione 3D / CAD già esistente per il motore, magari in un modo che permetta l'utilizzo di un cablaggio identico (persino nella lunghezza dei fili) anche sulla macchina stessa. Per alcuni sensori originali non troviamo i datasheet, per cui bisognerà sostituirli o fare reverse-engineering. 

# Sistema di tracciamento della macchina 

Realizzare da zero un sistema che determini la posizione della macchina e la traiettoria in pista al fine di effettuare delle analisi accurate durante le prove in pista: servirà soprattutto al reparto Dinamica e Powertrain, ma anche al simulatore per disegnare i circuiti. 

Il sistema avrà bisogno di un ricevitore GPS, per migliorare la precisione potrebbe compiere sensor fusion con dati aggiuntivi estratti dal CAN bus, come angolo di sterzo, velocità delle ruote, accelerazioni inerziali... 

# Power distribution module 

Equivalente della scatola dei fusibili/rele che trovate in ogni auto commerciale, potrebbe essere realizzata in carbonio (rivestito internamente di materiale isolante) o stampata in plastica. Internamente i relè e fusibili potremmo montarli saldati su PCB o su zoccoli appositi per facilitarne la sostituzione, alcuni relè dovranno essere controllati in maniera digitale, cioè tramite un MCU collegato al CAN bus, per essere integrati nel sistema di sicurezza dell'ETC. 

# ETC 

Sarà costituita da due schede, una vicina alla centralina del motore (VCU) e una vicina ai pedali (DIU). Quella vicina ai pedali legge la posizione del pedale dell'acceleratore, legge la pressione dei due circuiti idraulici del freno e pensavamo anche l'angolo di sterzo, confronta i dati per compiere alcuni controlli di sicurezza e trasmette una richiesta alla seconda scheda che riconverte i valori in analogico e li usa per ingannare la Motec (che non accetta valori in ingresso sul CAN bus...) 

# Cruscotto 

Se ne occupa già Ishak, ci sarà una GUI su un display controllata da una Raspberry Pi ZERO, alcune preoccupazioni stanno sorgendo circa possibili latenze, che potrebbero essere colmate dall'utilizzo di un MCU che lavori in parallelo per controllare quelle parti su cui vogliamo evitare latenza: contagiri e contamarce, che avranno in ogni caso dei LED/display a 7 segmenti dedicati. 
Il cruscotto ha grande importanza al design event, in cui ci si concentra molto sull'interfaccia e la comodità del pilota, per cui aggiungere piccole funzionalità carine è sempre una buona idea. 

# Datalogging e telemetria 

Dispositivo che legga dati dal CAN bus e li salvi su una scheda SD, possibilmente con data e ora corretti, potrebbe essere un oggetto banale ma lo sviluppo potrebbe continuare per vie interessanti: codifica, compressione, possibilità di scaricare i dati su di un pc senza la rimozione della scheda SD... 

La telemetria serve per trasmettere dalla macchina agli ingegneri dati di natura prevalentemente diagnostica, ma il sistema Wifi su cui è basato potrebbe essere sfruttato anche per la trasmissione bi-direzionale di altre cose, dati salvati, impostazioni per le centraline del veicolo, comunicazione vocale al pilota... 

Il ponte wifi che usiamo ora è basato due Ubiquiti bullet M2, uno montato sulla macchina, con una antenna da 8dBi (https://goo.gl/M25jJ9), l'altro su un palo che viene piantato a terra con una antennona da 15 dBi (https://goo.gl/zRZJmp).  
L'antennona gigante ce l'abbiamo solo noi ed è, oserei dire, imbarazzante montarla alle gare. 
Il router montato sulla macchina è collegato via Ethernet alla scheda Nucleo, mi piacerebbe eliminare questo intramezzo di ethernet sfruttando qualcosa tipo zigbee o moduli wifi.  

Moduli radiomobili (2g 3g ecc) sono probabilmente da scartare, ne ho discusso con il prof Gambi e mi ha detto che se c'è un po' di congestione sull' access point più vicino siamo fregati. 
Abbiamo comprato un modulo esp8266 (Esp07s), è un microcontroller che include l'hardware per il wifi. Si può programmare in C / Arduino, sfruttando le librerie LWIP per gestire l'accesso alla rete (le stesse della nucleo con ethernet). Inoltre ha un connettorino UFL per antenne esterne, va testato e confrontato con la soluzione esistente. 

# Comunicazione con il pilota 

Questo aspetto va affrontato seriamente, l'anno scorso usavamo una radiolina FM nascosta nella macchina, e il pilota ci si attaccava con le cuffiette, cosa vietata dal regolamento. È una cosa che serve in pratica e vale PUNTI al design event. Potrebbe essere integrata con il sistema wifi della telemetria, se risulta conveniente. 

# Schede di acquisizione 

Per leggere i sensori hall delle ruote (che serviranno per il traction control) e i potenziometri che misurano l'escursione delle sospensioni vorremo dedicare uno o più dispositivi. Questi devono semplicemente leggere, convertire, e trasmettere, ma se ci ficchiamo in mezzo del filtraggio possiamo permetterci di trasmettere i dati sul CAN bus meno spesso. 

# Sensore inerziale 

L'anno scorso abbiamo usato delle MPU6050, si sono bruciate, credo per colpa dei fili i2c troppo lunghi o delle eccessive temperature a cui sono stati esposti. Anche qui la soluzione è data dal CAN bus: scheda dedicata che legge la IMU, fa un bel filtraggio fatto bene e trasmette su CAN. Per misurare l'accelerazione idealmente bisogna posizionarlo nel baricentro, che di solito è vicino alla schiena del pilota, ma forse si possono anche fare dei filtraggi intelligenti per elidere le accelerazioni di Coriolis che misureremmo altrimenti. 

# Possibili modi di dividere i lavori 

Ognuno sceglie un elemento e lo realizza da inzio a fine, confrontandosi continuamente e sincronizzando i passi della realizzazione con gli altri elementi 

Altre idee? (siete benvenuti a modificare questo documento) 

# Modo di procedere 

1. Studio e documentazione 

1. Progettazione concettuale 

1. Schema elettrico 

1. Prototipo (breadboard/millefori/arduino/jumper...) 

1. Programmazione 

1. Test con eventuale ritorno ad un punto precedente  

1. Progettazione PCB 

1. Verifica del PCB 

1. Stesura di documentazione 

1. Ordinazione del PCB 

1. Assemblaggio 

Scatola stampata in 3D e connettori automotive 

Gloria eterna 