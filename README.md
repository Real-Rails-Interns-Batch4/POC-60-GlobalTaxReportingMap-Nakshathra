# POC-60: Global Tax Reporting Map (Governance & Trust Rail)

> **Real Rails Intelligence Library — Production-Style Demo**  
> *A dark-themed, interactive cross-border CRS tax reporting map and governance network dashboard.*

---

## 🌟 Executive Overview

**POC-60: Global Tax Reporting Map** visualizes the global Automatic Exchange of Information (AEOI) under the **OECD Common Reporting Standard (CRS)** and **US FATCA** network. Built for the **Real Rails Intelligence Library** under the **Governance & Trust** rail, this application provides transparent, interactive storytelling for:
1. **Everyday Viewers**: Understanding how 120+ countries automatically share financial account data to prevent offshore tax evasion.
2. **System Builders**: Technical architecture mapping OECD MCAA schemas, Leaflet raster visualizers, and animated polyline vectors.
3. **Capital Allocators**: Institutional risk assessment for cross-border fund structures and CARF (Crypto-Asset Reporting Framework) readiness.

---

## 🛠️ Architecture & Tech Stack

* **Core Framework**: React 18 + Vite
* **Styling**: Tailwind CSS + Custom Dark Theme Glassmorphism Tokens
* **Map & Data Viz**: Leaflet + React-Leaflet + SVG Polyline Flow Vectors + Recharts
* **Icons & UI**: Lucide Icons
* **Data Sources**: Ingested OECD CRS MCAA Reference Data & World Bank Development Indicators.

---

## 🚀 How to Run Locally

### Prerequisites
- **Node.js**: v18.0.0 or higher
- **npm**: v9.0.0 or higher

### Steps
1. **Navigate to the Project Directory**:
   ```bash
   cd C:\Users\ajish\.gemini\antigravity\scratch\POC-60-GlobalTaxReportingMap
   ```

2. **Install Dependencies**:
   ```bash
   npm install
   ```

3. **Start Development Server**:
   ```bash
   npm run dev
   ```

4. **Open in Browser**:
   Open your browser and navigate to `http://localhost:3000`.

---

## 📊 Key Features

- **🗺️ Interactive Dark Global Map**: Custom Leaflet dark raster tiles featuring glowing jurisdiction markers, status popups, and cross-border flow arcs.
- **📈 Adoption Wave Timeline**: Interactive 2017–2026+ CRS timeline showing adoption waves alongside volume distribution bar charts.
- **🔍 Filterable Jurisdiction Matrix**: Search by country name, country code, region, and status (Active CRS, FATCA, Committed, Pending).
- **🔒 Bilateral Flow Cards**: Visual representation of active financial account exchange volumes and 256-bit CTS encryption statuses.
- **💡 Multi-Persona Intelligence Rail**: Instant persona toggling for Everyday Viewers, System Builders, and Capital Allocators.

---

## 🛡️ Real Rails Audit Gate Compliance

- **Gate 1 — Visualization Audit Review (VAR)**: `VAR PASS` verified in [`VAR_REPORT.md`](file:///C:/Users/ajish/.gemini/antigravity/scratch/POC-60-GlobalTaxReportingMap/VAR_REPORT.md).
- **Gate 2 — Functional UAT Checklist**: `UAT PASS` verified in [`UAT_CHECKLIST.md`](file:///C:/Users/ajish/.gemini/antigravity/scratch/POC-60-GlobalTaxReportingMap/UAT_CHECKLIST.md).
