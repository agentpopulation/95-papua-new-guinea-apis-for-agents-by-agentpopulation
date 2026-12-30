<p align="center"><img src="assets/banner.svg" width="100%" alt="Papua New Guinea: 95 API endpoints for AI agents. agentpopulation.com."></p>

# Papua New Guinea API endpoints

**95 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 1 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Papua_New_Guinea_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 95 rows; the `part` files hold all 95.

Selection rule: rows where `country` is `PG` (the country code of the host, or the region the ArcGIS Online organisation gives for itself).

## What "passed" means

Between 2026-12-25 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Papua_New_Guinea_API_Endpoints_AgentPopulation_part01.csv.gz` | 95 |
| `data/Papua_New_Guinea_API_Endpoints_AgentPopulation_Sample.csv` | 95 |
| `data/Papua_New_Guinea_API_Services_AgentPopulation.csv` | 1 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| png-nfms.org | png-nfms.org | 95 |

## Examples

- [AG\_Cropland\_Plots\_Subdivision](https://png-nfms.org/geoserver/ows?service=WFS&version=2.0.0&request=GetFeature&typeNames=png%3AAG_Cropland_Plots_Subdivision&count=5&outputFormat=application%2Fjson) · png-nfms.org · 2026-12-25
- [CC\_IPCC\_CLIMATE\_ZONE\_PNG](https://png-nfms.org/geoserver/ows?service=WFS&version=2.0.0&request=GetFeature&typeNames=png%3ACC_IPCC_CLIMATE_ZONE_PNG&count=5&outputFormat=application%2Fjson) · png-nfms.org · 2026-12-25
- [Contour Lines](https://png-nfms.org/geoserver/ows?service=WFS&version=2.0.0&request=GetFeature&typeNames=png%3Acontour_lines&count=5&outputFormat=application%2Fjson) · png-nfms.org · 2026-12-25
- [Key Biodiversity Areas](https://png-nfms.org/geoserver/ows?service=WFS&version=2.0.0&request=GetFeature&typeNames=png%3AGL_KBA_Key_Biodiversity_Area&count=5&outputFormat=application%2Fjson) · png-nfms.org · 2026-12-25
- [PT\_IFC\_Pasture\_Suitability](https://png-nfms.org/geoserver/ows?service=WFS&version=2.0.0&request=GetFeature&typeNames=png%3APT_IFC_Pasture_Suitability&count=5&outputFormat=application%2Fjson) · png-nfms.org · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: geojson 95.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
