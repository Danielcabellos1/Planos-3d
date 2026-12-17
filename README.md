# Appartamento 13 · Visita virtuale 3D

Visita virtuale realistica dell'Appartamento 13 (Residenza Telve Centro), modellato in scala dalla planimetria in PDF. Funziona nel browser, su telefono e computer, senza installare nulla.

## Cosa offre

- **Tour guidato**: un percorso automatico attraverso ingresso, zona giorno, cucina, bagni e stanze.
- **Visita** e **Vista 360°**: ci si muove toccando il pavimento, come in un tour immobiliare; la vista 360° ruota da sola e sul telefono si può usare il giroscopio.
- **Modello** e **Pianta**: l'appartamento intero senza soffitto, da ruotare a 360°, oppure visto dall'alto.
- **Giorno / Notte**: sole da sud che entra da finestre e lucernari, oppure luce calda delle lampade.
- **Rendering fotorealistico** (computer): quando la vista è ferma, la scena viene calcolata con path tracing (ray tracing fisico, come un render architettonico): luce del sole e del cielo reale che entra dalle finestre, rimbalzi di luce, riflessi e ombre morbide. L'immagine si affina in pochi secondi; l'indicatore in basso a destra mostra i campioni calcolati.
- **Cielo reale**: fotografia HDR a 360° di una strada italiana, usata come sfondo e come fonte di luce.
- **Misura**: due tocchi sul pavimento e si legge la distanza in metri.
- **Arredi** e **Finiture**: si spostano, ruotano e aggiungono mobili; si cambiano pavimento, pareti e tessuti.
- **Importa pianta**: converte in 3D un'altra pianta (immagine o PDF) segnando una misura nota.

## Misure

Scala ricavata dalle quote della planimetria: porta d'ingresso 0,90 × 2,10 m, finestre 1,20 × 1,30 m, portefinestre 1,20 × 2,30 m e 2,30 × 2,30 m, lucernari 0,70 × 1,20 m. Altezza interna ipotizzata: 2,70 m. Gli arredi sono indicativi.

## Pubblicazione con GitHub Pages

Settings → Pages → *Deploy from a branch* → ramo `gh-pages`, cartella `/ (root)`.

Realizzato con [Three.js](https://threejs.org) 0.170.

## Risorse di terzi

- Divano, sedia e pianta: modelli glTF di esempio Khronos (GlamVelvetSofa, SheenChair © Wayfair; DiffuseTransmissionPlant © Darmstadt Graphics Group), licenza [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- Cielo HDR: *San Giuseppe Bridge* e *Moonless Golf* di [Poly Haven](https://polyhaven.com) (CC0), sole separato dall'immagine.
- Path tracing: [three-gpu-pathtracer](https://github.com/gkjohnson/three-gpu-pathtracer) e three-mesh-bvh (licenza MIT).
- Texture del parquet: derivata da `hardwood2` degli esempi di three.js (licenza MIT).

Sui telefoni la resa usa automaticamente una modalità leggera e stabile. Aggiungi `?hq` all'indirizzo per forzare la qualità alta, o `?lite` per la modalità leggera. Sul computer `?nopt` disattiva il path tracing.
