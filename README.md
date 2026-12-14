# Customer Radar （渠道客户拜访雷达）

> 渠道客户拜访雷达演示版：按区域筛选、搜索客户，快速掌握拜访进度。全部为虚构演示数据。

A lightweight, single-file PWA that helps field sales teams plan and track customer visits across regions. Filter customers by region, search by keyword, and see visit status at a glance — no build step, no dependencies, works offline.

## Features
- Region filter by sales region （华南 / 华东 / 华北 / 华中 / 西南 / 西北）
- Keyword search across company name, region, and industry
- Visit status tracking with color indicator and last visit date
- Stats overview
- Offline-ready PWA via Service Worker
- Mobile-friendly responsive card grid

## Tech Stack
Vanilla HTML / CSS / JavaScript, no frameworks, no build step. Single self-contained index.html plus sw.js.

## Getting Started
Open index.html in a browser, or serve with any static host: npx serve . or python3 -m http.server 8000

## Demo Data
All 24 companies are fictional, invented for demonstration. No real customer data included. Replace the CUSTOMERS array in index.html to use your own data.

## Roadmap
- Map view with customer pins
- Visit notes and follow-up reminders
- CSV / Excel import and export
- Optional backend sync
- Dark mode

## Contributing
Issues and pull requests welcome. Please keep it dependency-free.

## License
MIT © 2026 Agui1818
