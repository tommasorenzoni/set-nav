# Casa Genitori, set navigabile

Previz navigabile del set "Casa Genitori" (ingresso e salone con sala da pranzo), esportato da Blender e visualizzato con three.js. Non richiede installazione né compilazione: sono file statici.

## Pubblicarlo con GitHub Pages

1. Carica tutto il contenuto di questa cartella nella radice di un repository.
2. In **Settings > Pages** scegli **Deploy from a branch**, ramo `main`, cartella `/ (root)`.
3. Dopo un minuto la pagina risponde su `https://<utente>.github.io/<repository>/`.

## Provarlo in locale

Aprire `index.html` con un doppio clic non funziona (il browser blocca il caricamento del modello da `file://`). Serve un piccolo server, per esempio:

    python3 -m http.server 8000

e poi `http://localhost:8000`.

## Contenuto

- `index.html`: la pagina, con tutto il codice dell'interfaccia.
- `casa_genitori.glb`: il set (geometria, materiali, texture e le sei camere dei bozzetti).
- `garden.jpg`: il giardino dietro le finestre.
- `vendor/three/`: three.js r170 e i moduli usati, copiati in locale (licenza MIT, vedi `vendor/three/LICENSE`).

Piante da Poly Haven (CC0). Texture dei materiali e fondale del giardino generati con Higgsfield.

## Aggiornare il set

Il modello è una fotografia del file Blender. Dopo una modifica in Blender va riesportato in glTF binario (`casa_genitori.glb`, con camere, modificatori applicati, solo oggetti renderizzabili) e sostituito qui.
