# TECHNICAL ANNEX: U-NEED TOOL FUNCTIONALITIES

## 1. Integration and Visualization of Geospatial Information
The U-NEED tool implements advanced client-side vector geoprocessing capabilities for managing mobility assets and complex geographic data, enabling high-precision representation of urban dynamics.

<p align="center"><img src="assets/functionalities-base.png" alt="Base Cartography"/></p>


### 1.1. Base Cartography and Geographic Information
The system supports the visualization of a custom base map integrated from Mapbox, with support for satellite styles and 3D building modeling. The system allows configuring the visibility of labels, road geometries, and water bodies. Additionally, layers of essential services (hospitals, schools, universities) and districts are integrated, retrieved through OpenStreetMap integration.

<p align="center"><img src="assets/functionalities-map.png" alt="Map Visualization"/></p>

### 1.2. Mobility Assets
The system processes mobility assets based on the GTFS (General Transit Feed Specification) standard, grounding the network diagnosis in normalized technical data:

*   **Static Asset Visualization:** Detailed representation of stops and public transit route layouts, with access to specific metadata through dynamic popup windows (*tooltips*).
*   **Demand Flow Representation:** O/D matrix visualization is essential for identifying critical corridors. The tool mitigates visual occlusion issues in high-density areas by enabling filtering by volume and relevance.

| Visualization Type | Technical Application and Functionality |
| :--- | :--- |
| **Heatmaps** | Identification of densities across different parameters: accessibility, etc. |
| **3D Bars** | Volumetric visualization that facilitates quantitative comparison of flows over the geographic base. |

### 1.3. Filtering and Accessibility Engines
The filtering engine allows segmenting historical data by transport mode, date/time ranges, and weather conditions. The accessibility analysis employs algorithms (Dijkstra) that account for real road constraints: one-way streets, speed limits, and traffic signals.

![Accesibility](assets/accessibility-index.png)

---

## 2. Analytics for Inefficiency Detection

### 2.1. Coverage Analysis and Shadow Zones
Assessment of network coverage by identifying served areas and "uncovered zones". Allows configuring walkable catchment radii (e.g., 100 meters) to detect gaps in the current service offering.

### 2.2. Multimodal Isochrones
Generation of accessibility polygons based on real travel time:
*   **Public Transport:** Intervals of 15, 30, and 45 minutes.
*   **Cyclists:** Intervals of 10, 20, and 30 minutes.

### 2.3. Level of Service and Delay Assessment
*   **Traffic Status (LOS):** Classification of road segments (Free Flow, Dense, Congested, Closed) based on historical data.
*   **Delay Analysis:** Identification of recurring delay *hotspots* by route and stop to detect operational inefficiencies.

### 2.4. Restricted Zones and Intermodality
Assessment of accessibility to Low Emission Zones (LEZ) and Park & Ride (P&R) facilities, calculating connectivity and walking-time *buffers* of 10, 20, or 30 minutes.


<p align="center"><img src="assets/functionalities-zones.png" alt="Zones"/></p>

---
