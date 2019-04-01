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

#### Bill of materials

| nome | quantità | prezzo unitario | totale | fornitore | info| link | 
| --- | ---- | ---- | --- | ---- | --- | --- |
| Raspberry PI B+ | 1 | €29,49 | €29,49 | RS | [RPi page](https://www.raspberrypi.org/products/raspberry-pi-3-model-b-plus/) | [RS](https://it.rs-online.com/web/p/kit-di-sviluppo-per-processori-e-microcontrollori/1373331/) [Mouser](https://www.mouser.it/ProductDetail/Raspberry-Pi/RPI3-MODBP-BULK?qs=sGAEpiMZZMve4%2fbfQkoj%252bFahespDt2PCtZmaxsahQ%252bo%3d) | 
| Arduino MKRZero | 1 | €21,04| €21,04 | Arduino | [Arduino page](https://store.arduino.cc/arduino-mkrzero) | [RS](https://it.rs-online.com/web/p/kit-di-sviluppo-per-processori-e-microcontrollori/1697584/) [Mouser](https://www.mouser.it/ProductDetail/Arduino/ABX00012?qs=sGAEpiMZZMve4%2fbfQkoj%252bDrLpsCEkRH%2fsVuAkjNxdLI%3d) [Digi-Key](https://www.digikey.it/product-detail/it/arduino/ABX00012/1050-1137-ND/6829065)  |
| SD Card | 2 | - | - | - | - | [RS](https://it.rs-online.com/web/c/computer-e-periferiche/archiviazione-dati-e-memorie/micro-sd/) [Mouser](https://www.mouser.it/Embedded-Solutions/Memory-Data-Storage/Memory-Modules-Memory-Cards/Memory-Cards/_/N-9pk9f/) [Digi-Key](https://www.digikey.it/products/it/memory-cards-modules/memory-cards/501) | 
| BME680 | 1 | €19,65 | €19,65 | Adafruit | [datasheet](https://cdn-shop.adafruit.com/product-files/3660/BME680.pdf) | [Mouser](https://www.mouser.it/ProductDetail/Adafruit/3660?qs=W0yvOO0ixfFypXCClAyRMg%3d%3d) |
| AM2302 (temp. e umidità) | 1 | €13,10 | €13,10 | Adafruit | [datasheet](https://cdn-shop.adafruit.com/datasheets/Digital+humidity+and+temperature+sensor+AM2302.pdf) | [Mouser](https://www.mouser.it/ProductDetail/Adafruit/393?qs=sGAEpiMZZMsMyYRRhGMFNjQer5SXmdKhqdCeGzcwTcI%3d) [Digi-Key](https://www.digikey.it/products/it/sensors-transducers/humidity-moisture-sensors/529?k=AM2302) |
| BMP280 Barometro | 1 | €8,70  | €8,70  | Adafruit| [datasheet](https://cdn-learn.adafruit.com/downloads/pdf/adafruit-bmp280-barometric-pressure-plus-temperature-sensor-breakout.pdf) | [Mouser](https://www.mouser.it/ProductDetail/Adafruit/2651?qs=sGAEpiMZZMvxSQPygxWTpQkikPvCfyGhD5IMKcncvnE%3d) [Digi-Key](https://www.digikey.it/product-detail/it/adafruit-industries-llc/2651/1528-1358-ND/5604371) |
| DS3231 RTC | 1 | €12,18 | €12,18 | Adafruit | [datasheet](https://learn.adafruit.com/adafruit-ds3231-precision-rtc-breakout/downloads) | [Mouser](https://www.mouser.it/ProductDetail/Adafruit/3013?qs=sGAEpiMZZMt7ScBeCnc0e%2fIrGirV2S%252bucZdFZyd6KSA%3d) |
| Pannelli | 2 | €155 | €155 | Aliexpress | ND | [Pannelli](https://it.aliexpress.com/item/solar-panel-200w-placa-solar-100w-monocrystalline-solar-cell-100w-solar-battery-25-year-free-maintenance/32288755057.html) |
| Regolatore | 1 | €20 | €20 | Aliexpress | ND | [Regolatore](https://it.aliexpress.com/item/Strumenti-di-MPPT-REGOLATORE-di-Carica-Solare-Solare-del-Pannello-di-Batteria-Regolatore-Dual-USB-Display/32923413103.html) |
| Batterie gel (110Ah) | 2 | €211.90 | €423,80 | orange-marine | ND | [Batteria](https://www.orange-marine.it/batterie-nautiche/1535-batteria-nautica-gel-deep-cycle-12-v.html) |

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


