# `ski/v1/`

Estaciones de esquí para la vista en 3D de FarSights.

- `index.json`: todas las estaciones, con sus cotas, recuentos, web, zona y créditos.
- `<id>.json` (tipo y número de OpenStreetMap, `r2946764`): pistas, remontes, cumbres y servicios. Puntos en metros enteros
  respecto al centro (`x` al este, `y` al norte); las líneas, como diferencias.
- `<id>.png`: relieve de 1024 × 1024. R y G, la altura en medios metros; B, qué cubre el suelo (1 bosque, 2 agua, 3 edificio,
  4 carretera). La primera fila es el sur.
- `<id>.jpg`: imagen de la estación para la lista.

El formato completo y cómo se genera: `docs/pistas-esqui/datos.md` del repositorio de la app.

## Licencias

- Pistas, remontes y servicios: © colaboradores de OpenStreetMap, [ODbL](https://opendatacommons.org/licenses/odbl/).
- Relieve, reunido por [Mapterhorn](https://mapterhorn.com/attribution): MDT del Instituto Geográfico Nacional (CC BY 4.0
  scne.es) en España, RGE ALTI / LiDAR HD del IGN de Francia (Licence Ouverte 2.0) y Copernicus DEM GLO-30 (© DLR, Airbus ·
  UE/ESA) en Andorra. Cada estación lleva el suyo en
  `reliefCredit`.
