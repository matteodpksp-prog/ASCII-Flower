# Fiore ASCII 3D Infinito

Un giardino botanico digitale interattivo realizzato in **HTML5 e Three.js**, in cui un'intera aiuola di fiori tridimensionali prende vita attraverso una crescita procedurale fluida, composta interamente da cifre numeriche e caratteri speciali in stile terminale.

A ogni apertura della pagina viene generata una specie diversa, incrociando casualmente due delle 124 specie botaniche disponibili. La scena mostra un esemplare principale al centro e un giardino di 14-20 steli o boccioli della stessa specie disposti su anelli concentrici.

## Caratteristiche principali

- **Rendering a caratteri ASCII**: ogni fiore (stelo nervato, spine, foglie scolpite, sepali, stami con antere e petali in 3D) è renderizzato tramite uno shader personalizzato che mappa caratteri tipografici (`0-9`, `/`, `\`, `|`, `-`, `_`) nello spazio tridimensionale.
- **124 specie di fiori**: ogni specie ha parametri propri (numero di strati, petali per strato, apertura, curvatura, larghezza e lunghezza dei petali, proporzione del disco, numero di stami, presenza di spine, forma delle foglie) e un set di palette cromatiche dedicate.
- **Specie sempre diverse**: due archetipi vengono incrociati con un fattore di ibridazione casuale, arricchito da leggere variazioni di tonalità, per un esemplare unico a ogni caricamento.
- **Composizione a giardino**: un fiore principale centrale e numerosi companion (boccioli o steli completi) disposti su due anelli concentrici attorno ad esso.
- **Crescita in tempo reale**: i fiori sbocciano gradualmente dal basso verso l'alto, con un breve flash luminoso sul punto di nascita di ogni carattere.
- **Vista dall'alto inclinata**: la telecamera parte da una prospettiva dall'alto con un'inclinazione di circa 43 gradi, non perfettamente verticale.
- **Controlli liberi**:
  - **Zoom / allontanamento**: rotellina del mouse o pinch-to-zoom su dispositivi touch.
  - **Rotazione**: trascina con il tasto sinistro del mouse o con un dito.
  - **Spostamento (pan)**: tasto destro del mouse o Shift + trascina.
- **Prestazioni fluide**: il loop di rendering si ferma automaticamente quando la crescita è terminata e la telecamera è ferma, azzerando il consumo di CPU e GPU.

## Come vederlo online (GitHub Pages)

1. Assicurati che il file principale si chiami esattamente `index.html` e si trovi nella radice del repository.
2. Vai su **Settings** del repository su GitHub.
3. Nel menu di sinistra seleziona **Pages**.
4. Sotto **Branch** scegli il ramo `main` (o `master`) e la cartella `/ (root)`, poi premi **Save**.
5. Dopo circa un minuto GitHub genera il link pubblico della pagina.

## Esecuzione locale

Non serve alcun server o installazione di dipendenze: Three.js e OrbitControls vengono caricati da CDN.

1. Clona o scarica il repository.
2. Apri il file `index.html` con un browser moderno (Chrome, Firefox, Safari, Edge).

## Tecnologie utilizzate

- **HTML5 / CSS3**: pagina a schermo intero e gestione del canvas WebGL.
- **JavaScript**: logica di generazione procedurale delle geometrie botaniche.
- **Three.js r128**: scena 3D, telecamera prospettica e controlli orbitali (`OrbitControls`, con fallback manuale per zoom, rotazione e pan).
- **GLSL Shaders**: calcolo personalizzato della dimensione dei punti in base alla distanza, gestione della texture atlas dei caratteri e colorazione per parte anatomica.

## Le 124 specie di fiori

Elenco completo delle specie presenti in `BOTANICAL_ARCHETYPES`:

1. Rosa
2. Loto
3. Girasole
4. Tulipano
5. Giglio
6. Dalia
7. Orchidea
8. Fiore di Ciliegio
9. Crisantemo
10. Peonia
11. Ibisco
12. Margherita
13. Papavero
14. Camelia
15. Narciso
16. Giunchiglia
17. Iris
18. Freesia
19. Mughetto
20. Campanula
21. Fiore di Melo
22. Mandorlo
23. Susino
24. Lavanda
25. Gelsomino
26. Magnolia
27. Gardenia
28. Leucantemo
29. Astro
30. Zinnia
31. Echinacea
32. Dente di Leone
33. Fiordaliso
34. Ranuncolo
35. Anemone
36. Fresia doppia
37. Strelitzia
38. Alstroemeria
39. Hellebo
40. Delphinium
41. Aconito
42. Lupino
43. Salvia
44. Rododendro
45. Azalea
46. Buganvillea
47. Bouganvillea rosa
48. Iperico
49. Fiore di pesco
50. Dalia cactus
51. Strelitzia regale
52. Protea
53. Warata
54. Canna
55. Calla
56. Amaryllis
57. Gladio
58. Nontiscordardime
59. Pervinca
60. Geranio
61. Pasque
62. Violetta
63. Erica
64. Gerbera
65. Ciclamino
66. Achillea
67. Lantana
68. Begonia
69. Lantana gialla
70. Eschscholzia
71. Calendula
72. Ortensia
73. Petunia
74. Tagete
75. Viola del pensiero
76. Giacinto
77. Garofano
78. Gaura
79. Gazania
80. Portulaca
81. Fucsia
82. Primula
83. Elleboro
84. Agapanto
85. Lobelia
86. Agerato
87. Liatris
88. Camomilla
89. Cicoria selvatica
90. Malva
91. Bucaneve
92. Croco
93. Viola mammola
94. Digitale
95. Aquilegia
96. Nigella
97. Silene
98. Echium
99. Prunella
100. Tanaceto
101. Adonide
102. Gittaione
103. Linaria
104. Corbezzolo
105. Glicine
106. Lilla
107. Orchidea Falena
108. Cimbidio
109. Scarpetta di Venere
110. Stella di Natale
111. Anturio
112. Lisianthus
113. Plumbago
114. Cuor di Maria
115. Calceolaria
116. Cineraria
117. Gipsofila
118. Allium ornamentale
119. Astilbe
120. Amaranto
121. Passiflora
122. Fiore di loto
123. Ninfea
124. Cardo dei lanaioli

## Licenza

Questo progetto è distribuito sotto licenza MIT. Sentiti libero di usarlo, modificarlo e condividerlo.
