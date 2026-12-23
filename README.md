# farsights-datos

Datos públicos que usa la app [FarSights](https://robertomdlt.github.io/farsights-legal/) para no depender
de servidores saturados: una carpeta por capa. Se sirven a la app a través de GitHub Pages, desde
`https://robertomdlt.github.io/farsights-datos/`.

| Carpeta | Qué hay | Zona | Cuadrícula | Datos |
|---|---|---|---|---|
| `peaks/v1/` | Cumbres y volcanes con nombre | Todo el mundo | 1° | 9/11/2026 |
| `pois/v1/` | Refugios, abrigos, fuentes y manantiales | Todo el mundo | 1° | 9/11/2026 |
| `buildings/v1/` | Edificios | España, Portugal, Andorra y Canarias | 0,05° | 9/11/2026 |
| `parkings/v1/` | Aparcamientos | España, Portugal, Andorra y Canarias, con el lado francés del Pirineo y Marruecos | 0,25° | 21/12/2026 |
| `water/v1/` | Ríos, arroyos, canales, lagos y embalses | España, Portugal, Andorra y Canarias, con el lado francés del Pirineo y Marruecos | 0,1° (`near/`) y 0,25° (`far/`) | 21/12/2026 |
| `towns/v1/` | Zonas urbanizadas (`landuse` residencial, comercial, industrial y de tiendas) | España, Portugal, Andorra y Canarias, con el lado francés del Pirineo y Marruecos | 0,1° (`near/`) y 0,25° (`far/`) | 21/12/2026 |
| `ski/v1/` | Estaciones de esquí: pistas, remontes, relieve e imagen ([detalle](ski/README.md)) | España, Andorra y Pirineo francés | Una estación por fichero | 21/12/2026 |

Cada carpeta lleva un `index.json` con la versión, la fecha de generación y la lista de cuadrículas, y un fichero por
cuadrícula. Una cuadrícula cubierta sin nada es una lista vacía (o un fichero sin elementos). Solo hay ficheros para las
cubiertas del todo por los datos descargados; para las demás, la app pregunta a OpenStreetMap (Overpass).

Se generan con los guiones `scripts/build-*-tiles.mjs` del repositorio de la app.

**No borres las etiquetas `v1.*`:** las versiones antiguas de la app leen las cumbres de ellas a través de
[jsDelivr](https://www.jsdelivr.com/) (`farsights-datos@1`).

## `peaks/v1/`

`<lat>_<lon>.json`: esquina suroeste de la cuadrícula en grados enteros (`40_-4` = 40–41° N, 4–3° O). Lista de cumbres con
claves cortas: `i` id del nodo OSM, `n` nombre, `a` latitud, `o` longitud, `l` nombres en otros idiomas (opcional), `r`
nombre en letras latinas cuando `n` está en otra escritura y no hay inglés (opcional), `e` altitud en m (opcional), `p`
prominencia en m (opcional).

Las cuadrículas de EE. UU. están recortadas a un tope de cumbres; el resto va entero. Quedan siempre las que tienen artículo
en Wikipedia o Wikidata, y del resto las de más prominencia, más idiomas y más altitud.

## `pois/v1/`

`<lat>_<lon>.json`, como las cumbres. Lista de puntos con claves cortas:

- `i` id de OpenStreetMap con su tipo (`n123` nodo, `w123` vía; las vías van en el centro de su recuadro)
- `k` tipo: `h` refugio guardado (`tourism=alpine_hut`), `f` refugio libre (`tourism=wilderness_hut`,
  `shelter_type=basic_hut`), `s` abrigo (`shelter_type=lean_to|rock_shelter`), `w` fuente
  (`amenity=drinking_water`, o `fountain` con `drinking_water=yes`), `p` manantial (`natural=spring`)
- `a`, `o` latitud y longitud
- `n` nombre y `l` nombres en otros idiomas que difieren de `n` (opcionales)
- `c` plazas (opcional), `d` agua potable 1 sí / 0 no (sin `d`, no se sabe), `e` 1 si puede secarse

## `buildings/v1/`

Edificios (`building=*` salvo `building=no`). `<i>_<j>.bin`: cuadrícula con `i = floor(lat × 20)` y `j = floor(lon × 20)`
(`808_-75` = 40,40–40,45° N, 3,75–3,70° O). Formato binario compacto (varint, coordenadas en 1e-7° como diferencias),
descrito en `src/utils/buildings/BuildingTiles.ts` del repositorio de la app. Cada edificio va en la cuadrícula de su centro.

## `parkings/v1/`

Aparcamientos (`amenity=parking`), sin los de acceso restringido (`access` = `private`, `customers`, `no` o `permit`) ni los
que no sirven para empezar una ruta (`parking` = `underground`, `multi-storey`, `rooftop`, `street_side` o `lane`).
`<i>_<j>.json`: cuadrícula con `i = floor(lat × 4)` y `j = floor(lon × 4)` (`163_-16` = 40,75–41,00° N, 4,00–3,75° O). Es
una lista; cada aparcamiento lleva:

- `i` id de OpenStreetMap con su tipo (`n123` nodo, `w123` vía, `r123` relación)
- `a`, `o` latitud y longitud (~1 m); en una vía o una relación, el centro de su recuadro
- `n` nombre y `l` nombres en otros idiomas que difieren de `n` (opcionales)
- `c` plazas (opcional), `f` 1 de pago / 0 gratis (sin `f`, no se sabe)

## `water/v1/` y `towns/v1/`

Ríos, arroyos, canales, lagos y embalses (`water/`) y zonas urbanizadas (`towns/`), en dos niveles de detalle:

- `near/`: completo, en cuadrículas de 0,1°. `<i>_<j>.bin` con `i = floor(lat × 10)` y `j = floor(lon × 10)`.
- `far/`: simplificado a 10 m, sin arroyos ni formas de menos de 20 m, en cuadrículas de 0,25° (`× 4`).

Formato binario compacto, descrito en `scripts/osm-shapes.mjs` del repositorio de la app. Cada forma va entera en todas las
cuadrículas que toca, con su id de OpenStreetMap: al juntar varias hay que quitar las repetidas.

## Licencia

Los datos son © colaboradores de OpenStreetMap y están disponibles bajo la
[Open Database License (ODbL)](https://opendatacommons.org/licenses/odbl/). Ver https://www.openstreetmap.org/copyright.
