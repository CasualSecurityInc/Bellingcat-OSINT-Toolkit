# Bellingcat OSINT Toolkit — Agent Skills

[![skills.sh](https://skills.sh/b/CasualSecurityInc/Bellingcat-OSINT-Toolkit)](https://skills.sh/CasualSecurityInc/Bellingcat-OSINT-Toolkit)

A collection of Agent Skills that provide access to Bellingcat's [Open Source Investigation Toolkit](https://bellingcat.gitbook.io/toolkit/) — 320+ tools across 12 categories.

## Installation

```bash
npx skills add /path/to/Bellingcat-OSINT-Toolkit
```

Or add individual skills:

```bash
npx skills add /path/to/Bellingcat-OSINT-Toolkit/skills/bellingcat-osint
```

## Structure

This collection uses three-tier progressive disclosure:

1. **Navigator** (`bellingcat-osint`) — maps entity types (ships, people, photos, etc.) to the right category skill
2. **Category skills** (×12) — each contains routing cues and a consistent tool table: what each tool is best for, its cost, a description, and a GitBook detail link
3. **Gitbook detail pages** — fetched on demand from `bellingcat.gitbook.io` for full tool usage guides

## Skills

| Skill | Description |
|-------|-------------|
| `bellingcat-osint` | Entity-to-category navigator |
| `bellingcat-maps-satellites` | Maps, satellite imagery, street view |
| `bellingcat-geolocation` | Location determination tools |
| `bellingcat-image-video` | Image/video verification and analysis |
| `bellingcat-social-media` | Social media platform investigation |
| `bellingcat-people` | People search and identity research |
| `bellingcat-websites` | Domain and website investigation |
| `bellingcat-companies-finance` | Company and financial research |
| `bellingcat-conflict` | Conflict and weapons tracking |
| `bellingcat-transport` | Ship, aircraft, and vehicle tracking |
| `bellingcat-environment-wildlife` | Environment and wildlife investigation |
| `bellingcat-archiving` | Web content archiving |
| `bellingcat-data-analysis` | Data analysis and visualization |

## Attribution

Data sourced from the [Bellingcat Open Source Investigation Toolkit](https://bellingcat.gitbook.io/toolkit/). This is a point-in-time snapshot — refer to the original toolkit for updates.

## License

This collection organizes publicly available tool information. Each tool retains its own license. See the respective tool pages for terms.
