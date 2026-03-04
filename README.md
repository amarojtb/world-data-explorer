# World Data Explorer

An interactive global statistics dashboard built with **Apache ECharts**. Visualizes GDP, population, and life expectancy data across 46 countries with bubble charts, bar charts, donut charts, line charts, and radar charts.

## Preview

![Explorer](https://img.shields.io/badge/status-ready-brightgreen) ![ECharts](https://img.shields.io/badge/ECharts-v5-blue) ![License](https://img.shields.io/badge/license-MIT-green)

## Features

- 🌍 **46 Countries** — Realistic data across 6 continents
- 📊 **5 Chart Types** — Bubble, bar, donut, line, and radar
- 🔍 **Continent Filters** — Click to isolate regions
- 📋 **Country Details** — Click any data point for a breakdown
- 🎨 **Color-Coded Continents** — Consistent palette across all charts
- 🌗 **Light/Dark Theme** — Toggle with localStorage persistence
- 📱 **Responsive Grid** — Charts reflow on any screen size

## Quick Start

```bash
git clone https://github.com/amarojtb/world-data-explorer.git
cd world-data-explorer
open index.html
```

No build tools needed.

## Customization

All data lives in the `EXPLORER_CONFIG` object at the top of `index.html`:

### Add a Country

```javascript
countries: [
  { name: 'Japan', continent: 'Asia', gdp: 4940, population: 125, lifeExpectancy: 84.5 },
  // Add more countries...
]
```

| Property | Description |
|----------|-------------|
| `name` | Country name (displayed in tooltips and charts) |
| `continent` | Must match a key in `continentColors` |
| `gdp` | GDP in billions USD |
| `population` | Population in millions |
| `lifeExpectancy` | Average life expectancy in years |

### Change Continent Colors

```javascript
continentColors: {
  'Asia': '#22d3ee',
  'Europe': '#34d399',
  // Customize colors per continent...
}
```

### Add a New Continent

1. Add the continent to `continentColors`
2. Add countries with that continent name
3. The charts will automatically include the new continent

## Use Cases

- **Education** — Teach global statistics with interactive visuals
- **Data Journalism** — Explore economic and demographic trends
- **Presentations** — Embed in slides or reports
- **Dashboards** — Starting point for country comparison tools

## Architecture

```
index.html (single file)
├── CSS Custom Properties (theming)
├── HTML (chart containers + filters)
└── JavaScript
    ├── EXPLORER_CONFIG (your data goes here)
    ├── ECharts Instances (5 chart types)
    ├── Continent Filters (toggle logic)
    ├── Theme Switching (re-renders all charts)
    └── Responsive Handling (chart resize)
```

## Dependencies

- [Apache ECharts v5](https://echarts.apache.org/) (loaded via CDN)

## License

MIT — free to use in personal and commercial projects.
