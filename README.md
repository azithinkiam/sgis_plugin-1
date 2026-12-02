# surveyorGIS (sGIS)

**The Enterprise Field-to-Finish QGIS Operations Suite for Land Surveyors, Civil Engineers & Geospatial Teams**

[![QGIS Version](https://img.shields.io/badge/QGIS-3.40.1%2B-589632?logo=qgis&logoColor=white)](https://qgis.org/)
[![PostgreSQL / PostGIS](https://img.shields.io/badge/PostgreSQL%20%2F%20PostGIS-Enabled-336791?logo=postgresql&logoColor=white)](https://postgis.net/)
[![Python Version](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![License: GPL v3](https://img.shields.io/badge/License-GPL--3.0-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)

---

## Executive Summary

**surveyorGIS (sGIS)** transforms QGIS from a general-purpose desktop mapping client into an integrated, end-to-end production hub purpose-built for professional land surveying operations.

Originally engineered to meet the demanding boundary, cadastral, and regulatory workflows of licensed land surveyors in the State of Maine, **sGIS** eliminates the friction of disconnected software ecosystems. Instead of forcing technicians and project managers to bounce between standalone CAD packages, flat spreadsheets, manual file hierarchies, and buried QGIS Processing Toolbox algorithms, **sGIS** unifies **spatial database management, job tracking, CAD deliverable generation, 3D LiDAR web publishing, and automated reporting** inside one cohesive, intuitive interface.

> *"Built by surveyors, for surveyors—bringing enterprise PostGIS discipline, one-click CAD exports, and browser-based 3D point clouds directly into your daily QGIS workflow."*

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
* **Browser-Based 3D Visualization:** Converts classified point cloud datasets into self-contained Potree WebGL web pages.
* **Zero Client Software Required:** Share interactive 3D terrain, cross-sections, and elevation models with clients, engineers, and field crews via a standard web link or local network folder.

### 5. Integrated 360° Field Imagery & Standardized Symbology (`360Tools` & QML)
* **`360Tools` Module:** Link and inspect panoramic 360-degree site photography directly alongside your map features for virtual site visits and monument verification.
* **Curated `QML/` & `forms/` Libraries:** Ships with pre-built QGIS layer style definitions and custom attribute entry forms so every team member sees uniform symbology and validated data fields.

---

## System Architecture

```text
+-----------------------------------------------------------------------------------+
|                          QGIS Desktop Client (v3.40.1+)                           |
|  sGIS Menu & Qt Dialogs (sgis_menu.py / sgis_dialogs.py) <-> config.json          |
+-----------------------------------------------------------------------------------+
                                         |
                        Live SQL & Spatial Transactions
                                         v
+-----------------------------------------------------------------------------------+
|                       PostgreSQL + PostGIS Spatial Database                       |
|                [ Jobs ]  <->  [ Parcels ]  <->  [ Plans & Supplementals ]         |
+-----------------------------------------------------------------------------------+
                                         |
                         Automated Deliverable Pipelines
                                         v
+--------------------+--------------------+--------------------+--------------------+
|     CAD Files      |   Job Documents    |     Potree 3D      |  360° Site Imagery |
|  DXF / DWG Exports | .xlsx / .pdf Rpts  | WebGL Point Clouds |  Panoramic Viewer  |
+--------------------+--------------------+--------------------+--------------------+
```

---

## Prerequisites & System Requirements

Before deploying surveyorGIS, ensure your workstations and server meet the following baseline requirements:
* **Desktop GIS:** QGIS v3.40.1 or newer (64-bit Windows/Linux/macOS).
* **Spatial Database:** PostgreSQL (v13+) with the PostGIS spatial extension enabled and accessible over LAN/VPN.
* **Python Libraries:** Uses standard libraries bundled with the QGIS Python environment (`psycopg2` for PostgreSQL connectivity, `openpyxl` / `xlwings` for spreadsheet generation).
* **Optional External Binaries:** `PotreeConverter` (if generating new 3D Potree octrees from raw LAS/LAZ point clouds).

---

## Installation & Deployment Guide

### Step 1: Install the Plugin into Your QGIS Profile
Clone the repository directly into your active QGIS user profile's `python/plugins` directory:

```bash
git clone https://github.com/brsmaine/sgis_plugin.git
```

> **Tip:** To locate your exact plugin folder in QGIS, open **Settings → User Profiles → Open Active Profile Folder**, then navigate to `python/plugins/`.

### Step 2: Configure `config.json`
sGIS separates all organization-specific settings from the core Python codebase. Open `config.json` in the plugin root directory and customize your environment parameters:
* **Database Connection:** Host IP/domain, port (`5432`), database name, schema names, and sequence identifiers.
* **Network Storage Paths:** Root directories for active survey jobs, archived plans, CAD export folders, and Potree web hosting directories.
* **Template Mappings:** Paths to `GIS_templates.xlsx` and default `QML/` style presets.

### Step 3: Activate in QGIS
1. Restart QGIS so the Plugin Manager indexes the new `sgis_plugin` directory.
2. Navigate to **Plugins → Manage and Install Plugins...**
3. Select the **Installed** tab and enable the checkbox next to **surveyorGIS (sGIS)**.
4. The **sGIS** menu and toolbar icons will immediately appear in your main QGIS workspace.

---

## Repository Directory Map

```text
sgis_plugin/
├── 360Tools/            # Panoramic 360° site photo integration and spatial viewers
├── QML/                 # Standardized QGIS layer symbology and label style presets
├── UI/                  # Qt Designer (.ui) interface layouts for custom dialogs
├── forms/               # Custom attribute data-entry forms bound to PostGIS tables
├── icons/               # Custom toolbar and menu action icons
├── images/              # Documentation screenshots and UI visual assets (sgisSnap.jpg)
├── GIS_templates.xlsx   # Master Excel workbook template for automated job reporting
├── config.json          # Externalized organization, path, and database configuration
├── sgis_dialogs.py      # Core workflow controllers, SQL queries, and export engines
├── sgis_menu.py         # QGIS toolbar, menu registration, and plugin lifecycle hooks
├── __init__.py          # QGIS Python plugin entry point
├── metadata.txt         # Official QGIS Plugin Manager metadata and version info
└── LICENSE.txt          # GNU General Public License v3.0
```

### UI Preview
![surveyorGIS Interface Preview](https://github.com/brsmaine/sgis_plugin/blob/master/images/sgisSnap.jpg?raw=true)

---

## Release History

### `v3.40.1a` — Modernization & Externalized Configuration
* **QGIS 3.40.1 Compatibility:** Updated PyQGIS API calls, Qt widgets, and spatial geometry handlers for full compatibility with the latest QGIS release.
* **Dynamic `config.json` Loading:** Refactored organization-specific file paths, database parameters, and institutional references out of hardcoded scripts into `config.json`, read dynamically on plugin load and reload.
* **Codebase Sanitization:** Removed legacy hardcoded paths and organization-specific strings to prepare the suite for broader multi-firm deployment.

---

## License & Support

Distributed under the GNU General Public License v3.0 (GPL-3.0). You are free to use, modify, and distribute this software under the terms of the GPL-3.0 license (see [`LICENSE.txt`](https://github.com/brsmaine/sgis_plugin/blob/main/LICENSE.txt) for complete legal terms).

For bug reports, feature requests, or pull requests, visit the repository issue tracker at [github.com/brsmaine/sgis_plugin](https://github.com/brsmaine/sgis_plugin/issues).
