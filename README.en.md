<p align="right">
  <a href="README.md">🇸🇮 Slovenščina</a> &nbsp;|&nbsp; <strong>🇬🇧 English</strong>
</p>

<div align="center">
  <img src="docs/assets/logo.png" alt="AutoFueled Logo" width="96" height="96" />
  <h1>AutoFueled</h1>
  <p><strong>Your self-hosted vehicle fuel, maintenance, cost &amp; route analytics platform.</strong></p>

  <p>
    <img src="https://img.shields.io/badge/Angular-21-DD0031?style=flat-square&logo=angular&logoColor=white" alt="Angular 21" />
    <img src="https://img.shields.io/badge/Spring%20Boot-4.2-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot 4.2" />
    <img src="https://img.shields.io/badge/Java-25-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java 25" />
    <img src="https://img.shields.io/badge/PostgreSQL-18-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL 18" />
    <img src="https://img.shields.io/badge/OpenLayers-8-1F6B75?style=flat-square&logo=openlayers&logoColor=white" alt="OpenLayers" />
    <img src="https://img.shields.io/badge/Chart.js-4-FF6384?style=flat-square&logo=chartdotjs&logoColor=white" alt="Chart.js" />
    <img src="https://img.shields.io/badge/Gemini-OCR-4285F4?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini OCR" />
    <img src="https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
    <img src="https://img.shields.io/badge/PWA-Ready-5A0FC8?style=flat-square&logo=pwa&logoColor=white" alt="PWA Ready" />
  </p>

  <p>
    <a href="#-why-autofueled">Overview</a> ·
    <a href="#-feature-showcase">Features</a> ·
    <a href="#-engineering-highlights">Highlights</a> ·
    <a href="#-architecture">Architecture</a> ·
    <a href="#-repository-structure">Structure</a> ·
    <a href="#-getting-started">Getting Started</a>
  </p>
</div>

<br />

<p align="center">
  <img src="docs/screenshots/hero-analytics.png" alt="AutoFueled Vehicle Statistics Dashboard" width="100%" />
</p>

---

## ✨ Why AutoFueled?

Most fuel trackers lock your driving history behind subscriptions, cluttered ads, or rigid spreadsheets. **AutoFueled** is a **self-hosted, privacy-first web application and PWA** built to give you complete ownership over every kilometer, receipt, service invoice, and tyre set in your personal or family garage.

Snap a photo of a fuel receipt and let **Gemini AI OCR** pre-fill the stop automatically. Dive into real-world driving insights—see how winter tyres, a roof box, motorway speeds, or city traffic actually impact your consumption. Track your true **Total Cost of Ownership (TCO)**, visualize every European refueling stop on interactive maps, and retire old vehicles into a clean read-only archive without losing a single record.

---

## 📸 Feature Showcase

### 1. Garage & Vehicle Lifecycle

Manage multiple vehicles with crisp, `imgproxy`-optimized WebP thumbnails, favourite pinning, and a responsive Material 3 collapsible sidenav. When you sell or retire a car, archive it with one click to preserve its full history in **read-only mode** while keeping your active garage uncluttered.

<p align="center">
  <img src="docs/screenshots/garage-vehicles.png" alt="AutoFueled Garage and Active Vehicles View" width="100%" />
</p>

- Multi-vehicle dashboard with fast active vs. archived switching (`/vehicle` and `/archived`)
- Contextual sidenav actions to create, edit, archive, or reactivate the selected vehicle
- Read-only enforcement across fuel logs, costs, tyres, severity settings, and file attachments for archived vehicles
- Non-blocking startup with inline app-shell splash screen and zoneless Angular 21 rendering

---

### 2. Fuel Tracking & AI Receipt OCR

Log **full** and **partial** refueling stops in seconds—or skip manual typing altogether by scanning a photo of your receipt. Colour-coded severity badges highlight efficient and heavy tanks at a glance, while live **Goriva.si** integration streamlines regional fuel price lookup in Slovenia.

<p align="center">
  <img src="docs/screenshots/fuel-log.png" alt="Fuel Consumption Log with Severity Badges" width="100%" />
  <br /><sub><b>Fuel Log</b> — Full &amp; partial stops with custom severity colours and road-type breakdowns</sub>
</p>

- **Gemini-powered Receipt OCR** (`POST /api/receipt/parse`) with client-side image resizing and structured JSON extraction for litres, price per litre, total amount, date, petrol station, and geocoded city name
- Temporary receipt storage in **MinIO/Silo S3** with automatic 7-day bucket lifecycle expiration
- Customizable consumption **severity thresholds & colours** per vehicle
- Automatic recalculation of dangling partial stops when completing a full tank
- Smart GPS & Nominatim reverse-geocoding with Slovenian regional fuel pricing via **Goriva.si**

---

### 3. Vehicle Statistics & TCO Dashboard

Understand your vehicle beyond a single average number. Filter any statistic across **All time**, **Last 12 months**, or individual **years** with cached backend aggregation and instant visual updates.

- **Hero KPI Tiles**: Weighted average consumption (with delta across the last 5 refuels), tracked kilometers & monthly pace, cost per km (`€/km`), and full/partial refuel counts
- **Fuel Records**: Median, best/worst consumption, longest tank range, and average km per tank—each linking straight to the underlying stop
- **Total Cost of Ownership (TCO)**: Cost per 100 km, fuel-only share, monthly/yearly averages, and an interactive **Chart.js doughnut** breakdown by expense category
- **Top Petrol Stations & Fuel Prices**: Total litres pumped, average/min/max price per litre, and station distribution doughnut chart
- **Driving Conditions & Seasonal Impact**: City / Rural / Motorway distance split, Eco / Normal / Spirited driving modes, roof box & traffic queue deltas, and Winter (Nov–Mar) vs. Summer (Apr–Oct) comparison
- **Activity & Mounted Tyres**: Projected annual distance, days between refuels, and active tyre sets with live driven mileage

<p align="center">
  <img src="docs/screenshots/analytics-europe-map.png" alt="Europe Refueling Choropleth Map in Vehicle Analytics" width="100%" />
  <br /><sub><b>Države tankanja</b> — Interactive Chart.js Geo choropleth map of countries where you have refueled</sub>
</p>

---

### 4. Interactive Charts & Maps

Explore trends over time and map out both where you've refueled and the exact routes you drive most often.

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/screenshots/charts-trends.png" alt="Zoomable Consumption and Fuel Price Trend Charts" width="100%" />
      <br /><sub><b>Trend Charts</b> — Zoomable consumption &amp; fuel-price history</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/screenshots/maps-routes.png" alt="OpenLayers Stops Map and GraphHopper Saved Routes" width="100%" />
      <br /><sub><b>Maps &amp; Saved Routes</b> — OpenLayers map with road-type distance splits</sub>
    </td>
  </tr>
</table>

- **Zoomable Chart.js Analytics** for consumption and fuel price progression, isolated via lazy `@defer` loading
- **OpenLayers Interactive Maps** showing every refueling stop, backed by **Nginx-cached OpenStreetMap tiles**
- **GraphHopper Saved Routes** with automatic City / Rural / Motorway distance calculations that can be quickly linked to fuel entries

---

### 5. Costs, Service History & Tyre Management

Go beyond the pump to keep a complete, searchable ledger of ownership expenses, maintenance work, documents, and seasonal tyre swaps.

<p align="center">
  <img src="docs/screenshots/costs-tyres.png" alt="Vehicle Costs, Service Records, Attachments and Tyre History" width="100%" />
</p>

- **Categorized Costs & Services** with customizable expense types and **MinIO/Silo S3** file attachments (invoices, receipts, photos)
- **Tyre Inventory & Change Log** tracking brands, sizes, seasons, swap dates, odometer readings, and accumulated kilometers per mounted set
- **Petrol Station Directory** with brand logos, map placement, and quick reuse across stops

---

### 6. Mobile-First PWA Experience

Built for the gas station forecourt as much as the desktop. Install AutoFueled directly to your home screen for fast, app-like access on iOS and Android—powered by **zoneless Angular 21**, **Angular Service Worker**, and an inline splash screen.

<p align="center">
  <img src="docs/screenshots/mobile-fuel.png" alt="AutoFueled Mobile Fuel Tracking View" width="280" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="docs/screenshots/mobile-analytics.png" alt="AutoFueled Mobile Vehicle Statistics View" width="280" />
</p>

- Installable **Progressive Web App (PWA)** with responsive mobile drawer navigation and FAB shortcuts
- On-demand lazy routing and `@defer` blocks for maps and charts to keep startup snappy on cellular connections
- Subtle seasonal canvas-based winter decorations (twinkling lights & snowfall respecting `prefers-reduced-motion`)

---

## 🛠️ Engineering Highlights

- **Frontend Performance**: Migrated to **zoneless Angular 21**, selective route preloading, `@defer` lazy-loading for OpenLayers and Chart.js, WebP delivery via `imgproxy`, and Lighthouse optimizations with a non-blocking startup shell.
- **AI Receipt OCR Pipeline**: **Google Gemini** structured-JSON extraction with client-side `<canvas>` resizing, Nominatim city geocoding, and automatic 7-day S3 lifecycle cleanup for temporary receipts.
- **Backend Analytics & Caching**: **Java 25 / Spring Boot 4.2** aggregated vehicle statistics API with period filtering, Spring Cache with targeted eviction on mutations, and 35 versioned **Flyway** migrations.
- **Reverse-Proxy Caching & Security**: **Nginx** caching for `imgproxy` WebP outputs and fair-use OpenStreetMap tiles, protected in production by stateless **Authelia** forward authentication (`Remote-User`).
- **Automated CalVer CI/CD**: GitHub Actions workflows for `YYYY.M.MICRO` releases, GHCR image publishing, release notes, and automatic old-tag pruning.

---

## 🏗️ Architecture

AutoFueled runs as a self-contained Docker Compose stack behind Nginx, combining fast static & image caching with stateless SSO pre-authentication.

```mermaid
flowchart TD
    User[Browser and Mobile PWA] --> Authelia[Authelia SSO]
    Authelia --> Nginx[Nginx Reverse Proxy]

    subgraph Stack[Docker Compose Stack]
        Nginx -->|SPA and assets| UI[Angular 21 UI]
        Nginx -->|REST API| API[Spring Boot 4.2 API]
        Nginx -->|Cached images| Imgproxy[imgproxy WebP]
        API --> DB[(PostgreSQL 18)]
        API --> MinIO[(MinIO Silo S3)]
        Imgproxy --> MinIO
    end

    subgraph External[External Integrations]
        Nginx -->|Cached map tiles| OSM[OpenStreetMap]
        API --> Gemini[Google Gemini OCR]
        API --> GH[GraphHopper Routing]
        API --> Nominatim[Nominatim Geocoding]
        API --> Goriva[Goriva.si Fuel Prices]
    end
```

- **Caching & Performance**: Nginx caches both resized `imgproxy` WebP outputs and proxied OpenStreetMap tiles (compliant fair-use `User-Agent`), while keeping the Angular `index.html` shell uncached so releases roll out cleanly.
- **Security**: Production endpoints sit behind **Authelia** forward auth, passing the authenticated identity via the `Remote-User` header (`SECURITY_SKIP_PREAUTH=true` is available for local development).
- **Schema Evolution**: Database migrations are version-controlled and executed automatically with **Flyway**.

---

## 📁 Repository Structure

This umbrella repository links the three AutoFueled repositories as **Git submodules** (tracking `master`) using directory names that preserve relative Docker Compose build contexts:

| Submodule | Stack | Branch | Responsibility |
| :--- | :--- | :--- | :--- |
| [`auto-fueled-ui`](auto-fueled-ui) | Angular 21 (zoneless), Angular Material 3, OpenLayers, Chart.js, Vitest, PWA | `master` | Responsive Slovenian web UI, receipt scanner client, interactive charts/maps, and service worker |
| [`auto-fueled-service`](auto-fueled-service) | Spring Boot 4.2, Java 25, Spring Security, PostgreSQL 18, Flyway, MinIO SDK, OkHttp, Gson, Apache Tika | `master` | REST API, vehicle statistics & caching, Gemini OCR, GraphHopper routing, Nominatim & Goriva.si integrations |
| [`auto-fueled-infra`](auto-fueled-infra) *(Private)* | Docker Compose, Nginx 1.31, PostgreSQL 18, MinIO/Silo, imgproxy, PowerShell/Bash scripts | `master` | Dev/prod Compose stacks, reverse proxy caching config, backup/restore, and database migration scripts *(kept private for personal server configuration)* |

---

## 🚀 Getting Started

### Prerequisites

- **Git** (with submodule support)
- **Docker & Docker Compose** (for running the full stack)
- **Node.js 24+** & **JDK 25 / Maven 3.x** (optional, for local UI/API development)

### 1. Clone with Submodules

```bash
git clone --recurse-submodules https://github.com/davidkopriva98/auto-fueled.git
cd auto-fueled
```

If you already cloned without `--recurse-submodules`:

```bash
git submodule update --init --recursive
```

### 2. Configure Environment

> **Note:** The `auto-fueled-infra` submodule is kept **private** because it holds personal home-server configuration. Visitors can browse the full frontend and backend code directly in `auto-fueled-ui` and `auto-fueled-service`.

To run the full Docker Compose stack, create an `.env` file with: `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `MINIO_ROOT_USER`, `MINIO_ROOT_PASSWORD`, `MINIO_BUCKET`, `GRAPH_HOPPER_KEY`, `APP_PUBLIC_URL`, and optional `GEMINI_API_KEY` / `GEMINI_MODEL`.

> **Tip:** Leaving `GEMINI_API_KEY` empty still lets the backend start normally; the receipt OCR endpoint returns `503 Service Unavailable` until configured.

### 3. Run the Stack

- **Development stack** (`auto-fueled-infra/dev/docker-compose.yml`):
  ```bash
  docker compose -f auto-fueled-infra/dev/docker-compose.yml up -d
  ```
- **Production stack** (`auto-fueled-infra/prod/docker-compose.yml`):
  ```bash
  docker compose -f auto-fueled-infra/prod/docker-compose.yml up -d
  ```

For service-specific local workflows, see [`auto-fueled-ui/README.md`](auto-fueled-ui/README.md) and [`auto-fueled-service/README.md`](auto-fueled-service/README.md).

### 4. Keeping Submodules Up to Date

```bash
git submodule update --remote --merge
```

---

## 🏷️ Releases & Versioning

Both `auto-fueled-ui` and `auto-fueled-service` use automated **Calendar Versioning (CalVer)** in the format `YYYY.M.MICRO` via GitHub Actions:

- Merging a PR into `development` automatically rebases `development` onto `master`.
- Running the **CalVer Release and Docker Build** workflow bumps the version (with optional `custom_version` override), builds and pushes Docker images to **GitHub Container Registry (GHCR)**, creates a GitHub Release with notes, and prunes old container tags.

---

<div align="center">
  <sub>All Rights Reserved · Published solely for portfolio review — see <a href="LICENSE">LICENSE</a></sub>
</div>
