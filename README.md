# Demo

Demo statica della dashboard Lare: temperatura e umidità di casa, grafico combinato,
METAR/TAF, webcam e consumi.

- Sito: <https://ihelgi.github.io/demo/>
- Dati: istantanea **di esempio** (sintetica) in `data-1.json`, `data-7.json` e `data-30.json` per 24 ore, 7 giorni e 30 giorni. Non sono dati live.
- Pubblicazione: GitHub Pages dal branch `main`, root del repository.
- Aggiornamento: sostituire i tre JSON con un nuovo export mantenendo la stessa struttura, poi fare commit e push.

## Schede

- **TEMPERATURA** e **UMIDITÀ**: sensori interni (Living, Bathroom) e meteo esterno
  (San Lazzaro). La temperatura è mostrata in gradi interi arrotondati per difetto
  (come in Lare), l'umidità in punti percentuali.
  Solo nella scheda **TEMPERATURA** cade una neve interattiva (powder-snow): all'avvio
  non c'è neve, poi i fiocchi si posano sulla linea grigia appena sopra gli orari e il
  manto cresce lentamente fino a circa metà grafico; si può spingere, raccogliere in
  palline e impilare. Passando a un'altra scheda la neve viene sospesa e nascosta;
  con `prefers-reduced-motion` non cade nessun fiocco (resta solo la neve posata).
  Preset e tetto del manto sono nelle costanti `SNOW_*` in `index.html`.
- **COMBINATO**: temperatura e umidità dello stesso sensore su doppio asse.
- **METAR/TAF**: bollettino LIPE (Bologna) grezzo o tradotto al tocco.
- **WEBCAM**: griglia delle webcam del Latemar ordinata per quota; il tab compare
  solo se i JSON contengono il campo `webcam` con almeno una camera.
- **CONSUMI**: diagramma di Sankey dei consumi dei dispositivi, con selettori per
  condizionatore, deumidificatore, lampada e PC; disponibile in landscape o su desktop.

La pagina è la stessa di `lare/web/index.html`, adattata a percorsi relativi
(`./`), a titolo e messaggi della demo, al caricamento dei dati dai file statici
`data-N.json` invece che da `/api/data` e con l'aggiunta della neve.

## Neve

`powder-snow.global.js` è il bundle globale di
[koren850/powder-snow](https://github.com/koren850/powder-snow) (v0.1.0, licenza MIT,
copia in `LICENSE-powder-snow`), compilato dal sorgente perché non è pubblicato su npm.
La neve vive nella zona `#snow-zone`, che contiene `#chart-wrap` più una fascia
libera ai lati della barra (18 px su mobile, 36 px su desktop) senza allargare il
grafico. Dentro c'è `#snow-stage`, allargato di 48 px per lato oltre la zona visibile
e ritagliato da `overflow: hidden` e dal `clip-path` del canvas: quello spazio serve
solo a dare respiro fisico alle palline che cadono, così non restano incastrate contro
il bordo del target. `#snow-ledge` è l'appoggio invisibile largo quanto `chartArea` e
allineato a `chartArea.bottom`; `#snow-floor` è un solido invisibile sotto la barra,
sempre largo quanto `chartArea`, che impedisce a neve e palline di attraversarla.
Il plugin Chart.js `snowLedge` aggiorna posizione e ritaglio a ogni render. Il canvas
della neve è ritagliato sotto la barra nella colonna del grafico: non cade nulla sopra
gli orari o più in basso, mentre ai lati della barra neve e palline possono cadere
nella fascia laterale. `ground: false` evita che si accumuli sul fondo.

Costanti in `index.html`:

- `SNOW_START_DEPTH = 0`: si parte da zero (primi accumuli dopo ~15 s).
- `SNOW_SURFACE_DEPTH = 3`: il tetto massimo vanilla (`85 × 3 ≈ 255 px` teorici);
  sul grafico desktop il manto si ferma poco sotto metà area (~185 px).
- Crescita, pendenza e dimensione massima delle palle restano i default vanilla di
  powder-snow (`growth: 1×`, `steepness: 1×`, `maxRadius: 32 px`): niente override.

`powder-snow.patch` è il diff locale sul sorgente upstream (commit `342b8a8`): corregge
solo le vecchie braccia/faccia che restavano quando un pupazzo passa da 2 a 3 palle
(ora sfumano anche se il giunto inferiore tiene), con test di regressione. Per
ricostruire il bundle: applicare la patch al sorgente, `npm install`,
`npm run build --workspace powder-snow` (Node 22) e copiare
`packages/powder-snow/dist/powder-snow.global.js` qui.

## Dati

Ogni file `data-N.json` ha la stessa struttura della risposta `/api/data` di Lare:

- `sensors`: elenco sensori (`mac`, `name`, `color`, `points` come `[timestamp, temp, hum]`,
  `latest`); il meteo esterno ha `external: true`.
- `days`, `generated`, `schedule_minutes`.
- `metar`: `station`, `name`, `metar`, `taf`, `updated`.
- `webcam`: `{ "cameras": [{ "name", "altitude", "url", "link" }] }`, ordinate dalla
  quota più alta alla più bassa. Senza questo campo (o con `cameras` vuoto) il tab
  WEBCAM resta nascosto. Le immagini restano sui server esterni (feratel): il
  browser le scarica direttamente.

File: `index.html`, `chart.umd.min.js`, `powder-snow.global.js`, `powder-snow.patch`,
`LICENSE-powder-snow`, `manifest.webmanifest`, `favicon.svg`, `icon-180.png`,
`icon-192.png`, `icon-512.png`, `data-1.json`, `data-7.json`, `data-30.json`.
