# surveyorGIS (sGIS)

**The Enterprise Field-to-Finish QGIS Operations Suite for Land Surveyors, Civil Engineers & Geospatial Teams**

[![QGIS Compatibility](https://shields.io)](https://qgis.org)
[![Database Engine](https://shields.io)](https://postgis.net)
[![Python](https://shields.io)](https://python.org)
[![License: GPL v3](https://shields.io)](https://gnu.org)

---

![Land Surveying & Cadastral Mapping Banner](https://unsplash.com)

| Field Surveying & Monumentation | Topographic & Cadastral Spatial Analysis |
| :---: | :---: |
| ![Field Surveying Equipment](https://unsplash.com) | ![Topographic Mapping & GIS](https://unsplash.com) |

## Executive Summary

**surveyorGIS (sGIS)** transforms QGIS from a general-purpose desktop mapping client into an integrated, end-to-end production hub purpose-built for professional land surveying operations. 

Originally engineered to meet the demanding boundary, cadastral, and regulatory workflows of licensed land surveyors in the State of Maine, **sGIS** eliminates the friction of disconnected software ecosystems. Instead of forcing technicians and project managers to bounce between standalone CAD packages, flat spreadsheets, manual file hierarchies, and buried QGIS Processing Toolbox algorithms, sGIS unifies **spatial database management, job tracking, CAD deliverable generation, 3D LiDAR web publishing, and automated reporting** inside one cohesive, intuitive interface.

> *"Built by surveyors, for surveyors—bringing enterprise PostGIS discipline, one-click CAD exports, and browser-based 3D point clouds directly into your daily QGIS workflow."*

---

## Application Preview

![surveyorGIS Main Interface Preview](https://githubusercontent.com)
*The sGIS interface running inside QGIS 3.40+, providing streamlined menu access to PostgreSQL/PostGIS job records, parcel selections, and automated output pipelines.*

---

## Why Surveying & Geospatial Firms Choose sGIS

| Operational Challenge | The Traditional Bottleneck | The surveyorGIS (sGIS) Advantage |
| :--- | :--- | :--- |
| **Project & Parcel Tracking** | Scattered shapefiles, local folders, and manual spreadsheet logs prone to version conflicts. | **Centralized PostgreSQL/PostGIS Backend:** Multi-user spatial locking, relational job/plan/supplemental tracking, and standardized attribute forms. |
| **Software Complexity** | Technicians waste hours digging through dozens of native QGIS Processing Toolbox menus. | **Purpose-Built Surveyor UI:** Clean, custom Qt Designer dialogs (`UI/`) and top-level menus (`sgis_menu.py`) tailored to real-world survey tasks. |
| **CAD Interoperability** | Painful manual reprojections, broken symbology, and layer cleanup before drafting in AutoCAD/Carlson. | **Automated CAD Output Generation:** Exports structured, layer-standardized vector deliverables ready for immediate drafting. |
| **3D Point Cloud Delivery** | Massive LAS/LAZ LiDAR files are impossible to email or open on client machines without heavy software. | **One-Click Potree Web Generation:** Packages 3D point clouds into interactive, browser-ready web viewers for instant client & field review. |
| **Deployment & Scaling** | Hardcoded file paths and database credentials require rewriting code for every workstation or firm. | **External `config.json` Architecture:** Configure schemas, paths, and templates once in JSON and deploy seamlessly across your entire office. |

---

## Deep-Dive Capabilities & Modules

### 1. Multi-Mode Job, Plan & Supplemental Management
Manage the full lifecycle of every survey project directly on the map canvas backed by PostgreSQL/PostGIS spatial tables:
* **Parcel-Based Workflows:** Select existing municipal or regional cadastral parcels to initialize new job records, track abutters, and link historical survey plans.
* **Freehand & Line-Based Workflows:** Define custom project extents, right-of-way corridors, utility easements, and linear traverses on the fly when parcel polygons are unavailable or incomplete.
* **Supplemental Record Linking:** Associate field updates, boundary revisions, and supplemental surveys directly to parent job IDs while preserving full relational history.

### 2. Automated Job Document & Workbook Generation (`GIS_templates.xlsx`)
Turn spatial selections and database attributes into standardized office documentation with zero manual re-typing:
* Automatically populates structured Excel workbooks (`GIS_templates.xlsx`) and project intake sheets using live PostGIS record metadata.
* Enforces consistent job numbering, client indexing, and regulatory checklist formatting across every project folder.

### 3. Seamless CAD Deliverable Pipeline
Bridge the gap between GIS spatial analysis and precision survey drafting:
* Extracts project-specific vector geometry (parcels, control points, monuments, easements, and linework) into clean, drafting-ready CAD formats.
* Applies standardized layer naming and coordinate reference system (CRS) transformations automatically during export.

### 4. Interactive 3D LiDAR & Potree Webpage Generation
![3D Terrain & Elevation Modeling](https://unsplash.com)
* **Browser-Based 3D Visualization:** Converts classified point cloud datasets into self-contained **Potree** WebGL web pages.
* **Zero Client Software Required:** Share interactive 3D terrain, cross-sections, and elevation models with clients, engineers, and field crews via a standard web link or local network folder.

### 5. Integrated 360° Field Imagery & Standardized Symbology (`360Tools` & `QML`)
* **`360Tools` Module:** Link and inspect panoramic 360-degree site photography directly alongside your map features for virtual site visits and monument verification.
* **Curated `QML/` & `forms/` Libraries:** Ships with pre-built QGIS layer style definitions and custom attribute entry forms so every team member sees uniform symbology and validated data fields.

---

## System Architecture

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                          QGIS Desktop Client (v3.40.1+)                 │
│  ┌──────────────────────────┐        ┌───────────────────────────────┐  │
│  │  sGIS Menu & Qt Dialogs  │◄──────►│        config.json            │  │
│  │ (sgis_menu / sgis_dialogs│        │ (DB Credentials, Paths, Rules)│  │
│  └────────────┬─────────────┘        └───────────────────────────────┘  │
└───────────────┼─────────────────────────────────────────────────────────┘
                │
                ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                    PostgreSQL + PostGIS Spatial Database                │
│         [ Jobs ]  ◄──►  [ Parcels ]  ◄──►  [ Plans & Supplementals ]    │
└───────────────┬─────────────────────────────────────────────────────────┘
                │
      ┌─────────┴─────────┬──────────────────────┬────────────────────┐
      ▼                   ▼                      ▼                    ▼
┌───────────┐      ┌─────────────┐        ┌─────────────┐      ┌────────────┐
│ CAD Files │      │ Job Docs    │        │ Potree 3D   │      │ 360° Site  │
│ (DXF/DWG) │      │ (.xlsx/.pdf)│        │ Web Viewer  │      │ Imagery    │
└───────────┘      └─────────────┘        └─────────────┘      └────────────┘
```

---

## Prerequisites & System Requirements

Before deploying **surveyorGIS**, ensure your workstations and server meet the following baseline requirements:

* **Desktop GIS:** [QGIS](https://qgis.org) **v3.40.1** or newer (64-bit Windows/Linux/macOS).
* **Spatial Database:** [PostgreSQL](https://postgresql.org) (v13+) with the [PostGIS](https://postgis.net) spatial extension enabled and accessible over LAN/VPN.
* **Python Libraries:** Uses standard libraries bundled with the QGIS Python environment (`psycopg2` for PostgreSQL connectivity, `openpyxl` / `xlwings` for spreadsheet generation).
* **Optional External Binaries:** `PotreeConverter` (if generating new 3D Potree octrees from raw LAS/LAZ point clouds).

---

## Installation & Deployment Guide

### Step 1: Install the Plugin into Your QGIS Profile
Clone the repository directly into your active QGIS user profile's `python/plugins` directory:

```bash
git clone https://github.com
```

> **Tip:** To locate your exact plugin folder in QGIS, open **Settings → User Profiles → Open Active Profile Folder**, then navigate to `python/plugins/`.

### Step 2: Configure `config.json`
sGIS separates all organization-specific settings from the core Python codebase. Open `config.json` in the plugin root directory and customize your environment parameters:

* **Database Connection:** Host IP/domain, port (`5432`), database name, schema names, and sequence identifiers.
* **Network Storage Paths:** Root directories for active survey jobs, archived plans, CAD export folders, and Potree web hosting directories.
* **Template Mappings:** Paths to `GIS_templates.xlsx` and default `QML/` style presets.

### Step 3: Activate in QGIS
1. Restart **QGIS** so the Plugin Manager indexes the new `sgis_plugin` directory.
2. Navigate to **Plugins → Manage and Install Plugins...**
3. Select the **Installed** tab and enable the checkbox next to **surveyorGIS (sGIS)**.
Use code with caution.
4. The sGIS menu and toolbar icons will immediately appear in your main QGIS workspace.

Repository Directory Map

text sgis_plugin/ ├── 360Tools/            # Panoramic 360° site photo integration and spatial viewers ├── QML/                 # Standardized QGIS layer symbology and label style presets ├── UI/                  # Qt Designer (.ui) interface layouts for custom dialogs ├── forms/               # Custom attribute data-entry forms bound to PostGIS tables ├── icons/               # Custom toolbar and menu action icons ├── images/              # Documentation screenshots and UI visual assets (sgisSnap.jpg) ├── GIS_templates.xlsx   # Master Excel workbook template for automated job reporting ├── config.json          # Externalized organization, path, and database configuration ├── sgis_dialogs.py      # Core workflow controllers, SQL queries, and export engines ├── sgis_menu.py         # QGIS toolbar, menu registration, and plugin lifecycle hooks ├── __init__.py          # QGIS Python plugin entry point ├── metadata.txt         # Official QGIS Plugin Manager metadata and version info └── LICENSE.txt          # GNU General Public License v3.0 

Release History


v3.40.1a — Modernization & Externalized Configuration

• QGIS 3.40.1 Compatibility: Updated PyQGIS API calls, Qt widgets, and spatial geometry handlers for full compatibility with the latest QGIS release.
• Dynamic config.json Loading: Refactored organization-specific file paths, database parameters, and institutional references out of hardcoded scripts into config.json, read dynamically on plugin load and reload.
• Codebase Sanitization: Removed legacy hardcoded paths and organization-specific strings to prepare the suite for broader multi-firm deployment.

License & Attribution

Distributed under the GNU General Public License v3.0 (GPL-3.0). You are free to use, modify, and distribute this software under the terms of the GPL-3.0 license. See LICENSE.txt for complete legal terms.

Support, Contributions & Contact

We welcome feedback, bug reports, and feature enhancements from the land surveying and open-source GIS communities:
• Bug Reports & Feature Requests: Please open a detailed ticket via the GitHub Issues tracker.
• Pull Requests: Fork the repository, create a feature branch, and submit a PR with clear documentation of your changes.
