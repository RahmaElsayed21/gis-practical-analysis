# GIS Practical Analysis with GeoPandas

Reading, plotting and checking coordinate systems for vector geospatial data in three formats: shapefile, KML and GeoJSON.

## What the notebook does

1. Reads a shapefile of communes (`Communes_MGP`) with `geopandas.read_file` and plots it.
2. Enables the LIBKML driver in Fiona, which is off by default, then reads the same communes as a `.kml` file and plots it.
3. Reads a GeoJSON of districts (`districtes.geojson`) and plots it.
4. Reads a second KML (`Week1_GIS.kml`) with country outlines, plots it and prints one polygon's coordinates.

## What it shows

- The KML files come in **EPSG:4326** (WGS 84, longitude and latitude in degrees).
- The shapefile comes in **IGNF:LAMB93** (RGF93 Lambert 93, a projected CRS in metres, used for France).
- Because the two are in different coordinate systems, they cannot be overlaid as they are. One has to be reprojected to the other's CRS first.
- The country KML holds simple polygons for Egypt and Tunisia. The Egypt polygon's first vertex, for example, is around longitude 25.08 and latitude 31.82.
- Reading KML in GeoPandas needs `fiona.drvsupport.supported_drivers['LIBKML'] = 'rw'` before `read_file`, otherwise the driver is not available.

## Data

The notebook reads its files from a mounted Google Drive folder in Colab, so the data is not included in this repository. The files are `Communes_MGP` (shapefile), `Communes_MGP.kml`, `districtes.geojson` and `Week1_GIS.kml`. To run it, put them in the same folder as the notebook and change the four paths.

## Tools

Python, GeoPandas, Fiona, Matplotlib.

## How to run

```
pip install geopandas fiona matplotlib
```

Adjust the four `read_file` paths to point at your own copies, then open `gis_practical_analysis.ipynb` and run all cells.
