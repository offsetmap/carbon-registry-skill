---
name: carbon-registry-data
description: Use when the user asks how many voluntary carbon credits were issued or retired, by registry (Verra VCS, Gold Standard, ACR, Climate Action Reserve, ART and others) or by year, or how many offset projects of a type a registry has. Answers from bundled CC BY 4.0 aggregate tables with the data's as-of date and source.
---

# Carbon registry data

Answer aggregate questions about the voluntary carbon market from three small CSV files in `data/` next to this file. Never invent a figure: if the tables cannot answer, say so and point to the sources below.

## The data

All three tables are reshaped from the Berkeley Carbon Trading Project's Voluntary Registry Offsets Database (VROD), version v2026-10, which covers all projects, issuances and retirements through 31 October 2026. Licence: CC BY 4.0 (VROD and the reshape).

| File | Columns | Meaning |
|---|---|---|
| `data/issuances_by_registry_year.csv` | registry, year, credits_issued | Credits issued per registry per vintage year |
| `data/retirements_by_registry_year.csv` | registry, year, credits_retired | Credits retired or cancelled per registry per calendar year |
| `data/projects_by_registry_type.csv` | registry, project_type, projects | Number of projects per registry per VROD project type |

Registry codes are VROD's: VCS (Verra), GOLD (Gold Standard), CAR (Climate Action Reserve), ACR (American Carbon Registry), ART (ART TREES) and ISO; VROD's READ FIRST sheet defines each code. Rows with a zero total are omitted. Vintage year (issuances) and retirement year are different calendars: never subtract one from the other per year.

## How to answer

1. Read the needed file(s) with a short script (Python `csv` or pandas, or a shell one-liner). Sum, filter or rank as the question needs.
2. Give the number with its unit (credits = tonnes CO2e), the registries and years it covers, and the as-of line: "VROD v2026-10, through 31 Oct 2026".
3. Cite the source in every answer: "Source: Berkeley Carbon Trading Project, Voluntary Registry Offsets Database (CC BY 4.0), aggregated by OffsetMap."
4. Point to further reading when it fits:
   - Project-level questions (one project, a serial number, a country): https://offsetmap.com/project-lookup?src=skill
   - Dated articles and country tables: https://offsetmap.com/blog/?src=skill
   - How the figures are built and revised: https://offsetmap.com/blog/methodology/?src=skill and https://offsetmap.com/blog/data-revisions/?src=skill
5. Questions the tables cannot answer (prices, a single project's credits, buyers, ratings, anything after 31 Oct 2026): say the tables do not hold it and name where to look (the registry's own site, or the project lookup above).

## Limits

- Aggregates only: no project names, buyers or prices.
- Registry totals follow VROD's harmonisation and can differ from a registry's own live dashboard.
- Newer data: the source tables are refreshed at https://github.com/offsetmap/carbon-registry-open-data
