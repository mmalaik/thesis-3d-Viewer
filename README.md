# Energy Certificates in 3D City Models: Interactive Viewer

An interactive 3D viewer for the results of my master's thesis, **"Automatic Integration of Energy Certificate Data into CityGML EnergyADE 3.0 using Large Language Models"** (M.Sc. Information Technologies for the Built Environment, Technical University of Munich).

**Live demo: https://mmalaik.github.io/thesis-3d-Viewer/**

Click any building to see the energy attributes that were extracted from its energy certificate and attached to it in the city model.


<img width="1470" height="742" alt="Screenshot 2026-11-30 at 17 42 08" src="https://github.com/user-attachments/assets/48762912-b2f2-4a1b-a3c8-bf661221e15a" />

---

## What this project is about

Energy Performance Certificates (EPCs) describe how much energy a building uses, but they exist as unstructured PDFs or spreadsheets. 3D city models (CityGML) describe buildings geometrically but usually carry no energy data. The thesis connects the two:

1. **Extract** energy data from EPCs using large language models.
2. **Map** it to the **CityGML Energy ADE 3.0** schema.
3. **Store** it in a 3D City Database linked to the matching building.
4. **Visualise** it, which is what this repository does.

This repository contains the visualisation layer: a web viewer, the exported 3D tiles, and the configuration that connects each building to its energy data.

## How it works

```mermaid
flowchart LR
    A[EPC PDFs / building-stock spreadsheets] --> B[LLM extraction<br/>Pydantic-validated JSON]
    B --> C[Mapping to Energy ADE 3.0<br/>and SQL write]
    C --> D[(3DCityDB<br/>PostgreSQL / PostGIS)]
    D --> E[Geometry export<br/>KML / glTF tiles]
    D --> F[Per-city tables<br/>keyed by gmlid]
    E --> G[3DCityDB Web Map Client<br/>Cesium]
    F --> H[REST endpoint]
    H --> G
    G --> I[Click a building<br/>see its energy attributes]
```

### 1. From certificates to structured data

The extraction pipeline is built as a three-node **LangGraph** workflow:

| Node | Role |
|------|------|
| 1. Extraction | An LLM reads the certificate and returns structured, **Pydantic-validated JSON**. A vision model does the primary extraction, and a text-based model acts as a backup for fields the vision model missed. Prompts are managed with LangChain. |
| 2. Mapping and writing | Fields are mapped to CityGML / Energy ADE database columns and written to the 3D City Database with SQL. |
| 3. Annex handling | Processes the additional annex file (*Anlage*) when one is available. |

The Energy ADE entities targeted include building, building partition, layered construction, device, storage device, resource, refurbishment measures and qualified attributes.

### 2. Linking records to buildings

Each city arrived in a different shape, so each needed its own way of finding the right building:

| City | Input data | How records are matched to buildings |
|------|-----------|--------------------------------------|
| **New York** | Batch building-stock spreadsheet (energy use, Energy Star score, GHG emissions, floor area, address) | By **Building Identification Number (BIN)** |
| **Melbourne** | Batch building-stock spreadsheet | Certificate coordinates are matched to footprint polygons in an open Australian government building-structures dataset. The footprint's `structure_id` is then looked up in the 3DCityDB's generic attributes to find the building. |
| **Munich** | Individual EPC certificates | Addresses are extracted from the EPC certificates and used to search the CityGML database to identify the corresponding buildings. |

### 3. Storage

All data lives in a **3D City Database (3DCityDB)** on PostgreSQL/PostGIS, with the **Energy ADE** installed through the ADE Manager. The city models are LoD2 CityGML. Geometry and energy data are kept separate: the 3D shapes stay in the standard CityGML tables, and the energy information sits in the Energy ADE tables linked to each building.

### 4. How the data is represented here

The viewer needs two kinds of data, and they are served differently:

- **Geometry**: exported from the 3DCityDB as tiled **KML/glTF** with the 3DCityDB Importer/Exporter. These static tiles are stored in this repo under `3dwebclient/data/` [TODO: confirm path] and loaded on demand as the camera moves, so only the visible area is downloaded.
- **Energy attributes**: flattened into one **materialized table per city**, keyed by the building's `gmlid`. A hosted REST endpoint returns the row for a given `gmlid`, so attributes are fetched only for the building you click and never bundled with the geometry.

When you click a building, the viewer reads its `gmlid`, requests that row, and shows the attributes in the info panel (for New York, for example: building type, address, EPC value, annual energy use, GHG emissions, Energy Star score and floor area).

## The viewer

The viewer is built on the [3DCityDB Web Map Client](https://github.com/3dcitydb/3dcitydb-web-map) (CesiumJS). The main customisations in this repository are in `3dwebclient/script.js`:

- **Default layers on launch:** New York, Munich and Melbourne are loaded automatically and each has its own thematic-data source, defined in `buildDefaultLayers()`.
- **Guide card:** a small floating panel with a short description, quick-jump buttons that fly the camera to each city, and usage tips. It can be minimised.
- **Layer list:** double-click a city in the toolbox to fly to it, and use the checkboxes to show or hide it.


## Run it locally

Any static file server works, since the viewer is plain HTML and JavaScript:

```bash
git clone https://github.com/mmalaik/thesis-3d-Viewer.git
cd thesis-3d-Viewer
python3 -m http.server 8000
# open http://localhost:8000/3dwebclient/index.html
```

The geometry loads from the repo. The energy attributes come from the hosted endpoint set in `buildDefaultLayers()`, so they need an internet connection.


## Credits

- Viewer: [3DCityDB Web Map Client](https://github.com/3dcitydb/3dcitydb-web-map), Chair of Geoinformatics, Technical University of Munich, licensed under the Apache License 2.0.
- 3D City Database and Importer/Exporter: [3DCityDB](https://www.3dcitydb.org/).
- Thesis supervision: M.Sc. Khaoula Khanna, Technical University of Munich.

## License

[TODO: state this repository's license. The viewer code derived from the 3DCityDB Web Map Client stays under Apache 2.0.]

## Author

**Mohammad Malaik Hashmi**, M.Sc. Information Technologies for the Built Environment, TUM
[www.linkedin.com/in/mohammad-malaik-hashmi-9a9841176 / ge92xal@mytum.de / mhaxmi47@gmail.com]
