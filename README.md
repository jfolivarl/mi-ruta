# Mi Ruta

Aplicación web que convierte una ruta a pie en un juego por niveles. Funciona en el móvil, se instala en la pantalla de inicio y guarda todo en el propio dispositivo.

**Web:** https://jfolivarl.github.io/mi-ruta/

Cada parada es un nivel, con su ilustración, un texto breve y un reto. La posición del usuario se muestra en el mapa con un punto azul. Al entrar en el radio de 60 m de una parada, esta queda marcada como alcanzada. Al completar el reto (foto, juego o búsqueda), el nivel queda superado. La app sigue la hora real: indica la parada actual, el tiempo restante y si se va con retraso.

## Rutas incluidas

| Ruta | País | Formato |
|---|---|---|
| Conquista Zaragoza | España | Un día a pie |
| Conquista Castellón | España | Un día, del centro al mar |
| Del Grao a Benicàssim | España | Unos 11 km junto al mar, a pie o en bici |
| Conquista Valladolid | España | Ruta corta |
| Conquista León | España | Ruta corta |
| Conquista Toulouse | Francia | Un día a pie |
| Conquista Lugano | Suiza | Una mañana (ideal en Navidad) |
| Conquista Como | Italia | Una tarde (ideal en Navidad) |
| Tren Bernina | Suiza | Un día en tren |
| Conquista Milán | Italia | Un día a pie |
| Conquista Londres | Reino Unido | Un día entre paseo y metro |
| Conquista Tirano | Italia | Una mañana a pie |

Ninguna ruta tiene fecha fija: el horario se aplica al día en que se haga. El inicio muestra una tarjeta por ruta, con un filtro por país.

- **Zaragoza:** el Pilar, el Puente de Piedra, la Seo, el Mercado Central, El Tubo, la plaza de España y la Aljafería.
- **Castellón:** el Parque Ribalta, la Plaza Mayor, la Concatedral y el Fadrí, el Mercado Central, el puerto del Grao, la comida (Ca La Mary, Tasca del Puerto o Casa Lola) y la playa del Pinar.
- **Del Grao a Benicàssim:** el puerto del Grao, el Planetario, las playas del Pinar y del Gurugú, el Pirulí, la Torre de Sant Vicent, la Ruta de las Villas y las Bodegas Carmelitano.
- **Valladolid:** la Plaza Mayor, San Pablo y San Gregorio, la catedral y la Antigua, y el Campo Grande.
- **León:** la catedral, Casa Botines, San Isidoro, el Barrio Húmedo y San Marcos.
- **Toulouse:** Saint-Sernin, el Capitole, el mercado Victor Hugo, Les Jacobins, la Daurade y el Pont Neuf.
- **Lugano:** la Piazza della Riforma, los mercados navideños, el lago, el Parco Ciani y el funicular del Monte Brè.
- **Como:** el Duomo, la Città dei Balocchi y el lago iluminado.
- **Tren Bernina:** St. Moritz y el Bernina Express (Morteratsch, Montebello, Lago Bianco, Alp Grüm) hasta Tirano.
- **Milán:** el Duomo, la Galleria, la Scala, el Camparino y los Navigli.
- **Londres:** Camden Market, Hyde Park, Buckingham Palace, el Big Ben, el London Eye, Trafalgar Square, Piccadilly Circus y el Tower Bridge.
- **Tirano:** la estación del Bernina, la basílica de la Madonna di Tirano y el Palazzo Salis.

## Funcionalidades

- **Ruta completa o exprés.** La exprés incluye solo las paradas imprescindibles.
- **Importancia de cada parada.** Se indica con el tamaño del círculo: imprescindible, recomendada o si da tiempo.
- **Paradas sin ubicación.** Paradas como el desayuno no tienen navegación y se completan solo con el reto.
- **Ubicación.** «Sígueme» activa o desactiva la ubicación. La **N** orienta el mapa al norte y lo centra en la posición del usuario. Un haz indica hacia dónde apunta el móvil.
- **Navegación a pie.** Indicaciones paso a paso por calles, calculadas con OSRM sobre OpenStreetMap. La ficha permanece plegada y muestra todos los pasos al tocarla. Sin conexión, una flecha apunta al destino.
- **Reloj de ruta.** Muestra la hora, la parada actual y el retraso. Al tocarlo se abre «Cómo vais», con el itinerario, la duración total y el tipo de ruta.
- **Pantalla completa.** El botón «Ampliar» muestra el mapa a pantalla completa, respetando las zonas seguras del iPhone.
- **Plan editable.** Al cambiar una hora se ajustan las siguientes. Se pueden quitar paradas y recuperar la ruta original.
- **Nuevas paradas.** Manteniendo pulsado el mapa (o con el botón derecho del ratón) aparece «Añadir parada». Un toque normal no añade nada, así que el mapa se puede mover y tocar con libertad. El formulario incluye un buscador de sitios (OpenStreetMap / Nominatim) con historial de búsquedas recientes: al elegir un resultado se rellenan el nombre y la ubicación. Después se indican la hora, el tipo de reto (foto, juego o buscar) y la importancia.
- **Tipos de lugar.** Al añadir una parada se elige el tipo (patrimonio, museo, paisaje, actividad, paseo, comida, alojamiento o transporte en tren, autobús o avión) y cada uno tiene su dibujo.
- **Imagen de cada ruta.** El botón de la cámara de cada tarjeta permite cambiar su imagen por otro dibujo o por una foto propia, y volver a la original.
- **Rutas propias.** El botón «Crear mi ruta» pide un nombre y un país o destino (se busca con Nominatim y el país se puede cambiar). La ruta empieza vacía y se rellena con «Nueva parada». Se puede editar o borrar, y se guarda solo en el móvil de quien la crea.
- **Recompensas.** Puntos de experiencia, rangos, insignias y un álbum de fotos. Al tocar una foto del álbum (o la de una parada) se amplía a pantalla completa; otro toque la cierra.
- **Reinicio.** Cada ruta empezada se puede reiniciar desde el inicio, con doble confirmación.
- **Copia de seguridad.** Un único archivo con el progreso y las fotos de todas las rutas. Se puede restaurar en otro dispositivo.
- **Capas del mapa.** Azul, callejero, relieve y satélite.

## Tecnología

- HTML, CSS y JavaScript sin dependencias de compilación, en un único `index.html`.
- [Leaflet 1.9.4](https://leafletjs.com) para el mapa, con rotación y gestos táctiles propios.
- Ilustraciones en SVG generadas por código.
- Progreso e historial de búsquedas en `localStorage`; fotos en `IndexedDB`. El progreso y las fotos no salen del dispositivo; solo se consultan servicios externos para el mapa, las rutas a pie y la búsqueda de sitios.
- Aplicación web instalable mediante `manifest.webmanifest`.

## Estructura

Todos los archivos están en la raíz del repositorio.

| Archivo | Contenido |
|---|---|
| `index.html` | Aplicación completa: estilos, ilustraciones, datos de las rutas y lógica |
| `logo.png` | Logotipo |
| `leaflet.js`, `leaflet.css`, `LICENSE-leaflet.txt` | Leaflet 1.9.4 y su licencia |
| `manifest.webmanifest` | Manifiesto de la aplicación instalable |
| `icon-192.png`, `icon-512.png`, `icon-maskable.png`, `apple-touch-icon.png` | Iconos |

## Añadir o modificar una ruta

`index.html` se organiza en bloques con cabecera en mayúsculas:

- **MIS RUTAS:** las tarjetas del inicio (`CATALOGO`).
- **RUTA · …:** los datos de cada ruta. Cada parada tiene `id`, `hora`, `nombre`, `tipo`, `nivel` (3, 2 o 1), `lat`, `lng`, `dur` y `texto`.
- **`Object.assign(JUEGO, …)`:** el reto, la insignia y la hora exprés de cada parada.
- **ILUSTRACIONES · …:** una ilustración por parada, con el mismo `id`.

Ejemplo de parada:

```js
{ id: 'gb-torre', hora: '15:15', nombre: 'Torre de Sant Vicent', tipo: 'monumento', nivel: 3,
  lat: 40.04740, lng: 0.06950, dur: '25 min', texto: 'Torre de vigilancia del siglo XVI.' }
```

Una parada sin `lat` ni `lng` no tiene navegación y se completa con el reto. Las coordenadas se obtienen en Google Maps manteniendo pulsado el punto.

## Créditos

Autor: **Juan Felipe Olivar Londoño**

Mapas © OpenStreetMap y Esri · Rutas a pie: FOSSGIS / OSRM · Búsqueda: Nominatim · Leaflet 1.9.4 (licencia BSD-2).
