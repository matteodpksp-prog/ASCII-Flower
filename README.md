# 🌹 Rose ASCII 3D

Un giardino botanico digitale interattivo realizzato in **HTML5 e Three.js**, in cui tre rose tridimensionali prendono vita attraverso una crescita procedurale fluida, composte interamente da cifre numeriche e caratteri speciali in stile terminale.

## ✨ Caratteristiche Principali

* **Rendering a Caratteri ASCII**: Ogni fiore (stelo, spine, foglie, pistillo e petali avvolti) è renderizzato tramite uno shader personalizzato che mappa caratteri tipografici (`0-9`, `/`, `\`, `|`, `-`, `_`) nello spazio 3D.
* **Crescita in Tempo Reale**: Le rose sbocciano gradualmente dal basso verso l'alto all'avvio della pagina.
* **Completamente Immobile e Nitido**: Ottimizzato per mantenere la massima leggibilità dei caratteri senza rotazioni o distrazioni automatiche.
* **Controlli Liberi (Zoom & Pan)**: 
  * **Zoom / Allontanamento**: Tramite la rotellina del mouse o *pinch-to-zoom* su dispositivi touch.
  * **Rotazione**: Trascina con il tasto sinistro del mouse o con un dito.
  * **Spostamento (Pan)**: Trascina con il tasto destro.
* **Prestazioni Fluide (60 FPS)**: Grazie al rendering condizionale su richiesta (*on-demand rendering*), il consumo della GPU scende a zero una volta completata la crescita, garantendo zero lag anche su smartphone e tablet.

---

## 🚀 Come Visualizzarlo Online (GitHub Pages)

Puoi aprire e testare il progetto direttamente dal browser in pochi secondi tramite **GitHub Pages**:

1. Assicurati che il file principale si trovi nella radice del repository con il nome esatto `index.html`.
2. Vai su **Settings** (Impostazioni) del tuo repository su GitHub.
3. Nel menu di sinistra, seleziona **Pages**.
4. Sotto **Branch**, seleziona il ramo `main` (o `master`) e la cartella `/ (root)`, quindi clicca su **Save**.
5. Dopo circa un minuto, GitHub genererà il link pubblico in cima alla pagina da cui accedere al giardino 3D.

---

## 💻 Esecuzione Locale

Non è richiesto alcun server o installazione di dipendenze (Node.js, NPM, ecc.) poiché le librerie di Three.js vengono caricate tramite CDN ufficiali (`unpkg`).

1. Clona o scarica questo repository sul tuo computer.
2. Assicurati di avere il file `index.html`.
3. Apri il file `index.html` con qualsiasi browser moderno (Chrome, Firefox, Safari, Edge).

---

## 🛠️ Tecnologie Utilizzate

* **HTML5 / CSS3**: Per il reset della pagina a schermo intero e la gestione del canvas WebGL.
* **JavaScript (ES Modules)**: Per la logica di generazione procedurale delle geometrie botaniche.
* **Three.js (v0.160.0)**: Per la gestione della scena 3D, della telecamera prospettica e dei controlli orbitali (`OrbitControls`).
* **GLSL Shaders**: Per il calcolo customizzato della dimensione dei punti in base alla distanza e la gestione della texture atlas dei caratteri.

---

## 📄 Licenza

Questo progetto è distribuito sotto licenza MIT. Sentiti libero di usarlo, modificarlo e condividerlo.