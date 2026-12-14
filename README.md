# Carbon registry data skill for Claude Code

A Claude Code plugin with two skills. `carbon-registry-data` answers questions like *"How many credits did Verra issue for 2023 vintages?"* or *"Which registry has the most cookstove projects?"* from small, bundled, CC BY 4.0 tables, and cites its source every time.

## Install

In Claude Code:

```
/plugin marketplace add offsetmap/carbon-registry-skill
/plugin install carbon-registry-data@offsetmap
```

Or copy `plugins/carbon-registry-data/skills/carbon-registry-data/` into `~/.claude/skills/` (or your project's `.claude/skills/`).

`check-carbon-credit` decodes a pasted Verra, Gold Standard, ACR or CAR serial number or project ID (registry, project, vintage, country, block size) and points to the registry record and the free [project lookup](https://offsetmap.com/tools/carbon-credit-project-lookup?src=skill). Text only: it never claims a credit exists or is retired.

## What it knows

- Credits issued by registry and vintage year
- Credits retired or cancelled by registry and year
- Project counts by registry and project type

Data: Berkeley Carbon Trading Project, Voluntary Registry Offsets Database (VROD) v2026-10, through 31 October 2026, CC BY 4.0, aggregated by [OffsetMap](https://offsetmap.com/?src=skill). The same tables, refreshed, live in [carbon-registry-open-data](https://github.com/offsetmap/carbon-registry-open-data).

For a single project or serial number, use the [OffsetMap project lookup](https://offsetmap.com/project-lookup?src=skill). For dated articles by country and project type, read [The Ledger](https://offsetmap.com/blog/?src=skill).

## Licence

Code and skill text: MIT (see LICENSE). Data files in `data/`: CC BY 4.0, attribution as above.
