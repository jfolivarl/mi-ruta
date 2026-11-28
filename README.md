# Mi Ruta

**Mi Ruta** convierte una ruta a pie en un juego, para ir solo o acompañado.

Cada parada es un **nivel**, con su ilustración y un texto corto. El **punto azul con el banderín** sois vosotros moviéndoos por el mapa. Al entrar en el **círculo de 60 m** de una parada, se pone **OK**. Después hacéis el **reto** (de foto, de juego o de búsqueda), **plantáis la bandera y coronáis el nivel**.

La app va con la **hora real**: dice qué toca ahora, cuánto queda y si vais con retraso.

Web: https://jfolivarl.github.io/mi-ruta/

## Rutas

Al abrir la app sale **Mis rutas**: una tarjeta por ruta, con sus lugares y una breve descripción. Arriba hay un **filtro por país** con la banderita de cada uno.

| Ruta | País | Cómo es |
|---|---|---|
| Conquista Zaragoza | España | Un día a pie |
| Conquista Castellón | España | Un día del centro al mar |
| Del Grao a Benicàssim | España | A pie o en bici junto al mar (unos 11 km) |
| Conquista Valladolid | España | Ruta corta |
| Conquista León | España | Ruta corta |
| Conquista Toulouse | Francia | Un día a pie |
| Conquista Lugano | Suiza | Una mañana, mejor en Navidad |
| Conquista Como | Italia | Una tarde, mejor en Navidad |
| Tren Bernina | Suiza | Un día de tren |
| Conquista Milán | Italia | Un día a pie |

Todas se pueden hacer cuando queráis: no tienen fecha fija y la app va con la hora real del día que salgáis.

- **Castellón:** el Parque Ribalta, la Plaza Mayor, la Concatedral y el Fadrí, el Mercado Central, el puerto del Grao, un arroz (Ca La Mary, Tasca del Puerto o Casa Lola) y la playa del Pinar con el Planetario.
- **Del Grao a Benicàssim:** el puerto del Grao, el Planetario, las playas del Pinar y del Gurugú, el Pirulí, la Torre de Sant Vicent, la Ruta de las Villas y las Bodegas Carmelitano.
- **Zaragoza:** el Pilar, el Puente de Piedra, la Seo, el Mercado Central, tapeo en El Tubo, la plaza de España y la Aljafería.
- **Valladolid:** Plaza Mayor, San Pablo y San Gregorio, la catedral y la Antigua, pinchos y el Campo Grande.
- **León:** la catedral, Casa Botines, San Isidoro, tapeo en el Barrio Húmedo y San Marcos.
- **Toulouse:** Saint-Sernin, el Capitole, el mercado Victor Hugo, Les Jacobins, la Daurade y el Pont Neuf.
- **Lugano:** Ayuntamiento y Piazza della Riforma, mercadillos de Navidad, el lago, el Parco Ciani y el funicular del Monte Brè.
- **Como:** el Duomo, la Città dei Balocchi y el lago iluminado.
- **Tren Bernina:** St. Moritz y el Bernina Express (glaciar de Morteratsch, curva de Montebello, Lago Bianco, Alp Grüm) hasta Tirano.
- **Milán:** el Duomo, la Galleria, la Scala, el Camparino y Aperol al atardecer en los Navigli.

Las horas de buses y trenes son orientativas: se cambian tocándolas en «Cómo vais».

## Qué tiene

- **Completa y Exprés.** La exprés hace solo las paradas imprescindibles y la comida.
- **Círculos por importancia.** Grande con doble aro: imprescindible. Mediano: recomendada. Pequeño: si da tiempo.
- **Paradas sin lugar fijo.** El desayuno y algunas comidas no llevan a ningún sitio: se coronan con el reto.
- **Ubicación.** «Sígueme» activa o apaga la ubicación. La **N** pone el norte arriba y os lleva a vuestra posición. El punto azul lleva un haz hacia donde miráis.
- **Llévame.** Navegación a pie por las calles, con flecha («gira a la izquierda en 20 m»). Al tocar las indicaciones se despliegan todos los pasos. Las rutas las calcula OpenStreetMap; sin conexión, una flecha de brújula apunta al destino.
- **Reloj.** El recuadro del mapa muestra la hora, lo que toca y si vais con retraso. Al tocarlo se abre **«Cómo vais»**, con la ruta total, el itinerario y el tipo de ruta.
- **Ampliar.** Pone el mapa a pantalla completa.
- **Cambiar el plan.** En «Cómo vais», al tocar una hora se ajustan todas las siguientes. La ✕ quita una parada; «Recuperar todas» devuelve la ruta original.
- **Añadir paradas.** Al tocar el mapa aparece «Añadir parada». Se pone nombre, hora, tipo de reto (foto, juego o búsqueda) e importancia (tamaño del círculo).
- **Recompensas.** XP, rangos, insignias y un álbum con las fotos. En el trofeo se ven todos los logros conseguidos.
- **Reiniciar partida.** En Mis rutas, cada ruta empezada tiene «Reiniciar partida» (se pulsa dos veces): la deja como viene por defecto.
- **Copia de seguridad.** En «Cómo vais», «Guardar copia» guarda en un solo archivo la partida de todas las rutas empezadas, con las fotos. «Recuperar copia» la carga, también en otro móvil: cada ruta vuelve a su sitio, sea cual sea la ruta abierta.
- **Capas del mapa.** Azul, Callejero, Relieve y Satélite.
- **Todo en el móvil.** Se instala en la pantalla de inicio. El progreso y las fotos se guardan solo en el propio móvil.

## Archivos (todos sueltos en la raíz)

| Archivo | Para qué sirve |
|---|---|
| `index.html` | Toda la app: estilo, ilustraciones, rutas y funcionamiento |
| `logo.png` | Logo de Mi Ruta |
| `leaflet.js`, `leaflet.css`, `LICENSE-leaflet.txt` | Mapa Leaflet 1.9.4 |
| `manifest.webmanifest` | Instalarla como app |
| `icon-192.png`, `icon-512.png`, `icon-maskable.png`, `apple-touch-icon.png` | Iconos de la app |
| `README.md` | Este archivo |

## Cómo añadir o cambiar una ruta

Todo está en `index.html`, en bloques con su título en mayúsculas:

- **MIS RUTAS**: las tarjetas del inicio (nombre, país, fechas, lugares y dibujo).
- **RUTA · …** y **RUTAS · …**: fecha, paradas, horas, textos, coordenadas (`lat` y `lng`), importancia (`nivel` 3, 2 o 1) y restaurantes a elegir.
- **EL JUEGO** y los bloques `Object.assign(JUEGO, …)`: el reto y la insignia de cada parada, y su hora en la ruta exprés.
- **ILUSTRACIONES · …**: un dibujo por parada, con el mismo identificador que la parada.

Una parada sin `lat` ni `lng` no lleva a ningún sitio y se corona solo con el reto. Para sacar las coordenadas de un sitio, en Google Maps se mantiene pulsado y se copian.

Autor: **Juan Felipe Olivar Londoño**

Mapas © OpenStreetMap y Esri · Rutas a pie: FOSSGIS / OSRM · Leaflet 1.9.4 (licencia BSD-2).
