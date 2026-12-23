# Country Centers

> **A scientific database of geographic center coordinates for every sovereign country.**

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Countries](https://img.shields.io/badge/Countries-196-blue)]()
[![WGS84](https://img.shields.io/badge/Coordinate_System-WGS84-orange)]()
[![Live](https://img.shields.io/badge/Site-Live-brightgreen)](https://country-centers.github.io)

**[🌐 Live Site](https://country-centers.github.io)** ·
**[Dataset](https://country-centers.github.io/geographic-centroids-dataset/)** ·
**[Methods](https://country-centers.github.io/centroid-calculation-methods/)**

---

## Overview

Country Centers provides area-weighted centroid coordinates for 196 sovereign countries
and territories, computed on the WGS84 ellipsoid from GADM 4.1 boundary data.

## Quick Start

```python
import urllib.request, json
url = 'https://raw.githubusercontent.com/country-centers/geographic-centroids-dataset/main/data/centroids.json'
with urllib.request.urlopen(url) as r:
    data = json.loads(r.read())
turkey = next(c for c in data['countries'] if c['name'] == 'Türkiye')
print(turkey['latitude'], turkey['longitude'])
# → 39.245472  35.487361
```

## Repositories

| Repository | Description |
|---|---|
| [country-centers.github.io](https://country-centers.github.io) | Main site — interactive table |
| [geographic-centroids-dataset](https://github.com/country-centers/geographic-centroids-dataset) | JSON, GeoJSON, CSV dataset |
| [centroid-calculation-methods](https://github.com/country-centers/centroid-calculation-methods) | Algorithm documentation |

## Data

| Field | Type | Description |
|---|---|---|
| `name` | string | Country name |
| `latitude` | number | WGS84 centroid latitude |
| `longitude` | number | WGS84 centroid longitude |
| `capital` | string | Capital city |
| `continent` | string | Continent |
| `google_maps` | string | Google Maps link |

## Related Projects

- [Middle of Countries](https://middleofcountries.github.io) — Interactive world map
- [Türkiye'nin Ortası](https://turkiyeninortasi.github.io) — Turkey's geographic center

## License

MIT License — free to use with attribution.

## Contact

[GitHub Issues](https://github.com/country-centers/country-centers.github.io/issues)
