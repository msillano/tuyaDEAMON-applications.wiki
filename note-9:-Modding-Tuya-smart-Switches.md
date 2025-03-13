# Esplorazione delle Potenzialità di Personalizzazione e Integrazione

**Introduzione:**

 Volevo esplorare le possibilità di modifica (modding) degli interruttori smart Tuya, partendo dalla [constatazione](https://www.facebook.com/groups/tuyaitalia/permalink/1601909300443417/) che la tensione ai capi dell'interruttore fisico di controllo è tipicamente una tensione continua a bassa tensione (3.3V o 5V), isolata galvanicamente dal circuito di potenza a 230V. Questa caratteristica apre scenari interessanti per l'integrazione di sensori e microcontrollori, permettendo di creare 'device Tuya custom'.

### Analisi dell'Interruttore Smart

* **Dispositivo di Test:** Un interruttore smart [Zigbee economico](https://it.aliexpress.com/item/1005005875932568.html) è stato utilizzato come piattaforma di test.

![full001](https://github.com/user-attachments/assets/5526c2b4-8f3b-400d-9d63-45ec7e69cd55)

* **Identificazione dei Punti di Alimentazione:** L'analisi del circuito ha rivelato la felice presenza sia di tensione a 5V (per l'alimentazione del relè) che a 3.3V (per l'elettronica di controllo), entrambe isolate dalla rete elettrica. I condensatori elettrolitici più grandi sono stati identificati come punti di prelievo comodi per queste tensioni (vedi figura).
* **Caratteristiche del Pin di Input:** Il pin di input dell'interruttore è collegato a un resistore da 6.8K verso +3.3V, con una soglia di attivazione di circa 1.4V.
* **Warning:** Una serie ravvicinata di ON/OFF (chattering, contatto instabile...) mette lo switch in una condizione di 'pairing' (luce blu lempeggiante) da cui si esce solo riassociandolo all'HUB (con cambio di nome automatico).


### Esempio 1: Rivelatore di Fiamma DIY

![smartodiy](https://github.com/user-attachments/assets/aa2f31be-f7fe-4c35-86f4-c6d47d3bf05e)

Da una [serie di post](https://www.facebook.com/groups/tuyaitalia/permalink/1543046892996325/), è risultato che NON esistono sul mercato allarmi Tuya per fiamme libere! Buona occasione per un dispositivo Tuya compatibile DIY.

![image](https://github.com/user-attachments/assets/bfd57a5a-3507-4ab2-805d-2bc537dfc0cd)

 * È stato realizzato un prototipo di rivelatore di fiamma utilizzando un sensore IR ad alta sensibilità e un comparatore con soglia regolabile utilizzando un [modulo per Ardiuno](https://it.aliexpress.com/item/1005007581633099.html).
 * _nota: questo modulo fa parte di una serie di [37 sensori per Arduino](https://it.aliexpress.com/w/wholesale-37-arduino-sensor.html) molto diffusa_.
 * Il modulo è alimentato a 3.3V e il suo output digitale è collegato al pin di input dell'interruttore smart.
 * Il collegamento è molto semplice, in tutto tre fili: GND, +3.3V, DO: in pratica una sola saldatura (+3.3V): GND e IN sono disponibili sui morsetti!
 * Il sistema ha dimostrato un'elevata sensibilità, rilevando la fiamma di un accendino a distanze di 50-70 cm.
 * Versione definitiva. E' collegato internamente un solo filo, a +3.3V. Massa ed input sono presi dai morsetti esterni! _Nota: l'uso di 3 connettori permette di sostituire il modulo 'fire' con [altri moduli della serie](https://www.adrirobot.it/37_in_1_sensor_module_board_set_kit_for_arduino/)_!
 
![definitivo](https://github.com/user-attachments/assets/f4bbe185-4abd-4b20-b782-9afa9a90b78f)

### Esempio 2: Integrazione con ESP32

Il prossimo progetto userà microcontrollore ESP01 per elaborare i segnali dei sensori. _Non vedo particolari problemi, anche se la limitazione di un solo bit di output riduce un po' il campo di applicazione: devo ancora trovare l'applicazione killer!_ <br>
Una introduzione all'uso di ESP32 in device custom in [questo articolo](https://github.com/msillano/tuyaDEAMON-applications/wiki/note-5:-Watchdog-for-IOT).

Progetto
Per rimanere sul semplice, come è il caso per un 'proof of concept', prendiamo la demo Arduino 'blink' forse il programmino più semplice e famoso. In questo caso trasformiamo lo smart relay in un lampeggiatore!
Aggiungiamo qualche funzionalità: ON/OFF e la possibilità di cambiare la frequenza! 
Ma come? Abbiamo a disposizione solo uno switch smart! Si può però aggiungere un'interfaccia HTTP-REST in ESP32 come canale ausiliario. Cioè usare per il controllo URL di questo tipo: `http://196.128.12.1:8765/miosystem/blink03/OFF`.
(Volendo si potrebbe aggiungere un'interfaccia MQTT, ma è più complessa e richiede un broker MQTT esterno).



**Considerazioni Tecniche:**

* L'isolamento galvanico tra il circuito di controllo a bassa tensione e il circuito di potenza a 230V è un aspetto cruciale per la sicurezza e la possibilità di effettuare modifiche.
* La conoscenza delle caratteristiche elettriche del pin di input (tensione, corrente, soglia di attivazione) è fondamentale per l'integrazione di sensori e microcontrollori.
* L'utilizzo di un microcontrollore ESP32 apre la strada a funzionalità più avanzate, come l'elaborazione di segnali complessi e la comunicazione wireless.
* Il comparatore è standard, senza isteresi, quindi può 'chatterare' facilmente, con la conseguenza che lo smart relay entra in modalità 'pairig'.
