# Mapové podklady pre skill „sumarne-video-behu“

Podklady, ktoré si skill stiahne na začiatku každého videa (sparse clone – len potrebné súbory).

| Priečinok | Obsah | Zdroj a licencia |
|---|---|---|
| `dem/` | Výškové dlaždice Copernicus GLO-30 (1° × 1°, 30 m), `Copernicus_DSM_COG_10_N{lat}_00_E{lon}_00_DEM.tif` | © DLR e.V. 2010–2014 a © Airbus Defence and Space GmbH 2014–2018, poskytnuté v rámci programu Copernicus EÚ a ESA |
| `dmr/DMR3_5_10m_Cergov_wgs84.tif` | Holý terén Čergova z DMR 3.5 (10 m, výrez podľa `dmr/cergov-hranica.geojson` + ~1,5 km), prepočítaný do WGS84 (EPSG:4326, PixelIsPoint, nodata −9999) | ÚGKK SR (GKÚ Bratislava), CC BY 4.0 – pri zverejnení uveď „ÚGKK SR“ |
| `budovy/budovy_svk.npy.gz` | Budovy Slovenska z OpenStreetMap (export HOT/oex, snímka 4. 11. 2026), zlúčené do buniek ~10 m | © prispievatelia OpenStreetMap, ODbL 1.0 |
| `obce/obce_svk.geojson` | Body obcí a miest Slovenska s počtom obyvateľov | © prispievatelia OpenStreetMap, ODbL 1.0 (cez github.com/drakh/slovakia-gps-data) |

## Formát budov

`np.save` poľa int32 tvaru (N, 2), gzip. Riadky sú zoradené bunky; uložené sú rozdiely voči predchádzajúcemu riadku:

```python
import gzip, numpy as np
with gzip.open("budovy/budovy_svk.npy.gz") as f:
    q = np.cumsum(np.load(f).astype(np.int64), axis=0)
lon, lat = q[:, 0] * 14e-5, q[:, 1] * 9e-5      # stred bunky ~10 m
```

## Nová dlaždica

Stiahni `https://copernicus-dem-30m.s3.amazonaws.com/<názov bez .tif>/<názov>.tif` a pridaj ju do `dem/`.
