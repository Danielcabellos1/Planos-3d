# Appartamento 13 · Visita virtuale 3D

Visita virtuale realistica dell'Appartamento 13 (Residenza Telve Centro), modellato in scala dalla planimetria in PDF. Funziona nel browser, su telefono e computer, senza installare nulla.

## Cosa offre

- **Tour guidato**: un percorso automatico attraverso ingresso, zona giorno, cucina, bagni e stanze.
- **Visita** e **Vista 360°**: ci si muove toccando il pavimento, come in un tour immobiliare; la vista 360° ruota da sola e sul telefono si può usare il giroscopio.
- **Modello** e **Pianta**: l'appartamento intero senza soffitto, da ruotare a 360°, oppure visto dall'alto.
- **Giorno / Notte**: sole da sud che entra da finestre e lucernari, oppure luce calda delle lampade.
- **Resa realistica**: quando la vista è ferma l'immagine si affina da sola (ombre morbide, luce dal cielo, antialiasing); riflessi e luce indiretta sono presi dalla stanza stessa.
- **Misura**: due tocchi sul pavimento e si legge la distanza in metri.
- **Arredi** e **Finiture**: si spostano, ruotano e aggiungono mobili; si cambiano pavimento, pareti e tessuti.
- **Importa pianta**: converte in 3D un'altra pianta (immagine o PDF) segnando una misura nota.

## Misure

Scala ricavata dalle quote della planimetria: porta d'ingresso 0,90 × 2,10 m, finestre 1,20 × 1,30 m, portefinestre 1,20 × 2,30 m e 2,30 × 2,30 m, lucernari 0,70 × 1,20 m. Altezza interna ipotizzata: 2,70 m. Gli arredi sono indicativi.

## Pubblicazione con GitHub Pages

Settings → Pages → *Deploy from a branch* → ramo `main`, cartella `/ (root)`.

Realizzato con [Three.js](https://threejs.org) 0.170.

## Risorse di terzi

- Divano, sedia e pianta: modelli glTF di esempio Khronos (GlamVelvetSofa, SheenChair © Wayfair; DiffuseTransmissionPlant © Darmstadt Graphics Group), licenza [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- Texture del parquet: derivata da `hardwood2` degli esempi di three.js (licenza MIT).

Sui telefoni la resa usa automaticamente una modalità leggera e stabile. Aggiungi `?hq` all'indirizzo per forzare la qualità alta, o `?lite` per la modalità leggera.
