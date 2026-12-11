<p align="center">
  <img src="https://raw.githubusercontent.com/mwjouini/mwjouini/main/assets/street-map-hero.svg?v=20260805_1451" alt="Mohamed Wael Jouini - GIS Manager & Spatial Data Engineer" width="100%">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/jouinimohamedwael"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-JOUINI%20Mohamed%20Wael-0A66C2?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="https://pypi.org/project/fme-mcp/"><img alt="PyPI fme-mcp" src="https://img.shields.io/pypi/v/fme-mcp?style=flat-square&logo=pypi&logoColor=white&label=PyPI%20fme-mcp&color=3775A9"></a>
  <a href="https://github.com/mwjouini/fme-mcp"><img alt="GitHub fme-mcp" src="https://img.shields.io/badge/GitHub-fme--mcp-2f9e8f?style=flat-square&logo=github&logoColor=white"></a>
  <a href="https://glama.ai/mcp/servers/mwjouini/fme-mcp"><img alt="Glama Score" src="https://glama.ai/mcp/servers/mwjouini/fme-mcp/badges/score.svg"></a>
  <a href="https://plugins.qgis.org/plugins/OpenGeoDataFR/"><img alt="Official QGIS Plugin" src="https://img.shields.io/badge/QGIS%20Repository-OpenGeoData%20France-589632?style=flat-square&logo=qgis&logoColor=white"></a>
  <a href="https://plugins.qgis.org/plugins/geoban_france/"><img alt="Official QGIS Plugin" src="https://img.shields.io/badge/QGIS%20Repository-GeoBan%20France-589632?style=flat-square&logo=qgis&logoColor=white"></a>
  <a href="https://github.com/mwjouini/qgis-cad-suite"><img alt="GitHub QGIS CAD Suite" src="https://img.shields.io/badge/GitHub-QGIS%20CAD%20Suite-589632?style=flat-square&logo=qgis&logoColor=white"></a>
  <a href="https://spanc.cc-sablons.com"><img alt="WebGIS Platform SPANC" src="https://img.shields.io/badge/Web%20Portal-SPANC%20Platform-0284c7?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <a href="CV_Mohamed_Wael_Jouini.pdf"><img alt="Download CV PDF" src="https://img.shields.io/badge/CV-Download%20PDF-e11d48?style=flat-square&logo=adobeacrobatreader&logoColor=white"></a>
</p>

---

# Mohamed Wael JOUINI
**GIS Manager | Spatial Data Engineer | Geospatial & AI Systems Architect**

> *Utility networks, spatial ETL and QGIS tooling for French local authorities.*

---

## Profile

GIS Manager at the Communauté de Communes des Sablons, in charge of the drinking water, wastewater and stormwater network data (STAR-Eau, RAEPA) and the tools built on it. Automates spatial ETL with FME (FME Form Advanced certified), Python and PyQGIS. Author of two plugins on the official QGIS repository, of the open-source **QGIS CAD Suite**, and of **`fme-mcp`**, an MCP server that lets AI agents inspect, run and debug FME workspaces, from FME 2018 to 2026. Holds two Master's degrees, in Geomatics & Remote Sensing and in Urban Planning.

---

## Core Pillars of Expertise

| Utility Networks & GIS Administration | Spatial ETL & Automation (FME / Python / MCP) |
| :--- | :--- |
| Structuring and governance of utility network data (Drinking Water, Wastewater, Stormwater) compliant with French national standards **STAR-Eau** and **RAEPA**, integration of **STAR-DT** as-built surveys, CCTV pipeline inspection (**ITV**) validation, and operational performance indicators. | Enterprise geospatial workflows automated with certified **FME Form Advanced**, custom **PyQGIS** development, production-grade Python automation suites, and Model Context Protocol (MCP) servers connecting GIS engines to autonomous AI agents. |
| **Urban Planning & Statutory Land Use (ADS)** | **WebGIS Infrastructure & Cloud Servers** |
| Digitization of municipal master plans (**PLU**), public utility easements (**SUP**), cadastral fabric integration (PCI Etalab), and spatial analysis supporting statutory planning and building permit reviews. | Production **GeoServer** map servers, **Linux (Debian/Ubuntu)** & **Windows Server** administration, Bash/PowerShell scripting, and high-performance databases with **PostgreSQL / PostGIS**. |

---

## Featured Projects & Engineering Work

| Project | Domain & Technologies | Links |
| :--- | :--- | :---: |
| <a href="https://github.com/mwjouini/fme-mcp"><img src="https://raw.githubusercontent.com/mwjouini/fme-mcp/main/docs/assets/logo.png" alt="fme-mcp logo" width="36" height="36" align="left" style="margin-right: 10px;" /></a> **fme-mcp**<br>*(MCP server, PyPI package, v1.1)* | Model Context Protocol server for Safe Software FME, from FME 2018.0 to 2026+: FME Form locally (`fme.exe`, `fmeobjects`) and FME Flow through its REST API v3/v4. Any MCP client (Claude Desktop, Claude Code, Cursor, VS Code, Windsurf, LangChain, OpenAI Agents SDK) can discover, inspect, audit and run FME workspaces with 50+ tools in 10 domains, including reprojection, overlay, data profiling and data contracts. Security on by default: directory sandbox, command guard, SSRF filtering, role-based access, secret and PII redaction, and an HMAC-chained audit log. Ships as a one-command installer, standalone binaries, a Docker image and a PyPI package; CI runs Bandit, pip-audit and gitleaks. | [PyPI Package](https://pypi.org/project/fme-mcp/) • [GitHub Repository](https://github.com/mwjouini/fme-mcp) • [Documentation](https://mwjouini.github.io/fme-mcp/) • [Glama Registry](https://glama.ai/mcp/servers/mwjouini/fme-mcp) |
| **QGIS CAD Suite** *(QGIS 3.x / 4.x plugin, open source, v0.1.0)* | CAD drafting inside QGIS: ribbon, crosshair cursor, object snapping, an AutoCAD-style command line with autocompletion, ByLayer properties and A3/A4 title blocks. Exports GIS layers to DXF or DWG and reads them back after editing in AutoCAD with the CRS, units, typed attributes, feature IDs, true curves and styles intact; edits made in CAD sync back as one undo step. Runs on QGIS 3.22 to 4.x (Qt5 and Qt6). | [GitHub Repository](https://github.com/mwjouini/qgis-cad-suite) • [Download v0.1.0](https://github.com/mwjouini/qgis-cad-suite/releases/latest) |
| **OpenGeoData France** *(Official QGIS Plugin)* | Search and one-click import of French open geodata (IGN GéoPlateforme, Cadastre PCI, GPU urbanism documents, BAN, ZNIEFF/Natura 2000, PPRN, 1950s aerial photos, Pléiades imagery), clipped to a region, department, EPCI or commune. Version 1.1 runs on QGIS 3.22 to 4.x; CI tests it on both QGIS 3 and QGIS 4, and a weekly job checks that its 45 data services still answer. | [QGIS Plugin Portal](https://plugins.qgis.org/plugins/OpenGeoDataFR/) • [GitHub Repository](https://github.com/mwjouini/OpenGeoData-France) |
| **GeoBan France** *(Official QGIS Plugin)* | PyQGIS plugin for address geocoding (BAN, the French national address database) and cadastral parcel lookup (IGN API Carto), with a one-click A4 PDF map layout. | [QGIS Plugin Portal](https://plugins.qgis.org/plugins/geoban_france/) • [GitHub Repository](https://github.com/mwjouini/GeoBan-France) |
| **SPANC & Hydra Enterprise WebGIS Platform** *(Production CC des Sablons)* | Integrated enterprise web platform for managing, diagnosing, and inspecting on-site sanitation facilities (SPANC & Hydra). Features Leaflet interactive mapping with IGN Parcellaire Express cadastral parcels, universal stylus/touch digital signatures (`SignaturePad v5`), dynamic multi-step forms with progress tracking, automated generation of certified PDF inspection reports with georeferenced cadastral plans, and a Flask / PostgreSQL stack running on Linux Debian. | [Access Web Portal](https://spanc.cc-sablons.com) |
| **STAR-Eau Utility Network GIS Infrastructure** | Standardized geospatial modeling and asset management for drinking water, wastewater, and stormwater infrastructure compliant with French STAR-Eau (RAEPA) standards, automated as-built survey integration, and compliance dashboards. | *Intercommunal Infrastructure* |

---

## Professional Experience

### GIS Manager
**Communauté de Communes des Sablons** | *Feb. 2024 – Present* | France
- Oversee and administer enterprise GIS datasets for wastewater, stormwater, and drinking water networks compliant with STAR-Eau and RAEPA geostandards.
- Integrate contractor as-built plans, CCTV pipe inspection reports (ITV), leak detection surveys, and regulatory compliance audits.
- Build and monitor operational KPIs on utility coverage, network condition, and municipal asset lifecycle.
- Manage spatial datasets supporting statutory planning and building permit reviews (ADS): Local Master Plans (PLU), public utility easements (SUP), and cadastral parcels.
- Expand the intercommunal spatial data catalog: road infrastructure, housing, tourism, public transit, and waste management.
- Maintain and scale web mapping applications and desktop GIS tools; provide technical support and customize GIS tooling to match operational business workflows.
- Maintain and enhance the SPANC WebGIS platform, oversee electronic signature workflows, and author FME automation workspaces for network data ingestion and continuous synchronization.

### Geomatician / GIS Engineer
**G’AUCUBE – Geoscience & Geomatics Consultancy** | *2023 – 2024* | Île-de-France, France
- Authored engineering technical reports and spatial cartographic deliverables for major infrastructure utility networks.
- Located and georeferenced underground utility networks in national legal coordinate reference systems (RGF93 / Lambert-93).
- Built and configured a centralized GIS platform for geothermal district heating as-built tracking.
- Generated multi-utility as-built surveys: electricity, drinking water, wastewater, stormwater, fiber optics, telecom, and district heating (STAR-DT compliant).

### GIS Intern
**G’AUCUBE – Geoscience & Geomatics Consultancy** | *2022* | Rueil-Malmaison, France
- Contributed to district heating GIS workflows in Rueil-Malmaison.
- Drafted geothermal network as-built maps and structured concessionaire utility databases.
- Deployed an interactive WebGIS platform with public and private user tiers.

### GIS Intern
**Coastal Protection and Planning Agency (APAL)** | *2021* | Tunisia
- Implemented a mobile GIS application for field beach occupancy and concession surveys.
- Developed a mobile data collection system to store, manage, and query geospatial field data.
- Participated in coastal defense planning for the Bizerte shoreline and trained municipal staff on QGIS.

### GIS Project Officer
**NourGis Consulting** | *2019 – 2020* | Tunisia
- Contributed to coastal planning and zone management projects across Greater Tunis and Sousse.
- Programmed beach zoning plans and built a structured GIS repository to enhance coastal space stewardship.
- Produced detailed cartographic atlases and environmental sensitivity maps.

### GIS & Urban Planning Intern
**Ministry of Equipment, Housing and Infrastructure** | *2018 (4 months)* | Tunisia
- Conducted spatial research on establishing an Urban GIS for the city of Raoued.
- Assisted in the revision of the Urban Master Plan (PAU) and proposed spatial coherence guidelines.
- Modeled the municipal geographic database for land use patterns and public facilities.

---

## Certifications & Continuing Education

- <img src="https://img.shields.io/badge/Certification-FME%20Form%20Advanced%202025-7A2882?style=flat-square&logo=safe&logoColor=white" alt="FME Advanced"> **FME Form Advanced** *(Safe Software / Avineon Tensing)* — June 2025
- <img src="https://img.shields.io/badge/Certification-FME%20Form%20Basic%202024-9C27B0?style=flat-square" alt="FME Basic"> **FME Form Basic** *(Safe Software)* — July 2024
- <img src="https://img.shields.io/badge/Accreditation-AIPR%20Designer-0284C7?style=flat-square" alt="AIPR Designer"> **AIPR Designer** *(Network Damage Prevention Accreditation)* — May 2023

---

## Technical Skills & Tooling

- **GIS, Cartography & CAD**: QGIS, AutoCAD, MicroStation, DWG/DXF/GeoPackage Interoperability, ArcGIS Pro, WebGIS & Mobile GIS, Georeferencing, Thematic Mapping, Spatial Analysis, As-Built Surveying.
- **Databases & Interoperability**: PostgreSQL, PostGIS, GeoServer, Safe Software FME Form / Flow, CCTV Inspection Reports (ITV), Automated Ingestion Pipelines.
- **Geostandards & Regulations**: STAR-Eau, RAEPA, STAR-DT, Cadastre PCI Etalab, Statutory Planning (PLU / SUP), Building Permit Review (ADS).
- **Development & Cloud Systems**: Python (PyQGIS, Typer, Flask, Pydantic), MCP (Model Context Protocol), JavaScript (Leaflet, OpenLayers), Linux (Ubuntu/Debian), Nginx, Apache, Windows Server, PowerShell, Bash.
- **Technical Leadership**: Stakeholder training, user support, engineering documentation, cross-functional project management, public contractor supervision.

---

## Education & Degrees

- **Master’s Degree in Urban Planning and Territorial Development**  
  National School of Architecture and Urbanism (ENAU) | *2018 – 2022*
- **Master’s Degree in Geomatics Sciences: GIS and Remote Sensing**  
  Faculty of Mathematical, Physical and Natural Sciences of Tunis | *2019 – 2021*
- **Bachelor’s Degree in Construction and Urban Planning (Operational Urbanism)**  
  ISTEUB | *2015 – 2018*
- **Baccalaureate in Technical Sciences**  
  Lycée Ibn Abi Dhief | *2014 – 2015*

---

## Languages

- **English**: Fluent / Professional Working Proficiency
- **French**: Bilingual / Native-level
- **Arabic**: Native Language
- **German**: Intermediate / Working Knowledge

---

## Contact & Connect

- 📍 **Location**: France
- 📧 **Email**: [mohamed.wael.jouini@gmail.com](mailto:mohamed.wael.jouini@gmail.com)
- 💼 **LinkedIn**: [linkedin.com/in/jouinimohamedwael](https://www.linkedin.com/in/jouinimohamedwael)
- 🐙 **GitHub**: [github.com/mwjouini](https://github.com/mwjouini)
- 📦 **PyPI**: [pypi.org/project/fme-mcp](https://pypi.org/project/fme-mcp/)
- 🗺️ **Projects & Extensions**: [fme-mcp](https://github.com/mwjouini/fme-mcp) • [fme-mcp docs](https://mwjouini.github.io/fme-mcp/) • [OpenGeoData France](https://plugins.qgis.org/plugins/OpenGeoDataFR/) • [GeoBan France](https://plugins.qgis.org/plugins/geoban_france/) • [QGIS CAD Suite](https://github.com/mwjouini/qgis-cad-suite) • [SPANC Web Portal](https://spanc.cc-sablons.com)
- 📄 **Full Resume**: [Download CV (PDF)](CV_Mohamed_Wael_Jouini.pdf)
