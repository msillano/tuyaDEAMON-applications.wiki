#Modding smart Switches: Esplorazione delle Potenzialità di Personalizzazione e Integrazione

**Introduzione:**

 Volevo esplorare le possibilità di modifica (modding) degli interruttori smart Tuya, partendo dalla [constatazione](https://www.facebook.com/groups/tuyaitalia/permalink/1601909300443417/) che la tensione ai capi dell'interruttore fisico di controllo è tipicamente una tensione continua a bassa tensione (3.3V o 5V), isolata galvanicamente dal circuito di potenza a 230V. Questa caratteristica apre scenari interessanti per l'integrazione di sensori e microcontrollori, permettendo di creare 'device Tuya custom'.

###Analisi dell'Interruttore Smart

* **Dispositivo di Test:** Un interruttore smart [Zigbee economico](https://it.aliexpress.com/item/1005005875932568.html) è stato utilizzato come piattaforma di test.

![full001](https://github.com/user-attachments/assets/5526c2b4-8f3b-400d-9d63-45ec7e69cd55)

* **Identificazione dei Punti di Alimentazione:** L'analisi del circuito ha rivelato lafelice presenza sia di tensione a 5V (per l'alimentazione del relè) che a 3.3V (per l'elettronica di controllo), entrambe isolate dalla rete elettrica. I condensatori elettrolitici più grandi sono stati identificati come punti di prelievo comodi per queste tensioni.
* **Caratteristiche del Pin di Input:** Il pin di input dell'interruttore è collegato a un resistore da 6.8K verso +3.3V, con una soglia di attivazione di circa 1.4V.



###Esempio 1: Rivelatore di Fiamma DIY

![smartodiy](https://github.com/user-attachments/assets/aa2f31be-f7fe-4c35-86f4-c6d47d3bf05e)

Da una [serie di post](https://www.facebook.com/groups/tuyaitalia/permalink/1543046892996325/), è risultato che NON esistono sul mercato allarmi Tuya per fiamme libere! Buona occasione per un dispositivo Tuya compatibile DIY.

![image](https://github.com/user-attachments/assets/bfd57a5a-3507-4ab2-805d-2bc537dfc0cd)

    * È stato realizzato un prototipo di rivelatore di fiamma utilizzando un sensore IR ad alta sensibilità e un comparatore con soglia regolabile [per ardiuno](https://it.aliexpress.com/item/1005007581633099.html).
    * _nota: questo modulo fa parte di una serie di [37 sensori per Arduino](https://it.aliexpress.com/w/wholesale-37-arduino-sensor.html) molto diffusa_.
    * Il sensore è stato alimentato a 3.3V e il suo output digitale è collegato al pin di input dell'interruttore smart.
    * Il sistema ha dimostrato un'elevata sensibilità, rilevando la fiamma di un accendino a distanze di 50-70 cm.
   
* **Esempio 2: Integrazione con ESP10:**
    Il prossimo progetto userà microcontrollore ESP10 per elaborare i segnali dei sensori. In realtà la limitazione di un solo bit di output riduce un po' il campo di applicazione: devo ancora trovare l'applicazione killer!
  
**Considerazioni Tecniche:**

* L'isolamento galvanico tra il circuito di controllo a bassa tensione e il circuito di potenza a 230V è un aspetto cruciale per la sicurezza e la possibilità di effettuare modifiche.
* La conoscenza delle caratteristiche elettriche del pin di input (tensione, corrente, soglia di attivazione) è fondamentale per l'integrazione di sensori e microcontrollori.
* L'utilizzo di un microcontrollore ESP10 apre la strada a funzionalità più avanzate, come l'elaborazione di segnali complessi e la comunicazione wireless.


**Conclusione:**

L'articolo fornisce una panoramica interessante sulle possibilità di modifica degli interruttori smart economici. L'approccio pratico e l'analisi tecnica dettagliata rendono l'articolo utile per chiunque sia interessato a esplorare le potenzialità di questi dispositivi.








Qualche giorno fa ho scoperto quanto segue:
> La tensione presente ai capi dell'interruttore fisico di controllo è quindi una tensione continua a bassa tensione, tipicamente 3.3V o 5V, e non è in tensione rispetto alla massa del circuito di potenza a 230V. (fonte https://www.facebook.com/groups/tuyaitalia/permalink/1601909300443417/)

Questo mi ha fatto intravvedere ampie possibilità di modding, ho deciso subito di esplorarle.

###Smart Switch
Ho usato uno smart switch che avevo disponibili: [Zigbee economico](https://it.aliexpress.com/w/wholesale-37-arduino-sensor.html), senza marca. Costo: da 5.50 a 3.75€.
Primo passo è stato aprirlo e trovare punti comodi per prelkevare l'alimentazione: ho cercato i condensatori elettrolitici più grandi, in quanto comodi punti di saldatura.

![full001](https://github.com/user-attachments/assets/5526c2b4-8f3b-400d-9d63-45ec7e69cd55)

Ho avuto una piacevole sorpresa: sono disponibili sia 5V, usate per il relay, che 3,3V usate per l'elettronica, galvanicamente non collegate alla rete!
Analizzando le caratteristiche del pin di input non a massa, ho trovato che si tratta di un resistore circa da 6.8K collegato a +3.3V. La soglia di scatto è abbastanza netta a 1,4 V.

### Esempio 1: allarme fuoco
Avendo a disposizione una serie sperimentale di [37 sensori per Arduino](https://it.aliexpress.com/w/wholesale-37-arduino-sensor.html), ho scelto di utilizzare come prototipo rivelatore di fiamma: da una [serie di post](https://www.facebook.com/groups/tuyaitalia/permalink/1543046892996325/), è risultato che NON esistono sul mercato allarmi Tuya per fiamme libere! Buona occasione per un dispositivo Tuya compatibile DIY.

![image](https://github.com/user-attachments/assets/bfd57a5a-3507-4ab2-805d-2bc537dfc0cd)
composto da un ricevitore IR ad alta sensibilità seguito da un comparatore, con soglia regolabile (vedi https://it.aliexpress.com/item/1005007581633099.html).
Il montaggio è banale, si limita a 3 fili: GND, +3.3V, DO.Ha funzionato al primo colpo, rilevando la fiamma di un accendino a 50-70 cm!

### Esempio 2: ESP10
Il passo successivo è usare un micro ESP10 per processare i segnali. In realtà la limitazione di un solo bit di output riduce un po' il campo di applicazione: devo ancora trovare l'applicazione killer!
