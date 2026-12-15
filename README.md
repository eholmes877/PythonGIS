# PythonGIS
### Elisabeth Holmes
This is a repository for my Python code for my GIS Self-Study, this repository is built off of the lessons in Automating GIS Processes 2026 (https://autogis-site.readthedocs.io/en/latest/).

#### **Practice**
- *Lesson1*
  - `GeoPython1.ipynb` practices Python code based on Geo-Python 2026 lessons (https://geo-python-site.readthedocs.io/en/latest/index.html)
  - `GeoPython2.ipynb` practices coding based on Lesson 1 in Automating GIS Processes

- *Lesson2*
  - `GeoPython3.ipynb` practices coding based on Lesson 2 sections "Managing file paths" and "Vector Data I/O"
    - `europe_nuts_regions.geojson` is output from the code and is saved in the data folder
  - `GeoPython4.ipynb` practices coding based on Lesson 2 sections "Geopandas: an intoduction" and "Map projections"
    - Need to upload `paituli_30194634.zip` from the finland_topographic_database folder in the data folder in order for code to work. Just need the files in the 2022 folder
    - Need to upload `ne_110m_admin_0_countries.zip` from the world_countries folder from the data folder in order for the code to work.
   
- *Lesson3*
  - `GeoPython5.ipynb` practices coding based on Lesson 3 sections "Geocoding in geopandas" and "Point-in-polygon queries"
    - Need to upload `addresses.txt` from the helsinki_addresses folder from the data folder in order for the code to work.
    - `addresses.gpkg` is output from the code and saved in the data folder
  - `GeoPython6.ipynb` practices coding based on Lesson 3 sections "Intersect" and "Spatial join"
    - Need to upload `addresses.gpkg` which was created in `GeoPython5.ipynb` and is saved in the data folder
    - `addresses.gpkg` is output from the code with a new layer `addresses_with_population_data` and is saved in the data folder

- *Lesson4*
  - `GeoPython7.ipynb` practices coding based on Lesson 4 sections "Overlay analysis" and "Aggregating data"
  - `GeoPython8.ipynb` practices coding based on Lesson 4 sections "Simplifying geometries" and "Reclassifying data"

- *Lesson5*
  - `GeoPython9.ipynb` practices coding based on Lesson 5 section "Static maps"
  - `GeoPython10.ipynb` practices coding based on Lesson 5 section "Interactive maps"
    - Need to upload `addresses.gpkg` which was created in `GeoPython5.ipynb` and is saved in the data folder

- *Lesson6*
  - `GeoPython11.ipynb` practices coding based on Lesson 6 section "Retrieving data from OpenStreetMap"
  - `GeoPython12.ipynb` practices coding based on Lesson 6 section "Network analysis in Python"
    - `OSM_Kamppi.gpkg` is output from the code and is saved in the data folder
  
- *Lesson7*
  - `GeoPython13.ipynb` practices coding based on Lesson 7 section "Exploring raster data in Python"
    - Need to upload `sentinel_Nuuksio_small.tif` from the data folder in order for the code to work
  - `GeoPython14.ipynb` practices coding based on Lesson 7 section "Processing and Analysis of Raster Data"

#### **Exercises**
- *Lesson1*
  - `Exercise-1-problem-1-1.ipynb` and `Exercise-1-problem-3-4.ipynb` gives the layout for Exercise 1
  - `AutoProcessGIS_Exercise1.ipynb` works through Exercise 1 from Lesson 1
    - Need to upload `travel_times_2015_helsinki.txt` from the data folder in order for code to work

- *Lesson2*
  - `Exercise-2-problem-1.ipynb`, `Exercise-2-problem-2.ipynb, and `Exercise-2-problem-3.ipynb` gives the layout for Exercise 2
  - `AutoProcessGIS_Exercise2.ipynb` works through Exercise 2 from Lesson 2
    - Need to upload `some_posts.csv` from the data folder in order for code to work
    - `mysterious-polygon.gpkg` is output from the code and is saved in the data folder
    - `kruger_points.shp` is output from the code and is saved in the data folder
    - `movements.shp` is output from the code and is saved in the data folder
   
- *Lesson3*
  - `Exercise-3-Problem-1.ipynb`, `Exercise-3-Problem-2.ipynb`, and `Exercise-3-Problem-3.ipynb` gives the layout for Exercise 3
  - `AutoProcessGIS_Exercise3.ipynb` works through Exercise 3 from Lesson 3
    - Prepared `shopping_centres.txt` to be used in the code, it is saved in the data folder
    - `shopping_centres.gpkg` is output from the code and is saved in the data folder, so that it can be uploaded and used later in the Exercise
    - `shopping_centres.gpkg` is output with a new layer `buffers` and is saved in the data folder, so that it can be uploaded and used later in the Exercise

- *Lesson4*
  - `Exercise-4-problem-1.ipynb` and `Exercise-4-problem-2.ipynb` gives the layout for Exercise 4
  - `AutoProcessGIS_Exercise4.ipynb` works through Exercise 4 from Lesson 4
    - Need to upload `YKR_grid_EPSG3067.gpkg` from the data folder in order for code to work
    - Need to upload the seven `travel_times_to_[XXXXX]_[Shopping_Centre].txt` files from the data folder in order for the code to work
    - `shopping_centre_accessibility.png` is output from the code and is saved in the data folder
    - `dominance_areas.png` is output from the code and is saved in the data folder
    - `dominance_area_pt.png` is output from the code and is saved in the data folder

- *Lesson5*
  - `Exercise-5-problem-1.ipynb` and `Exercise-5-problem-2.ipynb` gives the layout for Exercise 5
  - `AutoProcessGIS_Exercise5.mp4` is added as a video scroll through the codebook, in case `AutoProcessGIS_Exercise5.ipynb` does not load, because it does not appear that it is loading correctly in the GitHub
  - `AutoProcessGIS_Exercise5.ipynb` works through Exercise 5 from Lesson 5
    - Need to upload `EuroGDP.csv` from the data folder in order for the code to work
    - `european_gdp_2025.png is output from the code and is saved in the data folder
    - Need to upload `YKR_grid_EPSG3067.gpkg` from the data folder in order for code to work
    - Need to upload the seven `travel_times_to_[XXXXX]_[Shopping_Centre].txt` files from the data folder in order for the code to work
    - `shopping_travel_distance_map.html` is output from the code and is saved in the data folder

- *Lesson7*
  - `Exercise-6-problem-1.ipynb` and `Exercise-6-problem-2.ipynb` gives the layout for Exercise 6
  - `AutoProcessGIS_Exercise6.ipynb` works through Exercise 6 from Lesson 7
    - Need to upload `tday_2023.tif` from the data folder in order for the code to work
    - Need to upload `sentinel2_Nuuksio_small.tif` in order for the code to work, this can be found in `sentinel2_Nuuksio_small.zip` in the data folder
    - `NDVI.tif` is output from the code and is saved in the data folder
