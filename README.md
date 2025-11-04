# CryptoPulse Pro

CryptoPulse Pro is a modern cryptocurrency market dashboard built with Angular 17, delivering a fast and responsive experience for tracking digital assets. It combines real-time market data, interactive historical charts, and powerful search capabilities into a clean single-page application optimized with server-side rendering.

## Overview

This project provides a polished single-page experience for crypto market monitoring with:

- A home view showing a curated list of cryptocurrencies
- Search and filtering support for finding coins quickly
- Fiat currency selection to view prices in different currencies
- Interactive historical charts for individual coins
- A responsive UI powered by PrimeNG and Chart.js

## Product highlights

- Track real-time market data for major cryptocurrencies
- View price changes and percentage movement at a glance
- Open detailed coin history charts from the main table
- Switch between fiat currencies such as USD and other supported options

## Tech stack

- Angular 17
- Angular SSR
- RxJS
- Chart.js with chart adapters
- PrimeNG and PrimeIcons
- Express for server-side rendering support

## Getting started

### Prerequisites

- Node.js 18 or newer
- npm

### Install dependencies

```bash
npm install
```

### Run the app locally

```bash
npm start
```

The development server will start at http://localhost:4200.

### Build for production

```bash
npm run build
```

### Run tests

```bash
npm test
```

## Project structure

- src/app/views/home - main dashboard view
- src/app/views/chart - coin detail and chart view
- src/app/shared/components - reusable UI components such as header, table, banner, and charts
- src/app/service - API and state services
- src/app/models - app data models

## Notes

This app uses Coinranking and CryptoCompare APIs to fetch cryptocurrency market data and historical chart information.
