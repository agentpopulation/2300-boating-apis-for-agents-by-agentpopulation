<p align="center"><img src="assets/banner.svg" width="100%" alt="Boating and navigation: 2,361 API endpoints for AI agents. agentpopulation.com."></p>

# Boating and navigation API endpoints

**2,361 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 723 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Boating_and_navigation_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 2,361.

Selection rule: rows whose title contains one of these words: `boat, boating, navigation, nautical`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Boating_and_navigation_API_Endpoints_AgentPopulation_part01.csv.gz` | 2,361 |
| `data/Boating_and_navigation_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Boating_and_navigation_API_Services_AgentPopulation.csv` | 723 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| Virginia Tech (ArcGIS Online) | services2.arcgis.com | 192 |
| ArcGIS organization RQcpPaCpMAXzUI5g | services2.arcgis.com | 100 |
| erddap.griidc.org | erddap.griidc.org | 60 |
| gis.indy.gov | gis.indy.gov | 45 |
| NOAA GeoPlatform (ArcGIS Online) | services2.arcgis.com | 36 |
| services.data.shom.fr | services.data.shom.fr | 30 |
| gis.ecan.govt.nz | gis.ecan.govt.nz | 27 |
| statutoryinstruments-api.parliament.uk | statutoryinstruments-api.parliament.uk | 25 |
| data.ny.gov | data.ny.gov | 22 |
| opendata.maryland.gov | opendata.maryland.gov | 22 |

## Examples

- [Boat Launch Sites by State Parks or Marine Facility](https://data.ny.gov/resource/2gcg-hikh.json?$limit=5) · data.ny.gov · 2026-12-16
- [FWC Florida Boat Ramp I Clip](https://services2.arcgis.com/RQcpPaCpMAXzUI5g/arcgis/rest/services/Map2_manatee_santuary_WFL1/FeatureServer/2/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization RQcpPaCpMAXzUI5g · 2026-12-17
- [NM Boat Ramps](https://services2.arcgis.com/CjbW1bVhK4dB3WOa/arcgis/rest/services/Boat_Ramps/FeatureServer/1/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · New Mexico Department of Game and Fish (ArcGIS Online) · 2026-12-19
- [Boat Progress](https://services-eu1.arcgis.com/dUNXRisrk40WcHx2/arcgis/rest/services/Leeds_INNS_Progress_2024_public_view/FeatureServer/1/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · River Stewardship Company Ltd (ArcGIS Online) · 2026-12-20
- [Legacy/IndyBase\_Navigation / Roadway](https://gis.indy.gov/server/rest/services/Legacy/IndyBase_Navigation/MapServer/28/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · gis.indy.gov · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 2,231, geojson 66, xml 50, csv 14.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
