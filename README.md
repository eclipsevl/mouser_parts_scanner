# Parts scanner

Phone web app that scans the 2D DataMatrix code on distributor component bags
(ECIA / ISO 15434 labels, as used by Mouser and others) with a live camera view
and keeps a library of your parts.

- Live camera: point at the square 2D code, it beeps and opens the part.
- Reads manufacturer part number, manufacturer, quantity, PO, order and country of origin.
- Scanning a part you already have adds to its quantity and keeps a per-bag history.
- Part details filled in automatically: Mouser Search API (free key, saved only on the phone) and the
  JLCPCB/LCSC catalogue via jlcsearch.tscircuit.com (no key). Description, value, package, category,
  Mouser and LCSC numbers, datasheet link. "Fill missing details" updates the whole library.
- Search, categories, locations, +/- stock, CSV export and import.
- Data stays in the phone's browser (localStorage). Export a CSV now and then as a backup.

Hosted with GitHub Pages; the camera needs HTTPS, which Pages provides.

Barcode decoding: [zxing-wasm](https://github.com/Sec-ant/zxing-wasm) 3.1.6 (zxing-cpp), bundled as
`zxing-reader.js` and `zxing_reader.wasm`.
