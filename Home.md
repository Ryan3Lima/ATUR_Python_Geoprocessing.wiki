**Welcome to the ATUR_Python_Geoprocessing wiki!**
This Wiki is intended to provide a quick reference for getting into geoprocessing in python. This repository and Wiki provide examples on how various python data processing was done for the [Arizona Tri-University Recharge and Water Reliability Project](https://ccass.arizona.edu/arizona-tri-university-recharge-and-water-reliability-project) (ATUR)

#  Workflow and Data Storage tools and Applications
### 1. [Github](https://github.com/)
Github is a web-based platform used for version control and collaborative software development. It primarily hosts repositories for storing and managing code, making it easier for developers to work together on projects.



**Key features of Github include:**
- **Repositories:** Storage spaces for projects where files, documentation, and code are kept. Repositories can be public or private.

- **Version Control:** Uses Git, a distributed version control system, to track changes to code, allowing multiple developers to work on a project simultaneously without conflict.

- **Collaboration:** Facilitates collaboration through features like pull requests, which allow developers to propose changes to a codebase, and issue tracking for managing bugs and feature requests.

- **Branching and Merging:** Developers can create branches to work on features or fixes independently of the main codebase and then merge changes back when ready.

- **Continuous Integration/Continuous Deployment (CI/CD):** Integrates with various CI/CD tools to automate testing and deployment of code.

- **Documentation and Wikis:** Supports comprehensive project documentation and wikis for better project management and knowledge sharing.

- **Community and Social Features:** Users can follow other developers, star repositories to show appreciation, and fork repositories to create personal copies for experimentation.

### 2. Cyverse
### 3. Zotero

# Applications for Geoprocessing in Python
### 1. Jupyter Notebooks:
- An open-source web applicatioin for creating and sharing documents that contain live code, equations, visualizations, and narrative text.
- Widely used for data analysis and visualization, including geospatial data.

### 2. Google Colab:
- A free cloud service based on Juptyer Notebooks, offering free GPU and TPU acceleration.
- Allows easy sharing and collaboration on notebooks, and is well-suited for geospatial data processing and visualization in the cloud

# Useful Python Geoprocessing Libraries
**Core Geospatial Libraries**
### GDAL (Geospatial Data Abstraction Library)
- A low-level library for reading and writing raster and vector geospatial data formats
- supports a wide range of formats including GeoTIFF, SHP, KML, and more

### 1. Shapely:
- A library for manipulation and analysis of planar geometric objects.
- Provides functions for geometric operations like creating, analyzing, and manipulating shapes.

### 2. Fiona:
- A library for reading and writing vector data (e.g., shapefiles)
- Works with GDAL to provide a pythonic API for vector data operations

### 3. GeoPandas:
- An extension of Pandas that simplifies working with geospatial data 
- Supports handling, manipulation, and analysis of vector data with geometric operations.

### 4. Rasterio:
- A library for reading and writing geospatial raster data.
- Provides a pythonic interface for GDAL's raster functionality, making it easier to work with raster data

## Visualization Libraries

### 1.  Matplotlib and Basemap:
- Matplotlib is a general-purpose plotting library. Basemap is an extension of Matplotlib for plotting 2D data on maps
- Useful for creating static map visualizations

### 2. Folium:
- A library for creating interactive maps using leflet.js.
- Allows easy overlay of data on interactive web maps.

### 3. Plotly:
- An interactive graphing library that supports various types of plots, including maps
- Allows creation of interactive web-based visualizations

## Specialized Geospatial Libraries 

### 1. PyProj:
- A library for performing cartographic transformations and geodetic computations.
- Allows Conversion between different coordinate reference systems (CRS)

### 2. Cartopy:
- A library for cartographic projections and geospatial data visualizations 
- Built on Matplotlib and supports creating publication-quality maps

### 3. PySAL (Python Spatial Analysis Library):
- A Library for spatial data analysis.
- Provides tools for spatial econometrics, clustering, and regionalization.

## Machine Learning and Remote Sensing Libraryes

### 1. Scikit-learn:
- A machine learning library that provides simple and efficient tools for data mining and analysis
- often used in conjuction with geospatial data for predictive modeling

### 2. EarthPy:
- A library for working with spatial data and earth science.
- Simplifies Common tasks in remote sensing and spatial data analysis

### 3. Rasterio:
- Already mentioned Above, but specifically important for handling remote sensing raster data
 