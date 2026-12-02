# CSV Insight Dashboard

Upload a CSV, explore it in a filterable table, get auto-suggested charts and data-quality checks.

<p align="center">
  <img alt="CSV Insight Dashboard screenshot" src="docs/assets/dashboard.png" />
</p>

**Live demo:** _Deployment is pending. Setup instructions are below._

## Features

- Upload and parse CSV files
- Filter, sort, and paginate table rows
- Detect numeric, date, and categorical columns
- Generate bar, line, and area chart suggestions
- Review missing values and other rule-based data-quality signals
- Ask a rule-based assistant questions about the loaded dataset

## Tech stack

- React 18 and TypeScript
- Vite
- Recharts
- Node.js and Express
- CSV parsing with `csv-parse`

## Quick start

```bash
npm install
npm run dev:api
npm run dev:web
```

Open `http://localhost:5173`, choose `sample.csv`, and select **Upload CSV**.

The API runs at `http://localhost:3001`.

## Try the sample

A ready-to-upload dataset is included at [`sample.csv`](sample.csv). It contains dates, regions, categories, revenue, and order counts.

## Development

```bash
npm run build
npm run test:ai
```

## Planned enhancements

Saved dashboards, chart exports, and multi-file analysis are being tracked as contributor-friendly enhancements:

- Saved dashboards
- Export charts
- Multi-file analysis

## Contributing

Contributions are welcome. Look for issues labelled `good first issue`, open a focused pull request, and include tests or screenshots for user-facing changes.

## Author

Built by [Ramesh Swamynathan](https://www.linkedin.com/in/ramesh-s-7325338/), a full-stack engineer focused on practical web applications and analytics products.
