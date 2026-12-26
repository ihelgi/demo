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
  manto cresce fino a poter coprire il grafico; si può spingere, raccogliere in palline
  senza limite di dimensione e impilare. Passando a un'altra scheda la neve viene
  sospesa e nascosta; con `prefers-reduced-motion` non cade nessun fiocco (resta solo
  la neve posata). Preset, crescita e limiti sono nelle costanti `SNOW_*` in `index.html`.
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
La neve vive nel palco `#snow-stage`, che contiene `#chart-wrap` più una fascia libera
ai lati della barra (18 px su mobile, 28 px su desktop) senza allargare il grafico, e
usa come appoggio `#snow-ledge`, un elemento invisibile allineato a `chartArea.bottom`
del grafico (aggiornato dal plugin Chart.js `snowLedge`). `#snow-ledge` è rientrato di
6 px per lato quanto il bordo libero del campo neve di powder-snow: il manto finisce
esattamente ai bordi della barra e neve e palline che superano il bordo cadono nella
fascia laterale. `ground: false` evita che si accumuli sul fondo, sopra gli orari.

Costanti in `index.html`:

- `SNOW_START_DEPTH = 0`: si parte da zero (primi accumuli dopo ~15 s).
- `SNOW_GROWTH = 2`, `SNOW_STEEPNESS = 8`, `SNOW_SURFACE_DEPTH = 8`: il manto cresce
  in fretta e può arrivare fino a ~680 px, coprendo tutto il grafico in pochi minuti
  (senza la pendenza maggiore la neve scivolerebbe via prima, fermandosi a un mucchio
  basso).
- `SNOW_MAX_RADIUS = 2000`: nessun tetto pratico alla dimensione delle palle; il
  limite reale è la neve disponibile.

`powder-snow.patch` è il diff locale sul sorgente upstream (commit `342b8a8`): corregge
le vecchie braccia/faccia che restavano quando un pupazzo passa da 2 a 3 palle (ora
sfumano anche se il giunto inferiore tiene), alza i massimi di `maxRadius` (60 → 2000),
`surfaceDepth` (3 → 10) e `steepness` (4 → 12), con test di regressione. Per ricostruire
il bundle: applicare la patch al sorgente, `npm install`,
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
