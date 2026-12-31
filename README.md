<p align="center"><img src="assets/banner.svg" width="100%" alt="api.uis.unesco.org: 10,595 API endpoints for AI agents. agentpopulation.com."></p>

# api.uis.unesco.org API endpoints

**10,595 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 1 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/api_uis_unesco_org_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 10,595.

Selection rule: rows of one service, `api.uis.unesco.org` (https://api.uis.unesco.org); rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-25 and 2026-12-25 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/api_uis_unesco_org_API_Endpoints_AgentPopulation_part01.csv.gz` | 10,595 |
| `data/api_uis_unesco_org_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/api_uis_unesco_org_API_Services_AgentPopulation.csv` | 1 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| api.uis.unesco.org | api.uis.unesco.org | 10,595 |

## Examples

- [UNESCO UIS Official entrance age to early childhood educational development (yea](https://api.uis.unesco.org/api/public/data/indicators?indicator=10&start=2024&end=2024) · api.uis.unesco.org · 2026-12-25
- [UNESCO UIS GERD - performed by Higher education (in '000 PPP$, constant prices -](https://api.uis.unesco.org/api/public/data/indicators?indicator=EXPPPP.CONST.SP.HIEDUSP&start=2023&end=2023) · api.uis.unesco.org · 2026-12-25
- [UNESCO UIS Proportion of pupils enrolled in primary education who are at least 2](https://api.uis.unesco.org/api/public/data/indicators?indicator=OAEPG.H.1.RUR.Q1.GPIA&start=2023&end=2023) · api.uis.unesco.org · 2026-12-25
- [Completion rate, primary education, rural, middle quintile, male (%)](https://api.uis.unesco.org/api/public/data/indicators?indicator=CR.1.RUR.Q3.M&start=2022&end=2025) · api.uis.unesco.org · 2026-12-25
- [Proportion of youth and adults that connected and installed new devices (e.g. a](https://api.uis.unesco.org/api/public/data/indicators?indicator=ICTSKILLINST.RUR&start=2022&end=2025) · api.uis.unesco.org · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 10,595.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
