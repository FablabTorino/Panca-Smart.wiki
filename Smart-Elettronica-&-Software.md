### Schema dell'elettronica e stima di costi e consumi

Le funzionalità smart della panchina sono divise in due categorie:
* di base (wifi, ricarica usb)
* extra (sensori ambientali, luci, schermo informativo)

La panchina sarà autonoma dal punto di vista energetico quindi le funzionalità saranno erogate solo se necessarie/richieste. 
Per questo scopo la panchina avrà un pulsante di attivazione delle funzionalità smart, che poi si disattivano automaticamente dopo un periodo di inattività.

Per le funzionalità wifi sarà usato zeroshell che permette di gestire gli accessi, i log degli stessi, le funzionalità di routing, vpn etc. [zeroshell](https://zeroshell.org/)

La parte di controllo a basso livello e monitoraggio ambientale sarà fatta tramite arduino con un datalogger su sd.

L'alimentazione al momento è prevista tramite batterie al gel che offrono un buon compromesso di potenza e cicli di ricarica. [battteria](https://www.orange-marine.it/batterie-nautiche/1535-batteria-nautica-gel-deep-cycle-12-v.html?LGWCODE=1535;111971&gclid=EAIaIQobChMIj_2t5sjm3gIV06SaCh1q-gbnEAQYASABEgI4sfD_BwE)

I pannelli solari, servono a mantenere cariche le batterie.
[pannelli](https://it.aliexpress.com/item/solar-panel-200w-placa-solar-100w-monocrystalline-solar-cell-100w-solar-battery-25-year-free-maintenance/32288755057.html)

Il controller della ricarica gestisce i pannelli, batterie e alimentazione.
[regolatore](https://it.aliexpress.com/item/Strumenti-di-MPPT-REGOLATORE-di-Carica-Solare-Solare-del-Pannello-di-Batteria-Regolatore-Dual-USB-Display/32923413103.html)

Abbiamo disegnato lo schema con i componenti che quasi sicuramente andranno a comporre la panca, ipotizzando che la wifi venga attivata da un pulsante e funzionerà per 8h al giorno (in totale e non continuative):
* Raspberry Pi: per la gestione di Zeroshell (o di quel che sarà) e dei dati raccolti sugli utenti
* Router: per erogare la wifi (dopo in chat è uscita l'ipotesi che non serva, ma basti la RPi, da verificare!)
* Arduino (quale poi si vedrà): per gestire l'accensione della RPi e fare data logging dei dati ambientali.
* Sensori ambientali (temperatura, umidità, pressione atmosferica, pioggia, rumore ecc.) e un RTC per poter mettere il microcontrollore in sleepmode.
* almeno due prese USB type A da 2A ciascuna.
* alimentatore: tutte i device lavorano con i 5V e in totale consuma almeno 8A.

Consumi:

Ipotizzando che il sistema consumi 8A a 5V per 8h al giorno e 0.2A per il restante tempo (Arduino e i sensori accesi ogni tot tempo) abbiamo stimato che al giorno verranno consumati circa 300Wh. Inoltre il costo per questi componenti si aggira attorno ai 300€.
Abbiamo anche fatto qualche calcolo per dimensionare le eventuali batterie necessarie ipotizzando la necessità di essere autonomi per 8 giorni (vedi schema). Approfondiremo questo argomento quando ci saranno delle bozze della panchina con delle misure (probabilemente prossima riunione).

![schema](https://raw.githubusercontent.com/FablabTorino/Panca-Smart/master/wiki/img/photo_report-20181121.jpg)

### BOM (Bill of materials)

#### Servizi
Fornitura Wifi e raccolta dati ambientali

| Nome | Quantità | Prezzo unit. | Subtot. | Produttore | Info | Vendor | 
| --- | --- | --- | --- | --- | --- | --- |
| Raspberry Pi 3B+ | 1 | €29,47 | €29,47 | Raspberry Pi | [RPi page](https://www.raspberrypi.org/products/raspberry-pi-3-model-b-plus/) | [RS](https://it.rs-online.com/web/p/kit-di-sviluppo-per-processori-e-microcontrollori/1373331/)  | 
| Scatola di derivazione | 1 | €4,08 | €4,08 | ABB | [datasheet](https://docs-emea.rs-online.com/webdocs/0af8/0900766b80af841f.pdf) | [RS](https://it.rs-online.com/web/p/scatole-di-derivazione/0454943/) |  
| Arduino MKRZero | 1 | €21,04| €21,04 | Arduino | [Arduino page](https://store.arduino.cc/arduino-mkrzero) | [Mouser](https://www.mouser.it/ProductDetail/Arduino/ABX00012?qs=sGAEpiMZZMve4%2fbfQkoj%252bDrLpsCEkRH%2fsVuAkjNxdLI%3d) |
| SD Card 8GB | 2 | €10,28 | €20,56 | ScanDisk | - |  [Mouser](https://www.mouser.it/ProductDetail/SanDisk/SDSDQAF3-008G-XI?qs=sGAEpiMZZMtyMAXUUxCBE5IlUgcznewuJv6wdUEqC5VvM7ANo%2FiD6Q==) | 
| BME680 | 1 | €19,65 | €19,65 | Adafruit | [datasheet](https://cdn-shop.adafruit.com/product-files/3660/BME680.pdf) | [Mouser](https://www.mouser.it/ProductDetail/Adafruit/3660?qs=W0yvOO0ixfFypXCClAyRMg%3d%3d) |
| Step-Down 5V@3A | 1 | €8,69 | €8,69 | Adafruit | [datasheet](https://cdn-shop.adafruit.com/datasheets/MP2307_r1.9.pdf) | [Mouser](https://www.mouser.it/ProductDetail/Adafruit/1385?qs=sGAEpiMZZMsMyYRRhGMFNorfz5JdG1wzTvKAskwn8tY%3D) |
| Illuminated pushbutton | 1 | €1,31 | €1,31 | Adafruit | [product page](https://www.adafruit.com/product/1439) | [Mouser](https://www.mouser.it/ProductDetail/Adafruit/1439?qs=sGAEpiMZZMsMyYRRhGMFNpWzrZR5ylXGGeRzl9p6NJE%3D) |
| Modulo relè | 1 | €2,53 | €2,53 | Seeed Studio | [datasheet](https://raw.githubusercontent.com/SeeedDocument/Grove-Relay/master/res/Relay_Datasheet.pdf) | [Mouser](https://www.mouser.it/ProductDetail/Seeed-Studio/103020005?qs=sGAEpiMZZMuLbNBUzHtSwz%252BKfhGlZ0BeGVGgkAhnLDzhmVWRNVUJUQ%3D%3D) |
| E3372 modem LTE | 1 | €49,99 | €49,99 | Huawei | - | [Amazon](https://www.google.com/url?q=https://www.amazon.it/Huawei-E3372-High-Speed-Surfstick-Chiavetta-Internet/dp/B011BRKPLE/&sa=D&ust=1554903611953000&usg=AFQjCNEGL_kq3S_yqigYJHu5GTn8kWU7Sg) |


#### Alimentazione
Ricarica solare e prese USB

| Nome | Quantità | Prezzo unit. | Subtot. | Produttore | Info | Vendor | 
| --- | --- | --- | --- | --- | --- | --- |
| Pannelli solari | 2 | €155 | €155 | Aliexpress | ND | [Pannelli](https://it.aliexpress.com/item/solar-panel-200w-placa-solar-100w-monocrystalline-solar-cell-100w-solar-battery-25-year-free-maintenance/32288755057.html) |
| Regolatore di carica | 1 | €20 | €20 | Aliexpress | ND | [Regolatore](https://it.aliexpress.com/item/Strumenti-di-MPPT-REGOLATORE-di-Carica-Solare-Solare-del-Pannello-di-Batteria-Regolatore-Dual-USB-Display/32923413103.html) |
| Batterie gel (110Ah) | 2 | €211.90 | €423,80 | orange-marine | ND | [Batteria](https://www.orange-marine.it/batterie-nautiche/1535-batteria-nautica-gel-deep-cycle-12-v.html) |
| Prolunga USB tipo A | 2 | €14,86 | €29,72 | Amphenol | [datasheet](https://www.mouser.it/datasheet/2/18/Amphenol_08162018_USBA-1389436.pdf) | [Mouser](https://www.mouser.it/ProductDetail/Amphenol-Pcd/USBAPSCC2203A?qs=sGAEpiMZZMsgIz308WEU0x0022UdA98a3NWy%252BdFZUQavf3G1yHdFVw%3D%3D) |
| Morsetti batteria | 1 | €8,99 | €8,99 | Amazon | - | [Amazon](https://www.amazon.it/EnRise-Connettori-Batteria-Terminali-Morsetti/dp/B07C3ZGF3B) |
| Connettore diramazione femmina | 1 | €11,19 | €11,19 | ABB | - | [RS](https://it.rs-online.com/web/p/connettori-per-fotovoltaico/1368624/) | 
| Connettore diramazione maschio | 1 | €11,36 | €11,36 | ABB | - | [RS](https://it.rs-online.com/web/p/connettori-per-fotovoltaico/1368623/) | 
| Connettori a pannello | 1 | €6,27 | €6,27 | Multi Contact | - | [RS](https://it.rs-online.com/web/p/connettori-per-fotovoltaico/7947243/) |
| Connettori cavo pannello solare | 1 | €9,99 | €9,99 ||| [Amazon](https://www.amazon.it/Pasway-HC4-PV10C-connettori-pannelli-impermeabili/dp/B01N0VP1WQ/?th=1)|


#### Diagramma a blocchi
![block diagram](https://raw.githubusercontent.com/FablabTorino/Panca-Smart/master/wiki/img/block-diagram.png)    
[block-diagram.draw.io](https://raw.githubusercontent.com/FablabTorino/Panca-Smart/master/wiki/block-diagram.draw.io). Made with [draw.io](https://www.draw.io/).

#### Storage dei dati
I dati vengono salvati su scheda SD ogni minuto in formato JSON.   
Esempio:
```json
{
  "time": 1554128881,
  "wakeup time": 1554128521,
  "data": {
    "battery": 12.4,
    "solar": 12.5,
    "backup battery": 3.5
  },
  "weather": {
    "temperature": 23.5,
    "humidity": 65.5,
    "pressure": 115000,
    "gas_resistance": 24
  }
}

```


