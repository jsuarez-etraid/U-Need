# User Manual

## 1. System Philosophy and Architecture
U-NEED is a specialized Big Data analytics and visualization framework engineered for municipal authorities and transport operators. The platform centralizes multimodal mobility data to identify systemic inefficiencies, such as service gaps and capacity bottlenecks, facilitating data-driven strategic planning. 

The technical stack utilizes Go for high-performance web application delivery and MongoDB for scalable document storage. Also python for heavy GIS-related tasks is used in some specialized microservices.

The frontend leverages React for a responsive interface, while the geospatial engine is powered by KeplerGL, DubkDB and Mapbox. This architecture ensures high-performance WebGL-based rendering for complex, large-scale urban datasets.

## 2. Technical Infrastructure Requirements
Optimal platform performance, particularly for 3D geospatial rendering, requires specific hardware and software configurations. 

### 2.1 Hardware Specifications
Efficient data processing necessitates a Quad-core CPU (Intel Core i5 or equivalent) and a minimum of 8 GB of RAM. Given the reliance on WebGL for spatial analysis, a dedicated GPU with at least 2GB of VRAM (e.g., NVIDIA GeForce GTX 1050) is highly recommended. Users must maintain a stable internet connection with a minimum download speed of 25 Mbps to handle real-time data streaming and map tile loading.

### 2.2 Software and Deployment
The platform supports Windows 10, macOS 10.15 (Catalina), and Ubuntu 18.04 or later. Access is optimized for the latest stable versions of Google Chrome, Mozilla Firefox, and Microsoft Edge. Deployment is handled via individual cloud-based setups for each city, allowing for localized data source integration and specific geographic configurations.

## 3. User Governance and Access Control
The system implements a tiered permission structure to maintain data security and operational focus. 

* **U-NEED Administrator:** Managed by the core development team, this role oversees project-wide deployment, initial data source linking, and global account management.
* **Site Administrator:** Provides full operational access to a specific city’s deployment, including the Administration Tool for autonomous data management.
* **Site Visualizer:** A restricted role focused on analysis and visualization, lacking access to administrative and data modification features.

Administrators can further refine permissions to isolate sensitive datasets or restrict access to specific third-party mobility feeds, ensuring that users interact only with relevant information.

## 4. Interface and Operational Workflow
U-NEED manages static GTFS feeds, including stop locations and route definitions, and allows for the integration of custom city districts via GeoJSON or Shapefile imports. Additionally, it handles static infrastructure data for micromobility services, such as bike-sharing stations, ensuring the analytical engine reflects the current state of the urban mobility network.

The U-NEED interface is designed for selective data processing to maintain browser performance. Upon authentication, a welcome interface allows users to load only the specific data layers—such as routes, stops, or low-emission zones—required for their current study.

The primary workspace features a centralized map view with two main control hubs:
* **The Toolbox (Left):** Houses core analytical modules, including O/D data imports and sharing functions. This area enables deep interaction with historical datasets and the export of results for external simulation.
* **Map Settings (Right):** Provides tools for visual customization, including dual-map comparison views, 3D toggles, and drawing tools for spatial filtering. 

The interface also includes a Geocoder for address-based navigation and a customizable Tooltip system for inspecting asset metadata. These components work in tandem to provide a high-precision environment for detecting and mitigating public transport inefficiencies.
