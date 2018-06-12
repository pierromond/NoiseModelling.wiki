# 1. Introduction

In this tutorial, we will create multi-source sound maps from the framework described in Aumond et al., 2017.
The sound maps are built on the open-source GIS software [OrbisGis](http://orbisgis.org), based on the free databases Open Street Map and Geofabrik.

In the given example, the sources of interest are fountains, human voices, bird songs and road traffic. However, if necessary the modelling can be extended to any other source of interest.  
>**Contact: pierre.aumond@ifsttar.fr**

_Please, feel free to inform me if there are any errors left in this version of the code. I rewrote it after the article to have a Wiki formatting, some errors may have happened.Soon, I'll check that code again._

# 2. Table of contents
<!-- TOC -->

- [1. Introduction](#1-introduction)
- [2. Table of contents](#2-table-of-contents)
- [3. STEP 0 - Prepare data](#3-step-0---prepare-data)
    - [3.1. Import geographic database from geofabrik](#31-import-geographic-database-from-geofabrik)
    - [3.2. Import to OrbisGis and fence the data](#32-import-to-orbisgis-and-fence-the-data)
    - [3.3. Transform to Lambert 93 coordinate system](#33-transform-to-lambert-93-coordinate-system)
- [4. STEP 1 - Spatial distribution of the potential sound source of interest](#4-step-1---spatial-distribution-of-the-potential-sound-source-of-interest)
    - [4.1. Fountains](#41-fountains)
    - [4.2. Pedestrians](#42-pedestrians)
        - [4.2.1. a) Define "walkable" areas](#421-a-define-walkable-areas)
        - [4.2.2. b) Set pedestrian density](#422-b-set-pedestrian-density)
        - [4.2.3. c) Locate pedestrians point sources](#423-c-locate-pedestrians-point-sources)
    - [4.3. BIRDS](#43-birds)
        - [4.3.1. a) Define "Birds areas"](#431-a-define-birds-areas)
        - [4.3.2. b) Locate birds point sources](#432-b-locate-birds-point-sources)
    - [4.4. ROAD TRAFFIC](#44-road-traffic)
        - [4.4.1. a) Locate car point sources](#441-a-locate-car-point-sources)
- [5. STEP 2 - Calculation of the sound propagation matrix](#5-step-2---calculation-of-the-sound-propagation-matrix)
    - [5.1. Receivers table](#51-receivers-table)
    - [5.2. Sources table (100dB)](#52-sources-table-100db)
    - [5.3. Sound propagation matrix calculation](#53-sound-propagation-matrix-calculation)
- [6. STEP 3 - Stochastic activation of the sound sources for n iterations of the noise map](#6-step-3---stochastic-activation-of-the-sound-sources-for-n-iterations-of-the-noise-map)
    - [6.1. Sound power emission](#61-sound-power-emission)
- [7. STEP 4 - Calculation of original sound indicators](#7-step-4---calculation-of-original-sound-indicators)
    - [7.1 Prepare stochastic process](#71-prepare-stochastic-process)
    - [7.2 Instantaneous sound maps](#72-instantaneous-sound-maps)
    - [7.3 Median sound level sound maps](#73-median-sound-level-sound-maps)
    - [7.4 Spectral emergence sound maps](#74-spectral-emergence-sound-maps)

<!-- /TOC -->

# 3. STEP 0 - Prepare data
## 3.1. Import geographic database from geofabrik
* Import geofabrik database shapefiles from [http://download.geofabrik.de/europe/france/pays-de-la-loire-latest-free.shp.zip](http://download.geofabrik.de/europe/france/pays-de-la-loire-latest-free.shp.zip)
* Info on database can be found on [http://download.geofabrik.de/osm-data-in-gis-formats-free.pdf](http://download.geofabrik.de/osm-data-in-gis-formats-free.pdf)
## 3.2. Import to OrbisGis and fence the data 
* Add geofabrik database folder (gis.osm.*.shp) in OrbisGis Geocatalogue v.>5.1 (don't forget to only select *.shp to import)
* Import the data and extract information only on the study area (you can download fence.shp on [http://...](http://...) or draw it)
``` sql
-- Approximative duration : 2 mn
-- Note : in the examples from this tutorial, the sql requests should be pasted and launched in the OrbisGis sql window
drop table buildings_geof if exists;
create table Buildings_geof as select g.* from "GIS.OSM_BUILDINGS_A_FREE_1" g, FENCE f where g.the_geom  && f.the_geom;

drop table landuse_geof if exists;
create table landuse_geof as select g.* from "GIS.OSM_LANDUSE_A_FREE_1" g, FENCE f where g.the_geom  && f.the_geom;

drop table natural_A_geof if exists;
create table natural_A_geof as select g.* from "GIS.OSM_NATURAL_A_FREE_1" g, FENCE f where g.the_geom  && f.the_geom;

drop table natural_FREE_geof if exists;
create table natural_FREE_geof as select g.* from "GIS.OSM_NATURAL_FREE_1" g, FENCE f where g.the_geom  && f.the_geom;

drop table PLACE_A if exists;
create table PLACE_A as select g.* from "GIS.OSM_PLACES_A_FREE_1" g, FENCE f where g.the_geom  && f.the_geom;

drop table PLACE if exists;
create table PLACE as select g.* from "GIS.OSM_PLACES_FREE_1" g, FENCE f where g.the_geom  && f.the_geom;

drop table POFW_A if exists;
create table POFW_A as select g.* from "GIS.OSM_POFW_A_FREE_1" g, FENCE f where g.the_geom  && f.the_geom;

drop table POFW if exists;
create table POFW as select g.* from "GIS.OSM_POFW_FREE_1" g, FENCE f where g.the_geom  && f.the_geom;

drop table POIS_A if exists;
create table POIS_A as select g.* from "GIS.OSM_POIS_A_FREE_1" g, FENCE f where g.the_geom  && f.the_geom;

drop table POIS if exists;
create table POIS as select g.* from "GIS.OSM_POIS_FREE_1" g, FENCE f where g.the_geom  && f.the_geom;

drop table RAILWAYS if exists;
create table RAILWAYS as select g.* from "GIS.OSM_RAILWAYS_FREE_1" g, FENCE f where g.the_geom  && f.the_geom;

drop table ROADS if exists;
create table ROADS as select g.* from "GIS.OSM_ROADS_FREE_1" g, FENCE f where g.the_geom  && f.the_geom;

drop table TRAFFIC_A if exists;
create table TRAFFIC_A as select g.* from "GIS.OSM_TRAFFIC_A_FREE_1" g, FENCE f where g.the_geom  && f.the_geom;

drop table TRAFFIC if exists;
create table TRAFFIC as select g.* from "GIS.OSM_TRAFFIC_FREE_1" g, FENCE f where g.the_geom  && f.the_geom;

drop table Transport_A if exists;
create table Transport_A as select g.* from "GIS.OSM_TRANSPORT_A_FREE_1" g, FENCE f where g.the_geom  && f.the_geom;

drop table Transport if exists;
create table Transport as select g.* from "GIS.OSM_TRANSPORT_FREE_1" g, FENCE f where g.the_geom  && f.the_geom;

drop table water_a if exists;
create table water_a as select g.* from "GIS.OSM_WATER_A_FREE_1" g, FENCE f where g.the_geom  && f.the_geom;

drop table water_ways if exists;
create table water_ways as select g.* from "GIS.OSM_WATERWAYS_FREE_1" g, FENCE f where g.the_geom  && f.the_geom;

drop table if exists "GIS.OSM_BUILDINGS_A_FREE_1","GIS.OSM_LANDUSE_A_FREE_1","GIS.OSM_NATURAL_A_FREE_1","GIS.OSM_NATURAL_FREE_1","GIS.OSM_PLACES_A_FREE_1","GIS.OSM_PLACES_FREE_1","GIS.OSM_POFW_A_FREE_1","GIS.OSM_POFW_FREE_1","GIS.OSM_POIS_A_FREE_1","GIS.OSM_POIS_FREE_1","GIS.OSM_RAILWAYS_FREE_1","GIS.OSM_ROADS_FREE_1", "GIS.OSM_TRAFFIC_A_FREE_1","GIS.OSM_TRAFFIC_FREE_1","GIS.OSM_TRANSPORT_A_FREE_1","GIS.OSM_TRANSPORT_FREE_1","GIS.OSM_WATER_A_FREE_1","GIS.OSM_WATERWAYS_FREE_1";
```
## 3.3. Transform to Lambert 93 coordinate system
* Transform from WGS84 (4326) to Lambert93 (2154)
``` sql
-- Approximative duration : 5s
drop table NATURAL_A_NS if exists;
Create table NATURAL_A_NS as select ST_TRANSFORM(ST_SETSRID(THE_GEOM, 4326), 2154) the_geom, OSM_ID, CODE, FCLASS, NAME from "NATURAL_A_GEOF";

drop table NATURAL_NS if exists;
Create table NATURAL_NS as select ST_TRANSFORM(ST_SETSRID(THE_GEOM, 4326), 2154) the_geom, PK, CODE, FCLASS, NAME, OSM_ID from "NATURAL_FREE_GEOF";

drop table TRAFFIC_NS if exists;
Create table TRAFFIC_NS as select ST_TRANSFORM(ST_SETSRID(THE_GEOM, 4326), 2154) the_geom, PK, CODE, FCLASS, NAME, OSM_ID from TRAFFIC ;

drop table TRAFFIC_A_NS if exists;
Create table TRAFFIC_A_NS as select ST_TRANSFORM(ST_SETSRID(THE_GEOM, 4326), 2154) the_geom, PK, CODE, FCLASS, NAME from TRAFFIC_A ;

drop table PLACES_NS if exists;
Create table PLACES_NS as select ST_TRANSFORM(ST_SETSRID(THE_GEOM, 4326), 2154) the_geom, PK, CODE, FCLASS, NAME, POPULATION, OSM_ID from PLACE ;

drop table POFW_NS if exists;
Create table POFW_NS as select ST_TRANSFORM(ST_SETSRID(THE_GEOM, 4326), 2154) the_geom, PK, CODE, FCLASS, NAME, OSM_ID from POFW ;

drop table POFW_A_NS if exists;
Create table POFW_A_NS as select ST_TRANSFORM(ST_SETSRID(THE_GEOM, 4326), 2154) the_geom, PK, CODE, FCLASS, NAME, OSM_ID from POFW_A ;

drop table POIS_NS if exists;
Create table POIS_NS as select ST_TRANSFORM(ST_SETSRID(THE_GEOM, 4326), 2154) the_geom, PK, CODE, FCLASS, NAME, OSM_ID from POIS ;

drop table POIS_A_NS if exists;
Create table POIS_A_NS as select ST_TRANSFORM(ST_SETSRID(THE_GEOM, 4326), 2154) the_geom, PK, CODE, FCLASS, NAME, OSM_ID from POIS_A ;

drop table TRANSPORT_NS if exists;
Create table TRANSPORT_NS as select ST_TRANSFORM(ST_SETSRID(THE_GEOM, 4326), 2154) the_geom, PK, CODE, FCLASS, NAME, OSM_ID from TRANSPORT ;

drop table TRANSPORT_A_NS if exists;
Create table TRANSPORT_A_NS as select ST_TRANSFORM(ST_SETSRID(THE_GEOM, 4326), 2154) the_geom, PK, CODE, FCLASS, NAME, OSM_ID from TRANSPORT_A ;

drop table WATER_A_NS if exists;
Create table WATER_A_NS as select ST_TRANSFORM(ST_SETSRID(THE_GEOM, 4326), 2154) the_geom, PK, CODE, FCLASS, NAME, OSM_ID from WATER_A ;

drop table ROADS_S if exists;
create table ROADS_S as select ST_UNION(the_geom) the_geom, PK, OSM_ID, CODE, FCLASS, NAME, REF, ONEWAY, MAXSPEED, LAYER, BRIDGE, TUNNEL from roads;

drop table ROADS_NS if exists;
Create table ROADS_NS as select ST_TRANSFORM(ST_SETSRID(THE_GEOM, 4326), 2154) the_geom, PK, OSM_ID, CODE, FCLASS, NAME, REF, ONEWAY, MAXSPEED, LAYER, BRIDGE, TUNNEL from ROADS_S ;

drop table WATERWAYS_S if exists;
Create table WATERWAYS_S as select ST_UNION(the_geom) the_geom, PK, CODE, FCLASS, NAME from WATER_WAYS ;

drop table WATERWAYS_NS if exists;
Create table WATERWAYS_NS as select ST_TRANSFORM(ST_SETSRID(THE_GEOM, 4326), 2154) the_geom, PK, CODE, FCLASS, NAME from WATERWAYS_S ;

drop table RAILWAYS_S if exists;
Create table RAILWAYS_S as select ST_UNION(the_geom) the_geom, PK, CODE, FCLASS, NAME from RAILWAYS ;

drop table RAILWAYS_NS if exists;
Create table RAILWAYS_NS as select ST_TRANSFORM(ST_SETSRID(THE_GEOM, 4326), 2154) the_geom, PK, CODE, FCLASS, NAME from RAILWAYS_S ;

-- 10 meter height
drop table BUILDINGS_NS if exists;
Create table BUILDINGS_NS as select ST_TRANSFORM(ST_SETSRID(THE_GEOM, 4326), 2154) the_geom, PK, CODE, FCLASS, NAME, OSM_ID, 10 height from BUILDINGS_GEOF ;

drop table LANDUSE_NS if exists;
Create table LANDUSE_NS as select ST_TRANSFORM(ST_SETSRID(THE_GEOM, 4326), 2154) the_geom, PK, CODE, FCLASS, NAME, OSM_ID from LANDUSE_GEOF ;

drop table FENCE_NS if exists;
Create table FENCE_NS as select ST_TRANSFORM(ST_SETSRID(THE_GEOM, 4326), 2154) the_geom from FENCE;

drop table if exists NATURAL_FREE_GEOF,NATURAL_A_GEOF,LANDUSE_GEOF,BUILDINGS_GEOF,TRAFFIC,TRAFFIC_A,PLACE,POFW,POFW_A,POIS,POIS_A,TRANSPORT,TRANSPORT_A,WATER_A,ROADS,ROADS_S,WATER_WAYS,WATERWAYS_S,RAILWAYS,RAILWAYS_S if exists;

```
 
# 4. STEP 1 - Spatial distribution of the potential sound source of interest
In STEP 1 we define the spatial repartition of the potential sound sources (humans, birds, cars, etc.).
## 4.1. Fountains
* Choose every fountain in OSM database except wallace fountain.
``` sql
-- Approximative duration : < 5s
drop table fountains if exists;
create table fountains as select * from POIS_NS where FCLASS = 'fountain' and NAME <> 'Fontaine Wallace';
```
## 4.2. Pedestrians
### 4.2.1. a) Define "walkable" areas
* Create pedestrian walkways defined as 
> pedestrian walkways with a 10m buffer 
``` sql
-- Approximative duration : < 5s
drop table pedestrian_walkways if exists;
create table pedestrian_walkways as select ST_UNION(ST_ACCUM((ST_BUFFER(the_geom, 5)))) the_geom from ROADS_NS
where FCLASS = 'pedestrian' 
or FCLASS = 'path'
  or FCLASS =   'footway'
  or FCLASS =  'crossing'
  or FCLASS =  'steps';
```
* Create sidewalks defined as 
> road with large buffer (roads) + road with smaller buffer (sidewalks) - roads large buffer (roads)
``` sql
-- Approximative duration : < 5s
drop table Roads_large if exists;
create table Roads_large(the_geom geometry, wb float, FCLASS TEXT, PK float) as select the_geom,
CASEWHEN(FCLASS='primary', 7,
CASEWHEN(FCLASS='primary_link', 7,
CASEWHEN(FCLASS='secondary',3,
CASEWHEN(FCLASS='secondary_link',3,
CASEWHEN(FCLASS='tertiary',1.75,
CASEWHEN(FCLASS='tertiary_link',1.75,
CASEWHEN(FCLASS='motorway',7,
CASEWHEN(FCLASS='motorway_link',7,
CASEWHEN(FCLASS='trunk',7,
CASEWHEN(FCLASS='trunk_link',7,
CASEWHEN(FCLASS='service',1.75,
CASEWHEN(FCLASS='cycleway',1.75,
CASEWHEN(FCLASS='living_street',1.75,
CASEWHEN(FCLASS='residential',3.5,
CASEWHEN(FCLASS='bus_guideway',1.75,
CASEWHEN(FCLASS='escape',1.75,
CASEWHEN(FCLASS='raceway',3.5,
CASEWHEN(FCLASS='road',1.75,
CASEWHEN(FCLASS='unclassified',3,0))))))))))))))))))), FCLASS, PK FROM ROADS_NS;

drop table Roads if exists;
create table Roads(the_geom geometry) as select ST_UNION(ST_ACCUM(ST_BUFFER(the_geom, wb))) FROM Roads_large;

drop table Roads_small if exists;
create table Roads_small(the_geom geometry, lt float, FCLASS TEXT, PK float) as select the_geom,
CASEWHEN(FCLASS='primary', 3,
CASEWHEN(FCLASS='primary_link', 3,
CASEWHEN(FCLASS='secondary',3,
CASEWHEN(FCLASS='secondary_link',3,
CASEWHEN(FCLASS='tertiary',2,
CASEWHEN(FCLASS='tertiary_link',2,
CASEWHEN(FCLASS='motorway',3,
CASEWHEN(FCLASS='motorway_link',3,
CASEWHEN(FCLASS='trunk',3,
CASEWHEN(FCLASS='trunk_link',3,
CASEWHEN(FCLASS='service',2,
CASEWHEN(FCLASS='cycleway',2,
CASEWHEN(FCLASS='living_street',1,
CASEWHEN(FCLASS='residential',2.5,
CASEWHEN(FCLASS='bus_guideway',2,
CASEWHEN(FCLASS='escape',1.5,
CASEWHEN(FCLASS='raceway',1.5,
CASEWHEN(FCLASS='road',1.5,
CASEWHEN(FCLASS='unclassified',1.5,0))))))))))))))))))), FCLASS, PK FROM ROADS_NS;

drop table sidewalks_roads if exists;
create table sidewalks_roads(the_geom geometry) as select ST_UNION(ST_ACCUM(ST_BUFFER(a.the_geom, a.wb+b.lt))) FROM roads_large a, roads_small b where a.PK=b.PK;

drop table sidewalks if exists;
create table sidewalks as select ST_DIFFERENCE(st_union(st_accum(b.the_geom)), st_union(st_accum(a.the_geom))) the_geom from roads a, sidewalks_roads b;
```
* Create walkable areas defined as 
> walkable areas = Sidewalks + pedestrian paths + Public square + parks – parkings - waterways – buildings
``` sql
-- Approximative duration : 1 mn
drop table parks if exists;
create table parks as select * from POIS_A_NS where FCLASS = 'park';

drop table sidewalks_walkways if exists;
create table sidewalks_walkways as select * from pedestrian_walkways union select * from sidewalks ;

drop table PARKINGS if exists;
create table PARKINGS as select ST_UNION(ST_ACCUM(the_geom)) the_geom from TRAFFIC_A_NS where FCLASS <> 'parking_underground';

drop table roads_GROUP_BY_NAME if exists;
create table roads_GROUP_BY_NAME as select name, st_union(st_accum(the_geom)) the_geom from ROADS_NS group by name;

drop table PLACES_BEF if exists;
create table PLACES_BEF as select name, st_polygonize(the_geom) the_geom from roads_GROUP_BY_NAME where name<>'';

drop table PLACES if exists;
create table PLACES as select name, the_geom from PLACES_BEF where ST_GeometryType(the_geom)<>'null';

drop table sidewalks_walkways_places if exists;
create table sidewalks_walkways_places as select the_geom from sidewalks_walkways union select the_geom from PLACES;

drop table DIFFERENCE_1 if exists;
create table DIFFERENCE_1 as select ST_DIFFERENCE(st_union(st_accum(b.the_geom)), st_union(st_accum(a.the_geom))) the_geom from sidewalks_walkways_places b, WATER_A_NS a;

drop table DIFFERENCE_2 if exists;
create table DIFFERENCE_2 as select ST_DIFFERENCE(b.the_geom, st_union(st_accum(a.the_geom))) the_geom from buildings_ns a, DIFFERENCE_1 b;

drop table DIFFERENCE_3 if exists;
create table DIFFERENCE_3 as select ST_DIFFERENCE(st_union(st_accum(b.the_geom)), st_union(st_accum(a.the_geom))) the_geom from PARKINGS a, DIFFERENCE_2 b;

drop table if exists ZPB_explode;
create table ZPB_explode as SELECT * FROM ST_Explode('DIFFERENCE_3');

drop table ZPB_zone if exists;
create table ZPB_zone as select g.* from ZPB_explode g, FENCE_NS f where g.the_geom  && f.the_geom;
```

### 4.2.2. b) Set pedestrian density
* Create density grid maps for shops, restaurants, tramway
* Grid resolution 30mx30m (see Equation 3 from Aumond et al., 2017)
* Use of multilinear regression computed on open data Montreal database

```sql
-- Approximative duration : 5 mn
set @widegc=30;

drop table grid if exists;
create table grid as select * from st_makegridpoints('BUILDINGS_NS', @widegc,@widegc);

drop table gridpoints if exists;
create table gridpoints as select * from st_makegrid('BUILDINGS_NS', @widegc,@widegc);

drop table grid2geom if exists;
create table grid2geom as select b.the_geom the_geom, a.the_geom the_geom2, a.ID from gridpoints a, grid b where a.id=b.id;

ALTER TABLE grid ALTER COLUMN id SET NOT NULL;
ALTER TABLE grid ADD PRIMARY KEY (id) ;
ALTER TABLE gridpoints ALTER COLUMN id SET NOT NULL;
ALTER TABLE gridpoints ADD PRIMARY KEY (id) ;


----KERNEL Shops 450 meters
drop table Shops if exists;
create table Shops as select the_geom, PK, CODE, FCLASS, NAME from POIS_NS where FCLASS = 'clothes' or FCLASS ='beauty_shop' or FCLASS ='beverages' or FCLASS = 'bookshop' or FCLASS = 'greengrocer' or FCLASS = 'florist' or FCLASS = 'mobile_phone_shop' or FCLASS = 'attraction' or FCLASS ='furniture_shop' or FCLASS='gift_shop' or FCLASS ='jeweller' or FCLASS ='shoe_shop';

DROP TABLE IF EXISTS dist_shops_grid;
CREATE TABLE dist_shops_grid AS SELECT st_distance(a.the_geom, b.the_geom) distance, a.* from grid2geom a, Shops b where st_distance(a.the_geom, b.the_geom) < 450;

DROP TABLE IF EXISTS shops_grid_kernel;
CREATE TABLE shops_grid_kernel AS SELECT ID, the_geom2, 
CASE WHEN distance<450 THEN 
  ((15./16.)*(1/450.)*((1-(distance*distance)/(450*450))*(1-(distance*distance)/(450*450)))) 
  ELSE 0.0*distance 
  END kernel_450 
from dist_shops_grid ;
     
drop table if exists shops_density;
create table shops_density as select the_geom2,(sum(kernel_450)) density_shop450, id from shops_grid_kernel group by id;


----KERNEL restaurants 500 meters
drop table Restaurants if exists;
create table Restaurants as select the_geom, PK, CODE, FCLASS, NAME from POIS_NS where FCLASS = 'restaurant' or FCLASS = 'fastfood' or Fclass = 'food_court' or Fclass = 'cafe'or Fclass = 'pub';

DROP TABLE IF EXISTS dist_restaurants_grid;
CREATE TABLE dist_restaurants_grid AS SELECT st_distance(a.the_geom, b.the_geom) distance, a.* from grid2geom a, restaurants b where st_distance(a.the_geom, b.the_geom) < 500;

DROP TABLE IF EXISTS restaurants_grid_kernel;
CREATE TABLE restaurants_grid_kernel AS SELECT ID, the_geom2, 
CASE WHEN distance<500 THEN 
  ((15./16.)*(1/500.)*((1-(distance*distance)/(500*500))*(1-(distance*distance)/(500*500)))) 
  ELSE 0.0*distance 
  END kernel_500 
from dist_restaurants_grid;
     
drop table if exists restaurants_density;
create table restaurants_density as select the_geom2,(sum(kernel_500)) density_restaurants500, id from restaurants_grid_kernel group by id;

----KERNEL Tramway stations (for Nantes, metro stations in others cities) 1000 m

drop table Tramway if exists;
create table Tramway as select * from transport_ns where FCLASS = 'tram_stop' or FCLASS = 'railway_station';

DROP TABLE IF EXISTS dist_tramway_grid;
CREATE TABLE dist_tramway_grid AS SELECT st_distance(a.the_geom, b.the_geom) distance, a.* from grid2geom a, tramway b where st_distance(a.the_geom, b.the_geom) < 1000;

DROP TABLE IF EXISTS tramway_grid_kernel;
CREATE TABLE tramway_grid_kernel AS SELECT ID, the_geom2, 
CASE WHEN distance<1000 THEN 
((15./16.)*(1/1000.)*((1-(distance*distance)/(1000*1000))*(1-(distance*distance)/(1000*1000)))) ELSE 0.0*distance 
    END kernel_1000 from dist_tramway_grid ;

drop table if exists tramway_density;
create table tramway_density as select the_geom2,(sum(kernel_1000)) density_tramway1000, id from tramway_grid_kernel group by id;


-- SIMUL pedestrian DENSITY
ALTER TABLE tramway_density ALTER COLUMN id SET NOT NULL;
ALTER TABLE tramway_density ADD PRIMARY KEY (id) ;
ALTER TABLE restaurants_density ALTER COLUMN id SET NOT NULL;
ALTER TABLE restaurants_density ADD PRIMARY KEY (id) ;
ALTER TABLE shops_density ALTER COLUMN id SET NOT NULL;
ALTER TABLE shops_density ADD PRIMARY KEY (id) ;

drop table Q_ped if exists;
create table Q_ped as select  s.id, s.the_geom2, 5593*s.density_shop450+3042*r.dENSITY_restaurants500+36922*t.DENSITY_tramway1000 Qped from shops_density s,restaurants_density r,tramway_density t where t.id=s.id and s.id=r.id ;

CREATE SPATIAL INDEX ON Q_ped(the_geom2);
CREATE SPATIAL INDEX ON ZPB_zone(the_geom);

drop table if exists grid_pedestrian;
create table grid_pedestrian as select a.id id, a.Qped Qped, st_intersection(a.the_geom2, b.the_geom) Si,  b.the_geom the_geom  from Q_ped a, ZPB_zone b where a.the_geom2 && b.the_geom ;
```
### 4.2.3. c) Locate pedestrians point sources
* Total number of pedestrians per areas
```sql
-- Approximate duration : 10s
drop table if exists grid_pedestrian_before;
create table grid_pedestrian_before(ID int AUTO_INCREMENT PRIMARY KEY, Tp float, SSi float, Nped float, id_c int, the_geom geometry) as select NULL, avg(g.Qped), sum(st_area(g.SI)), 30*30*avg(g.Qped)/(20*1.25*3600), g.id, s.the_geom2 from grid_pedestrian g, Q_ped s where ST_IsEmpty(g.SI)='False' and s.ID=g.ID group by g.id;

drop table if exists pedestrian_after;
create table pedestrian_after(ID int AUTO_INCREMENT PRIMARY KEY, the_geom geometry,  nb_pedestrians float) as select NULL, g.si, (gb.Nped*st_area(g.si)/SSi)  from grid_pedestrian_before gb, grid_pedestrian g where gb.id_c=g.id AND ST_IsEmpty(g.si)='False' AND round(gb.Nped*st_area(g.si)/SSi)>0;
```
* Locate pedestrians semi-randomly thanks to tesselate
```sql
-- NEED ORBISGIS >5.1.0 
-- Approximative duration : 30s 
drop table if exists tessel_table; 
create table tessel_table as select ID, st_tomultiline(st_voronoi(st_tessellate(st_densify(st_precisionreducer(the_geom,5),5)), 1)) the_geom,nb_pedestrians  from pedestrian_after;

drop table if exists interior_tessel; 
create table interior_tessel as select tessel_table.ID, tessel_table.the_geom, tessel_table.nb_pedestrians from st_explode('TESSEL_TABLE') as tessel_table,pedestrian_after where tessel_table.ID = pedestrian_after.ID and st_contains(pedestrian_after.the_geom, tessel_table.the_geom);
--

drop table if exists pedestrians; 
create table pedestrians as select ID, st_tomultipoint(st_densify(st_accum(the_geom), st_length(st_accum(the_geom)) / NB_pedestrianS)) the_geom, nb_pedestrians nb_pedestrians, COUNT(ID) count_id from interior_tessel group by ID;

drop table if exists pedestrians_expl; 
create table pedestrians_expl as select * from st_explode('pedestrians');

drop table pedestrians_expl_al if exists;
create table pedestrians_expl_al as select *, rand()*100 al from pedestrians_expl order by id, al;

SET @currcount = NULL;
SET @currvalue = NULL;

DROP TABLE pedestrians_expl_f IF EXISTS;
create table pedestrians_expl_f as SELECT
   f.explod_id explod_id,
   f.id,
   f.al,
   f.count_id,
   f.the_geom the_geom,
   f.nb_pedestrians nb_pedestrians,
   CASE WHEN @currvalue=f.id THEN
       SET(@currcount, @currcount+1) ELSE
       SET(@currcount, 1)  
   END as rank,
   SET(@currvalue, f.id) AS whatever
FROM pedestrians_expl_al f;

DROP TABLE Crowd_select_f IF EXISTS; 
create table Crowd_select_f as SELECT
CASE
WHEN (f.nb_pedestrians>=1. and f.rank<=f.nb_pedestrians) THEN  f.the_geom  
WHEN (f.nb_pedestrians<1. and f.al<=(f.nb_pedestrians/f.count_id)*100 ) THEN  f.the_geom
      END as the_geom
  FROM pedestrians_expl_f f;
  
DROP TABLE Crowd IF EXISTS; 
create table Crowd as SELECT * from Crowd_select_f where the_geom is not null;
```
  
## 4.3. BIRDS
### 4.3.1. a) Define "Birds areas"
* Extract spatial unities between large roads usefull to get house gardens.
```sql
-- Approximative duration : 5s
DROP TABLE IF EXISTS grid;
CREATE TABLE grid AS SELECT * FROM st_makegrid('ROADS_NS',100, 100);

CREATE SPATIAL INDEX ON grid(the_geom);

-- Create polygon in cells from cutting roads
DROP TABLE IF EXISTS polygons_cell;
CREATE TABLE polygons_cell(the_geom geometry, index_i int, index_j int, id int) 
  AS (SELECT ST_POLYGONIZE(ST_UNION(ST_collectionextract(ST_INTERSECTION(ST_ACCUM(a.the_geom), b.the_geom),2), ST_EXTERIORRING(ST_GEOMETRYN(b.the_geom,1)))) as the_geom, b.ID_COL, b.ID_ROW, b.ID 
FROM roads_NS a, grid b 
  WHERE a.the_geom && b.the_geom GROUP BY b.the_geom);
CREATE INDEX ON polygons_cell(id);
CREATE INDEX ON grid(id);
DROP TABLE IF EXISTS explode_polygons_cell;

CREATE INDEX ON polygons_cell(id);
CREATE INDEX ON grid(id);
DROP TABLE IF EXISTS explode_polygons_cell;

-- Explode multi-polygons cell into simple polygon
CREATE TABLE explode_polygons_cell(gid serial, THE_GEOM POLYGON, INDEX_I int,INDEX_J int) 
  AS (SELECT null, the_geom, index_i, index_j FROM ST_EXPLODE('polygons_cell')) 
UNION ALL (SELECT null, a.the_geom,a.ID_COL, a.ID_ROW FROM grid a LEFT JOIN polygons_cell b ON a.ID = b.ID GROUP BY A.ID, b.ID, a.the_geom HAVING b.ID IS NULL);
CREATE INDEX ON explode_polygons_cell(index_i,index_j);
CREATE SPATIAL INDEX ON explode_polygons_cell(the_geom);

-- Find polygon with common segment between adjacent cells
DROP TABLE IF EXISTS polygon_edges;
CREATE TABLE polygon_edges (EDGE_ID SERIAL, START_NODE INT, END_NODE INT) 
  AS SELECT null, A.GID as  START_NODE, B.GID as END_NODE 
FROM explode_polygons_cell A, explode_polygons_cell B 
  WHERE (A.GID<B.GID AND A.THE_GEOM && B.THE_GEOM AND (ABS(A.index_i-B.index_i) = 1 OR ABS(A.index_j-B.index_j) = 1) AND ST_DIMENSION(ST_INTERSECTION(A.THE_GEOM, B.THE_GEOM)) = 1);

DROP TABLE IF EXISTS polygon_edges_EDGE_CC; 
DROP TABLE IF EXISTS polygon_edges_node_CC; 
CALL ST_CONNECTEDCOMPONENTS('polygon_edges', 'undirected');

-- Unify polygons that share a boundary
DROP TABLE IF EXISTS polygons_cell_union;
CREATE TABLE polygons_cell_union 
  AS SELECT ST_UNION(ST_ACCUM(A.THE_GEOM)) AS THE_GEOM 
FROM explode_polygons_cell A, polygon_edges_NODE_CC B 
  WHERE A.GID=B.NODE_ID GROUP BY B.CONNECTED_COMPONENT;

-- Create the blocks
DROP TABLE IF EXISTS blocks;
CREATE TABLE blocks (GID SERIAL, THE_GEOM GEOMETRY, SURFACE DOUBLE) 
  AS (SELECT null, THE_GEOM, ST_AREA(THE_GEOM) FROM polygons_cell_union) 
UNION ALL (SELECT null, a.the_geom, ST_AREA(THE_GEOM) FROM explode_polygons_cell a LEFT JOIN polygon_edges_NODE_CC b ON a.GID = b.NODE_ID GROUP BY A.GID, b.NODE_ID, a.the_geom HAVING NODE_ID IS NULL);

```
* Birds areas = Blocks + trees – buildings – roads – rail – water – churches – parkings – parks buildings 
```sql
-- Approximative duration : < 2mn
create spatial index on BUILDINGS_NS(the_geom);
create spatial index on blocks(the_geom);
create spatial index on sidewalks_roads(the_geom);

drop table parks if exists;
create table parks as select * from POIS_A_NS where FCLASS = 'park';

drop table REMOVE_1 if exists;
create table REMOVE_1 as select ST_DIFFERENCE(c.the_geom,  
ST_UNION(select ST_ACCUM(a.the_geom) from BUILDINGS_NS a where a.the_geom && c.the_geom and ST_intersects(a.the_geom, c.the_geom))) the_geom from blocks c;

drop table Buffer_railways if exists;
Create table Buffer_railways as select ST_buffer(the_geom, 5) the_geom from railways_NS;

drop table REMOVE_2 if exists;
create table REMOVE_2 as select ST_DIFFERENCE(c.the_geom,  
ST_UNION(select ST_ACCUM(a.the_geom) from Buffer_railways a where a.the_geom && c.the_geom and ST_intersects(a.the_geom, c.the_geom))) the_geom from REMOVE_1 c;

drop table REMOVE_3 if exists;
create table REMOVE_3 as select ST_DIFFERENCE( ST_PrecisionReducer(c.the_geom, 5),
ST_UNION(select ST_ACCUM(a.the_geom) from sidewalks_roads a where a.the_geom && c.the_geom and ST_intersects(a.the_geom, c.the_geom))) the_geom from REMOVE_2 c;

drop table REMOVE_4 if exists;
create table REMOVE_4 as select ST_DIFFERENCE(c.the_geom,
ST_UNION(select ST_ACCUM(a.the_geom) from WATER_A_NS a where a.the_geom && c.the_geom and ST_intersects(a.the_geom, c.the_geom))) the_geom from REMOVE_3 c;

drop table REMOVE_5 if exists;
create table REMOVE_5 as select ST_DIFFERENCE(c.the_geom,
ST_UNION(select ST_ACCUM(a.the_geom) from POFW_A_NS a where a.the_geom && c.the_geom and ST_intersects(a.the_geom, c.the_geom))) the_geom from REMOVE_4 c;

drop table parkings if exists;
create table parkings as select * from TRAFFIC_A_NS where FCLASS = 'parking' or FCLASS = 'parking_site';

drop table REMOVE_6 if exists;
create table REMOVE_6 as select ST_DIFFERENCE(c.the_geom,
ST_UNION(select ST_ACCUM(a.the_geom) from parkings a where a.the_geom && c.the_geom and ST_intersects(a.the_geom, c.the_geom))) the_geom from REMOVE_5 c;

drop table REMOVE_7 if exists;
create table REMOVE_7 as select ST_DIFFERENCE(c.the_geom,
ST_UNION(select ST_ACCUM(a.the_geom) from parkings a where a.the_geom && c.the_geom and ST_intersects(a.the_geom, c.the_geom))) the_geom from REMOVE_6 c;

-- add trees
drop table TREES if exists;
create table TREES as select ST_UNION(ST_ACCUM(ST_BUFFER(a.the_geom, 5))) the_geom from NATURAL_NS a where FCLASS = 'tree';

drop table REMOVE_7_UNION if exists;
create table REMOVE_7_UNION as select ST_UNION(select ST_ACCUM(a.the_geom) from REMOVE_7 a) the_geom ;

drop table BIRDS_LOCATION if exists;
create table BIRDS_LOCATION as select ST_UNION(c.the_geom,a.the_geom) the_geom from REMOVE_7_UNION c, trees a;
```

### 4.3.2. b) Locate birds point sources
* Total of birds per areas (0.001 birds/m²)
* Locate birds semi-randomly thanks to tesselate
```sql
-- Approximative duration : 1 mn
drop table BIRDS_LOCATION_explo if exists;
create table BIRDS_LOCATION_explo as select st_tessellate(st_precisionreducer(the_geom,5)) the_geom from BIRDS_LOCATION;

drop table if exists grid_birds;
create table grid_birds(ID int AUTO_INCREMENT PRIMARY KEY, density float, Tbird float, the_geom geometry) as select NULL, 0.001,(0.001*st_area(the_geom)), the_geom from ST_Explode('BIRDS_LOCATION_explo');

-- NEED ORBISGIS >5.1
drop table if exists tessel_table;
create table tessel_table (ID int PRIMARY KEY, the_geom geometry, Tbird float) as select ID, st_tomultiline(st_voronoi(st_tessellate(st_densify(st_precisionreducer(the_geom,5),5)), 1)),Tbird  from grid_birds where st_area(the_geom)>0.01;

drop table if exists interior_tessel;
create table interior_tessel as select tessel_table.ID ID, tessel_table.the_geom the_geom, tessel_table.Tbird Tbird from st_explode('TESSEL_TABLE') as tessel_table,grid_birds where tessel_table.ID = grid_birds.ID and st_contains(grid_birds.the_geom, tessel_table.the_geom) and tessel_table.Tbird>0 ;
--
drop table if exists pts_way;
create table pts_way as select ID, st_tomultipoint(st_densify(st_accum(the_geom), st_length(st_accum(the_geom)) / Tbird)) the_geom, Tbird Tbird, COUNT(ID) count_id from interior_tessel group by ID;

drop table if exists pts_way_expl;
create table pts_way_expl as select * from st_explode('pts_way');

drop table pts_way_expl_al if exists;
create table pts_way_expl_al as select *, rand()*100 al from pts_way_expl order by id, al;

SET @currcount = NULL;
SET @currvalue = NULL;

DROP TABLE pts_way_expl_f IF EXISTS;
create table pts_way_expl_f as SELECT
   f.explod_id explod_id,
   f.id,
   f.al,
   f.the_geom the_geom,
   f.count_id,
   f.Tbird Tbird,
   CASE WHEN @currvalue=f.id THEN
       SET(@currcount, @currcount+1) ELSE
       SET(@currcount, 1)  
   END as rank,
   SET(@currvalue, f.id) AS whatever
FROM pts_way_expl_al f;

DROP TABLE Birds_select_f IF EXISTS;
create table Birds_select_f as SELECT
CASE
WHEN (f.Tbird>=1. and f.rank<=f.Tbird) THEN  f.the_geom  
WHEN (f.Tbird<1. and f.al<=(f.Tbird/f.count_id)*100 ) THEN  f.the_geom
      END as the_geom
  FROM pts_way_expl_f f;
  
DROP TABLE Birds IF EXISTS; 
create table Birds as SELECT * from Birds_select_f where the_geom is not null;
```

## 4.4. ROAD TRAFFIC
### 4.4.1. a) Locate car point sources
* Locate the cars randomly on streets
* Need to import 'HCJ_TRON.dbf' and 'RESEAU_POLYLINE_fenced.shp'

``` sql
-- Approximate duration : < 30s
-- Vehicules density FROM_NODE->TO_NODE
set @grid_density=10;
drop table HCJ_FLOWS if exists;
create table HCJ_FLOWS (the_geom geometry, FROM_NODE int, TO_NODE int, LENGTH double, TV int, PL INT, SPEED double, DENSITY_TV double, DENSITY_PL double, DENSITY_TOT double) as select a.the_geom, b.FROM_NODE, b.TO_NODE, b.LENGTH, b.TV, b.PL, case when b.SPEEDLOAD< 20 then 20 else b.speedload end, case when b.SPEEDLOAD< 20 then 0.001*b.TV/20 else 0.001*b.TV/b.speedload end, case when b.SPEEDLOAD< 20 then 0.001*b.PL/20 else 0.001*b.PL/b.speedload end, case when b.SPEEDLOAD< 20 then 0.001*(b.TV+b.PL)/20 else 0.001*(b.TV+b.PL)/b.speedload end from RESEAU_POLYLINE_fenced a, HCJ_TRON b where a.ORI=b.FROM_NODE AND a.EXT=b.TO_NODE;

drop table if exists traf_explode;
create table traf_explode as SELECT * FROM ST_Explode('HCJ_FLOWS');

drop table grid_traf2 if exists;
create table grid_traf2 (the_geom geometry,FROM_NODE int, TO_NODE int, LENGTH double, TV int, PL int, SPEED int, DENSITY_TV double, DENSITY_PL double, DENSITY_TOT double) as SELECT ST_Tomultipoint(ST_Densify(the_geom, @grid_density)), FROM_NODE, TO_NODE, LENGTH, TV, PL, SPEED, DENSITY_TV, DENSITY_PL, DENSITY_TOT from traf_explode;

drop table grid_traf if exists;
create table grid_traf as SELECT * from  ST_explode('grid_traf2');
alter table grid_traf ADD number_veh double as select DENSITY_TOT*@grid_density;
drop table grid_traf2 if exists;

-- Vehicules density To_NODE->FROM_NODE
set @grid_density=10;

drop table HCJ_FLOWS2 if exists;
create table HCJ_FLOWS2 (the_geom geometry, FROM_NODE int, TO_NODE int, LENGTH double, TV int, PL INT, SPEED double, DENSITY_TV double, DENSITY_PL double, DENSITY_TOT double) as select a.the_geom, b.FROM_NODE, b.TO_NODE, b.LENGTH, b.TV, b.PL, case when b.SPEEDLOAD< 20 then 20 else b.speedload end, case when b.SPEEDLOAD< 20 then 0.001*b.TV/20 else 0.001*b.TV/b.speedload end, case when b.SPEEDLOAD< 20 then 0.001*b.PL/20 else 0.001*b.PL/b.speedload end, case when b.SPEEDLOAD< 20 then 0.001*(b.TV+b.PL)/20 else 0.001*(b.TV+b.PL)/b.speedload end from RESEAU_POLYLINE_fenced a, HCJ_TRON b where a.ORI=b.TO_NODE AND a.EXT=b.FROM_NODE;

drop table if exists traf_explode2;
create table traf_explode2 as SELECT * FROM ST_Explode('HCJ_FLOWS2');

drop table grid_traf22 if exists;
create table grid_traf22 (the_geom geometry,FROM_NODE int, TO_NODE int, LENGTH double, TV int, PL int, SPEED int, DENSITY_TV double, DENSITY_PL double, DENSITY_TOT double) as SELECT ST_Tomultipoint(ST_Densify(the_geom, @grid_density)), FROM_NODE, TO_NODE, LENGTH, TV, PL, SPEED, DENSITY_TV, DENSITY_PL, DENSITY_TOT from traf_explode2;

drop table grid_trafbis if exists;
create table grid_trafbis as SELECT * from  ST_explode('grid_traf22');
alter table grid_trafbis ADD number_veh double as select DENSITY_TOT*@grid_density;
drop table grid_traf22 if exists;

set @grid_density=10;
alter table GRID_TRAFBIS alter column LENGTH double as select @grid_density;

-- total traffic density (two ways)
set @grid_density=10;
drop table HCJ_FLOWS_TOT if exists;
create table HCJ_FLOWS_TOT (the_geom geometry, SPEED double, DENSITY_TV double, DENSITY_PL double, DENSITY_TOT double) as select a.the_geom, case when max(b.SPEEDLOAD)< 20 then 20 else max(b.SPEEDLOAD) end, case when max(b.SPEEDLOAD)< 20 then 0.001*sum(b.TV)/20 else 0.001*sum(b.TV)/max(b.SPEEDLOAD) end, case when max(b.SPEEDLOAD)< 20 then 0.001*sum(b.PL)/20 else 0.001*sum(b.PL)/max(b.SPEEDLOAD) end, case when max(b.SPEEDLOAD)< 20 then 0.001*(sum(b.TV)+sum(b.PL))/20 else 0.001*(sum(b.TV)+sum(b.PL))/max(b.SPEEDLOAD) end from RESEAU_POLYLINE_fenced a, HCJ_TRON b where (a.ORI=b.FROM_NODE AND a.EXT=b.TO_NODE) OR (a.ORI=b.TO_NODE AND a.EXT=b.FROM_NODE) group by a.the_geom;


drop table if exists traf_explode;
create table traf_explode as SELECT * FROM ST_Explode('HCJ_FLOWS_TOT');
alter table traf_explode add length double as select ST_LENGTH(the_geom) ;

drop table grid_traf2 if exists;
create table grid_traf2 (the_geom geometry, SPEED int, DENSITY_TV double, DENSITY_PL double, DENSITY_TOT double) as SELECT ST_Tomultipoint(ST_Densify(the_geom, 10)), SPEED, DENSITY_TV, DENSITY_PL, DENSITY_TOT from traf_explode;

drop table grid_traf_tot if exists;
create table grid_traf_tot as SELECT * from  ST_explode('grid_traf2');
alter table grid_traf_tot ADD number_veh double as select DENSITY_TOT*10;
drop table grid_traf2 if exists;

drop table CARS if exists;
create table CARS as select ST_TRANSFORM(ST_SETSRID(the_geom, 27572), 2154) the_geom, speed, density_TV, density_pl, density_tot, explod_id, number_veh from grid_traf_tot;

```
 
# 5. STEP 2 - Calculation of the sound propagation matrix
## 5.1. Receivers table
* Here we need to use the plugin NoiseModelling on OrbisGis 5.0
* We need first to save the table BUILDINGS_NS and then add it into the OrbisGis 5.0 Geocatalogue
* Build receivers table
* First choice: use delaunay triangulation
```sql
-- empty sound sources
drop table if exists empty_sound_source;
create table empty_sound_source(the_geom geometry, db_m100 double,db_m125 double,db_m160 double,db_m200 double,db_m250 double,db_m315 double,db_m400 double,db_m500 double,db_m630 double,
db_m800 double,db_m1000 double,db_m1250 double,db_m1600 double,db_m2000 double,db_m2500 double,db_m3150 double,db_m4000 double,db_m5000 double);

drop table if exists receivers_1;
create table receivers_1 as SELECT * from BR_TriGrid((select st_expand(st_envelope(st_accum(the_geom)), -250, - 250) the_geom from BUILDINGS_NS),'BUILDINGS_NS','empty_sound_source','DB_M','',250,50,1.5,2.8,1000,2,1,0.23);

-- accept triangle only > 50 m²
drop table receivers_2 if exists;
create table receivers_2 as select st_centroid(the_geom) the_geom, TRI_ID from receivers_1 where st_area(the_geom)>50 ;

drop table receivers if exists;
create table receivers (ID int AUTO_INCREMENT PRIMARY KEY, the_geom geometry, tri_id int) as select NULL, the_geom, TRI_ID from receivers_2;
```
* Second choice: use uniform grid

```sql
drop table buildings_250 if exists;
create table buildings_250 as select st_expand(st_envelope(st_accum(the_geom)), -250, - 250) the_geom from BUILDINGS_NS;

drop table full_grid if exists;
CREATE TABLE full_grid AS SELECT * FROM  ST_MakeGridPoints('buildings_250', 20, 20);

-- set receivers to 1.5 m
drop table receivers if exists;
create table receivers as select (select b.pk from buildings_ns b where st_intersects(a.the_geom , b.the_geom)) id, a.id id_full, ST_UpdateZ(a.the_geom , 1.5) the_geom from full_grid a;
delete from receivers where id is not null;
alter table receivers DROP  column id ;
alter table receivers add  column id serial ;
ALTER TABLE receivers ALTER COLUMN id SET NOT NULL;
ALTER TABLE receivers ADD PRIMARY KEY (id) ;

drop table full_grid_r if exists;
create table full_grid_r as SELECT a.ID id_receiver, a.the_geom the_geom, 
ISNULL(c.id_full, -1) id_full
FROM full_grid a LEFT OUTER JOIN receivers c  ON (a.id= c.id_full);

```

## 5.2. Sources table (100dB)
* Set all the potential sound sources to 100 dB (per convention)
* Set height for the sound sources
* We need first to save the table fountains, crowd, birds and cars and then add them into the OrbisGis 5.0 Geocatalogue
```sql
-- Approximateive duration : < 1s
-- Fountains 
drop table if exists FOUNTAINS_100;
create table FOUNTAINS_100(ID int AUTO_INCREMENT PRIMARY KEY,the_geom geometry, db_m63 double,db_m125 double,db_m250 double,db_m500 double,db_m1000 double,db_m2000 double,db_m4000 double,db_m8000 double) 
as select NULL , ST_UpdateZ(the_geom , 0.5) the_geom,  100, 100, 100, 100,100, 100, 100, 100 from fountains;

-- Pedestrians
drop table if exists PEDESTRIANS_100;
create table PEDESTRIANS_100(ID int AUTO_INCREMENT PRIMARY KEY,the_geom geometry, db_m63 double,db_m125 double,db_m250 double,db_m500 double,db_m1000 double,db_m2000 double,db_m4000 double,db_m8000 double) 
as select NULL ,ST_UpdateZ(the_geom , 1.5) the_geom,  100, 100, 100, 100,100, 100, 100, 100 from crowd;
  
-- Birds
drop table if exists BIRDS_100;
create table BIRDS_100(ID int AUTO_INCREMENT PRIMARY KEY,the_geom geometry, db_m63 double,db_m125 double,db_m250 double,db_m500 double,db_m1000 double,db_m2000 double,db_m4000 double,db_m8000 double) 
as select NULL ,ST_UpdateZ(the_geom , 4) the_geom,  100, 100, 100, 100,100, 100, 100, 100 from birds;

-- Traffic
drop table if exists CARS_100;
create table CARS_100(ID int AUTO_INCREMENT PRIMARY KEY,the_geom geometry, db_m63 double,db_m125 double,db_m250 double,db_m500 double,db_m1000 double,db_m2000 double,db_m4000 double,db_m8000 double) 
as select NULL ,ST_UpdateZ(the_geom , 0.05) the_geom,  100, 100, 100, 100,100, 100, 100, 100 from cars;
```

## 5.3. Sound propagation matrix calculation
* Need Noisemodelling plugin (OrbisGIS 5.0)
* Get attenuation matrix for each sound sources

```sql
----- ATTENUATION MATRIX -------------
drop table if exists att_pedestrians;
create table att_pedestrians as SELECT * from BR_PTGRID3D_ATT_F('BUILDINGS_NS','HEIGHT','PEDESTRIANS_100', 'receivers','DB_M', '','', 250, 50, 2, 1, 0.23);

drop table if exists att_fountains;
create table att_fountains as SELECT * from BR_PTGRID3D_ATT_F('BUILDINGS_NS','HEIGHT','FOUNTAINS_100', 'receivers','DB_M', '','', 250, 50, 2, 1, 0.23);

drop table if exists att_birds;
create table att_birds as SELECT * from BR_PTGRID3D_ATT_F('BUILDINGS_NS','HEIGHT','BIRDS_100', 'receivers','DB_M', '','', 250, 50, 2, 1, 0.23);

drop table if exists att_cars;
create table att_cars as SELECT * from BR_PTGRID3D_ATT_F('BUILDINGS_NS','HEIGHT','CARS_100', 'receivers','DB_M', '','', 250, 50, 2, 1, 0.23);

ALTER TABLE att_pedestrians ALTER COLUMN IDRECEPTEUr SET NOT NULL;
ALTER TABLE att_pedestrians ALTER COLUMN IDSOURCE SET NOT NULL;
ALTER TABLE att_pedestrians ADD PRIMARY KEY (IDRECEPTEUr, IDSOURCE) ;

ALTER TABLE att_cars ALTER COLUMN IDRECEPTEUr SET NOT NULL;
ALTER TABLE att_cars ALTER COLUMN IDSOURCE SET NOT NULL;
ALTER TABLE att_cars ADD PRIMARY KEY (IDRECEPTEUr, IDSOURCE) ;

ALTER TABLE att_fountains ALTER COLUMN IDRECEPTEUr SET NOT NULL;
ALTER TABLE att_fountains ALTER COLUMN IDSOURCE SET NOT NULL;
ALTER TABLE att_fountains ADD PRIMARY KEY (IDRECEPTEUr, IDSOURCE) ;

ALTER TABLE att_birds ALTER COLUMN IDRECEPTEUr SET NOT NULL;
ALTER TABLE att_birds ALTER COLUMN IDSOURCE SET NOT NULL;
ALTER TABLE att_birds ADD PRIMARY KEY (IDRECEPTEUr, IDSOURCE) ;
```
# 6. STEP 3 - Stochastic activation of the sound sources for n iterations of the noise map
## 6.1. Sound power emission

```sql
-- define sound power spectrum for fountains
drop table fountain_lw if exists;
create table fountain_lw as select 89.7 db_all,43 db_m63, 51 db_m125 , 62 db_m250 , 76 db_m500 , 81 db_m1000 ,85 db_m2000 , 83 db_m4000 , 84 db_m8000;

-- define sound power spectrum for pedestrians
drop table pedestrian_lw if exists;
create table pedestrian_lw as select 71.6 db_all, 51 db_m63, 61 db_m125 , 64 db_m250 , 68 db_m500 , 64 db_m1000 ,61 db_m2000 , 56 db_m4000 , 51 db_m8000;

-- define sound power spectrum for birds
drop table birds_lw if exists;
create table birds_lw as select 85.5 db_all, 0 db_m63, 0 db_m125 , 0 db_m250 , 0 db_m500 , 54 db_m1000 ,80 db_m2000 , 84 db_m4000 , 68 db_m8000;

-- define sound power level for cars
-- Add 10 dB because emissions are in dB/m and we have on point source every 10m
drop table noise_level_lv if exists;
create table noise_level_lv (the_geom geometry,db_m double)  as SELECT the_geom, 10+BR_EVALSOURCE(SPEED,3600,0) from CARS;

drop table noise_level_hv if exists;
create table noise_level_hv (the_geom geometry,db_m double)  as SELECT the_geom, 10+BR_EVALSOURCE(SPEED,0,3600) from CARS;

-- Use BR_SpectrumRepartition to get a standard emission spectrum
drop table if exists cars_lv_lw;
CREATE TABLE cars_lv_lw(pk int AUTO_INCREMENT PRIMARY KEY, the_geom geometry, 
db_all double,db_m63 double,db_m125 double,db_m250 double, db_m500 double, db_m1000 double,db_m2000 double,db_m4000 double,db_m8000 double)
  AS SELECT null, the_geom,
db_m,
BR_SpectrumRepartition(100,1,db_m) ,
BR_SpectrumRepartition(125,1,db_m) ,
BR_SpectrumRepartition(250,1,db_m) ,
BR_SpectrumRepartition(500,1,db_m) ,
BR_SpectrumRepartition(1000,1,db_m) ,
BR_SpectrumRepartition(2000,1,db_m) ,
BR_SpectrumRepartition(4000,1,db_m) ,
BR_SpectrumRepartition(5000,1,db_m) from noise_level_lv;

drop table if exists cars_hv_lw;
CREATE TABLE cars_hv_lw (pk int AUTO_INCREMENT PRIMARY KEY, the_geom geometry, 
db_all double,db_m63 double,db_m125 double,db_m250 double, db_m500 double, db_m1000 double,db_m2000 double,db_m4000 double,db_m8000 double)
  AS SELECT null, the_geom,
db_m,
BR_SpectrumRepartition(100,1,db_m) ,
BR_SpectrumRepartition(125,1,db_m) ,
BR_SpectrumRepartition(250,1,db_m) ,
BR_SpectrumRepartition(500,1,db_m) ,
BR_SpectrumRepartition(1000,1,db_m) ,
BR_SpectrumRepartition(2000,1,db_m) ,
BR_SpectrumRepartition(4000,1,db_m) ,
BR_SpectrumRepartition(5000,1,db_m) from noise_level_hv;
```

# 7. STEP 4 - Calculation of original sound indicators
## 7.1 Prepare stochastic process
* Iterations on sound sources
```sql
-- generate  60 sound maps per sound sources
drop table if exists nmaps;
create table nmaps as select * from SYSTEM_RANGE(1,60);

drop table if exists nmaps_random_activation_crowd;
create table nmaps_random_activation_crowd as select X imap, RAND()*100 source_rdn, pk pk from crowd, nmaps;
ALTER TABLE nmaps_random_activation_crowd ALTER COLUMN imap SET NOT NULL;
ALTER TABLE nmaps_random_activation_crowd ALTER COLUMN pk SET NOT NULL;
ALTER TABLE nmaps_random_activation_crowd ADD PRIMARY KEY (imap, pk);

drop table if exists nmaps_random_activation_birds;
create table nmaps_random_activation_birds as select X imap, RAND()*100 source_rdn, pk pk from birds, nmaps;
ALTER TABLE nmaps_random_activation_birds ALTER COLUMN imap SET NOT NULL;
ALTER TABLE nmaps_random_activation_birds ALTER COLUMN pk SET NOT NULL;
ALTER TABLE nmaps_random_activation_birds ADD PRIMARY KEY (imap, pk);

drop table if exists nmaps_random_activation_cars;
create table nmaps_random_activation_cars as select X imap, RAND()*100 source_rdn, pk pk from cars, nmaps;
ALTER TABLE nmaps_random_activation_cars ALTER COLUMN imap SET NOT NULL;
ALTER TABLE nmaps_random_activation_cars ALTER COLUMN pk SET NOT NULL;
ALTER TABLE nmaps_random_activation_cars ADD PRIMARY KEY (imap, pk);

drop table if exists nmaps_random_activation_fountains;
create table nmaps_random_activation_fountains as select X imap, RAND()*100 source_rdn, pk2 pk from fountains, nmaps;
ALTER TABLE nmaps_random_activation_fountains ALTER COLUMN imap SET NOT NULL;
ALTER TABLE nmaps_random_activation_fountains ALTER COLUMN pk SET NOT NULL;
ALTER TABLE nmaps_random_activation_fountains ADD PRIMARY KEY (imap, pk);

-- Get instantaneous sound mapS 
--(30% pedestrian speaking in the same second)
DROP TABLE IF EXISTS pedestrians_i;
CREATE TABLE pedestrians_i as SELECT r.the_geom the_geom, r.ID id_receiver, nc.imap imap,
10.*LOG10(sum(power(10,(lw.db_all+rs.att)/10))) soundlevel, 
10.*LOG10(sum(power(10,(lw.db_m63+rs.att63)/10))) a1_63,
10.*LOG10(sum(power(10,(lw.db_m125+rs.att125)/10))) a1_125,
10.*LOG10(sum(power(10,(lw.db_m250+rs.att250)/10))) a1_250,
10.*LOG10(sum(power(10,(lw.db_m500+rs.att500)/10))) a1_500,
10.*LOG10(sum(power(10,(lw.db_m1000+rs.att1000)/10))) a1_1000,
10.*LOG10(sum(power(10,(lw.db_m2000+rs.att2000)/10))) a1_2000,
10.*LOG10(sum(power(10,(lw.db_m4000+rs.att4000)/10))) a1_4000,
10.*LOG10(sum(power(10,(lw.db_m8000+rs.att8000)/10))) a1_8000
from crowd sc, ATT_PEDESTRIANS rs, RECEIVERS r, nmaps_random_activation_crowd nc,PEDESTRIAN_LW lw  where nc.source_RDN<(30) AND nc.pk=sc.pk AND r.ID = rs.IDRECEPTEUR AND sc.pk = rs.IDSOURCE
group by r.ID, nc.imap;

--(10% birds singing in the same second)
DROP TABLE IF EXISTS birds_i;
CREATE TABLE birds_i as SELECT r.the_geom the_geom, r.ID id_receiver, nc.imap imap,
10.*LOG10(sum(power(10,(lw.db_all+rs.att)/10))) soundlevel, 
10.*LOG10(sum(power(10,(lw.db_m63+rs.att63)/10))) a1_63,
10.*LOG10(sum(power(10,(lw.db_m125+rs.att125)/10))) a1_125,
10.*LOG10(sum(power(10,(lw.db_m250+rs.att250)/10))) a1_250,
10.*LOG10(sum(power(10,(lw.db_m500+rs.att500)/10))) a1_500,
10.*LOG10(sum(power(10,(lw.db_m1000+rs.att1000)/10))) a1_1000,
10.*LOG10(sum(power(10,(lw.db_m2000+rs.att2000)/10))) a1_2000,
10.*LOG10(sum(power(10,(lw.db_m4000+rs.att4000)/10))) a1_4000,
10.*LOG10(sum(power(10,(lw.db_m8000+rs.att8000)/10))) a1_8000
from birds sc, ATT_BIRDS rs, RECEIVERS r, nmaps_random_activation_birds nc,BIRDS_LW lw  where nc.source_RDN<(10) AND nc.pk=sc.pk AND r.ID = rs.IDRECEPTEUR AND sc.pk = rs.IDSOURCE
group by r.ID, nc.imap;

--(100% fountain active)
DROP TABLE IF EXISTS fountains_i;
CREATE TABLE fountains_i as SELECT r.the_geom the_geom, r.ID id_receiver, nc.imap imap,
10.*LOG10(sum(power(10,(lw.db_all+rs.att)/10))) soundlevel, 
10.*LOG10(sum(power(10,(lw.db_m63+rs.att63)/10))) a1_63,
10.*LOG10(sum(power(10,(lw.db_m125+rs.att125)/10))) a1_125,
10.*LOG10(sum(power(10,(lw.db_m250+rs.att250)/10))) a1_250,
10.*LOG10(sum(power(10,(lw.db_m500+rs.att500)/10))) a1_500,
10.*LOG10(sum(power(10,(lw.db_m1000+rs.att1000)/10))) a1_1000,
10.*LOG10(sum(power(10,(lw.db_m2000+rs.att2000)/10))) a1_2000,
10.*LOG10(sum(power(10,(lw.db_m4000+rs.att4000)/10))) a1_4000,
10.*LOG10(sum(power(10,(lw.db_m8000+rs.att8000)/10))) a1_8000
from fountains sc, ATT_fountains rs, RECEIVERS r, nmaps_random_activation_fountains nc,fountain_LW lw  
where nc.source_RDN<(100) AND nc.pk=sc.pk2 
AND r.ID = rs.IDRECEPTEUR AND sc.pk2 = rs.IDSOURCE
group by r.ID, nc.imap;

-- Traffic
DROP TABLE IF EXISTS trafic_i;
CREATE TABLE trafic_i as SELECT r.the_geom the_geom, r.id id_receiver, nc.imap imap,
10.*LOG10(sum(power(10,(sclw.db_all+rs.att)/10))) soundlevel, 
10.*LOG10(sum(power(10,(sclw.dB_M63+rs.att63)/10))) a1_63,
10.*LOG10(sum(power(10,(sclw.dB_M125+rs.att125)/10))) a1_125,
10.*LOG10(sum(power(10,(sclw.dB_M250+rs.att250)/10))) a1_250,
10.*LOG10(sum(power(10,(sclw.dB_M500+rs.att500)/10))) a1_500,
10.*LOG10(sum(power(10,(sclw.dB_M1000+rs.att1000)/10))) a1_1000,
10.*LOG10(sum(power(10,(sclw.dB_M2000+rs.att2000)/10))) a1_2000,
10.*LOG10(sum(power(10,(sclw.dB_M4000+rs.att4000)/10))) a1_4000,
10.*LOG10(sum(power(10,(sclw.dB_M8000+rs.att8000)/10))) a1_8000
from CARS sc, CARS_LV_LW sclw, ATT_CARS rs, 
receivers r, nmaps_random_activation_cars nc 
where r.id = rs.IDRECEPTEUR AND nc.pk=sc.pk AND sc.pk = sclw.pk 
AND sc.pk = rs.IDSOURCE and sc.number_veh*100 > nc.source_RDN
group by r.ID, nc.imap;


Drop table Full_grid_iteration if exists;
create table Full_grid_iteration as select f.the_geom the_geom, f.id id, i.x imap from full_grid f, nmaps i;
create index on Full_grid_iteration(id);

Drop table RECEIVERS_iteration if exists;
create table RECEIVERS_iteration as select f.the_geom, f.id, f.id_full, i.x imap from RECEIVERS f, nmaps i;
create index on RECEIVERS_iteration(id);

create index on FOUNTAINS_I(id_receiver);
drop table FOUNTAINS_I2 if exists;
create table FOUNTAINS_I2 as SELECT a.id_full id_full, a.ID id_receiver, a.the_geom the_geom, a.imap imap,
ISNULL(c.soundlevel, 0) soundlevel,
ISNULL(c.A1_63, 0) A1_63,ISNULL(c.A1_125, 0) A1_125,ISNULL(c.A1_250, 0) A1_250,ISNULL(c.A1_500, 0) A1_500,
ISNULL(c.A1_1000, 0) A1_1000,ISNULL(c.A1_2000, 0) A1_2000,ISNULL(c.A1_4000, 0) A1_4000,ISNULL(c.A1_8000, 0) A1_8000
FROM RECEIVERS_iteration a  LEFT OUTER JOIN FOUNTAINS_I c  ON (a.id= c.id_receiver and a.imap=c.imap);
create index on FOUNTAINS_I2(id_full);
drop table FOUNTAINS_I if exists;
create table FOUNTAINS_I as SELECT a.ID id_receiver, a.the_geom the_geom, a.imap imap,
ISNULL(c.soundlevel, 0) soundlevel,
ISNULL(c.A1_63, 0) A1_63,ISNULL(c.A1_125, 0) A1_125,ISNULL(c.A1_250, 0) A1_250,ISNULL(c.A1_500, 0) A1_500,
ISNULL(c.A1_1000, 0) A1_1000,ISNULL(c.A1_2000, 0) A1_2000,ISNULL(c.A1_4000, 0) A1_4000,ISNULL(c.A1_8000, 0) A1_8000
FROM Full_grid_iteration a  LEFT OUTER JOIN FOUNTAINS_I2 c  ON (a.id= c.id_full and a.imap=c.imap);
drop table FOUNTAINS_I2;

create index on BIRDS_I(id_receiver);
drop table BIRDS_I2 if exists;
create table BIRDS_I2 as SELECT a.id_full id_full, a.ID id_receiver, a.the_geom the_geom, a.imap imap,
ISNULL(c.soundlevel, 0) soundlevel,
ISNULL(c.A1_63, 0) A1_63,ISNULL(c.A1_125, 0) A1_125,ISNULL(c.A1_250, 0) A1_250,ISNULL(c.A1_500, 0) A1_500,
ISNULL(c.A1_1000, 0) A1_1000,ISNULL(c.A1_2000, 0) A1_2000,ISNULL(c.A1_4000, 0) A1_4000,ISNULL(c.A1_8000, 0) A1_8000
FROM RECEIVERS_iteration a  LEFT OUTER JOIN BIRDS_I c  ON (a.id= c.id_receiver and a.imap=c.imap);
create index on BIRDS_I2(id_full);
drop table BIRDS_I if exists;
create table BIRDS_I as SELECT a.ID id_receiver, a.the_geom the_geom, a.imap imap,
ISNULL(c.soundlevel, 0) soundlevel,
ISNULL(c.A1_63, 0) A1_63,ISNULL(c.A1_125, 0) A1_125,ISNULL(c.A1_250, 0) A1_250,ISNULL(c.A1_500, 0) A1_500,
ISNULL(c.A1_1000, 0) A1_1000,ISNULL(c.A1_2000, 0) A1_2000,ISNULL(c.A1_4000, 0) A1_4000,ISNULL(c.A1_8000, 0) A1_8000
FROM Full_grid_iteration a  LEFT OUTER JOIN BIRDS_I2 c  ON (a.id= c.id_full and a.imap=c.imap);
drop table BIRDS_I2;

create index on PEDESTRIANS_I(id_receiver);
drop table PEDESTRIANS_I2 if exists;
create table PEDESTRIANS_I2 as SELECT a.id_full id_full, a.ID id_receiver, a.the_geom the_geom, a.imap imap,
ISNULL(c.soundlevel, 0) soundlevel,
ISNULL(c.A1_63, 0) A1_63,ISNULL(c.A1_125, 0) A1_125,ISNULL(c.A1_250, 0) A1_250,ISNULL(c.A1_500, 0) A1_500,
ISNULL(c.A1_1000, 0) A1_1000,ISNULL(c.A1_2000, 0) A1_2000,ISNULL(c.A1_4000, 0) A1_4000,ISNULL(c.A1_8000, 0) A1_8000
FROM RECEIVERS_iteration a  LEFT OUTER JOIN PEDESTRIANS_I c  ON (a.id= c.id_receiver and a.imap=c.imap);
create index on PEDESTRIANS_I2(id_full);
drop table PEDESTRIANS_I if exists;
create table PEDESTRIANS_I as SELECT a.ID id_receiver, a.the_geom the_geom, a.imap imap,
ISNULL(c.soundlevel, 0) soundlevel,
ISNULL(c.A1_63, 0) A1_63,ISNULL(c.A1_125, 0) A1_125,ISNULL(c.A1_250, 0) A1_250,ISNULL(c.A1_500, 0) A1_500,
ISNULL(c.A1_1000, 0) A1_1000,ISNULL(c.A1_2000, 0) A1_2000,ISNULL(c.A1_4000, 0) A1_4000,ISNULL(c.A1_8000, 0) A1_8000
FROM Full_grid_iteration a  LEFT OUTER JOIN PEDESTRIANS_I2 c  ON (a.id= c.id_full and a.imap=c.imap);
drop table PEDESTRIANS_I2;

create index on TRAFIC_I(id_receiver);
drop table TRAFIC_I2 if exists;
create table TRAFIC_I2 as SELECT a.id_full id_full, a.ID id_receiver, a.the_geom the_geom, a.imap imap,
ISNULL(c.soundlevel, 0) soundlevel,
ISNULL(c.A1_63, 0) A1_63,ISNULL(c.A1_125, 0) A1_125,ISNULL(c.A1_250, 0) A1_250,ISNULL(c.A1_500, 0) A1_500,
ISNULL(c.A1_1000, 0) A1_1000,ISNULL(c.A1_2000, 0) A1_2000,ISNULL(c.A1_4000, 0) A1_4000,ISNULL(c.A1_8000, 0) A1_8000
FROM RECEIVERS_iteration a  LEFT OUTER JOIN TRAFIC_I c  ON (a.id= c.id_receiver and a.imap=c.imap);
create index on TRAFIC_I2(id_full);
drop table TRAFIC_I if exists;
create table TRAFIC_I as SELECT a.ID id_receiver, a.the_geom the_geom, a.imap imap,
ISNULL(c.soundlevel, 0) soundlevel,
ISNULL(c.A1_63, 0) A1_63,ISNULL(c.A1_125, 0) A1_125,ISNULL(c.A1_250, 0) A1_250,ISNULL(c.A1_500, 0) A1_500,
ISNULL(c.A1_1000, 0) A1_1000,ISNULL(c.A1_2000, 0) A1_2000,ISNULL(c.A1_4000, 0) A1_4000,ISNULL(c.A1_8000, 0) A1_8000
FROM Full_grid_iteration a  LEFT OUTER JOIN TRAFIC_I2 c  ON (a.id= c.id_full and a.imap=c.imap);
drop table TRAFIC_I2;
```

## 7.2 Instantaneous sound maps
* Get a sound map from the first generated instantaneous sound map
```sql
drop table if exists pedestrians_1;
create table pedestrians_1 as select * from pedestrians_i where imap=1;

drop table if exists birds_1;
create table birds_1 as select * from birds_i where imap=1;

drop table if exists fountains_1;
create table fountains_1 as select * from fountains_i where imap=1;

drop table if exists trafic_1;
create table trafic_1 as select * from trafic_i where imap=1;

-- From points to map (here for pedestrians_1)
drop table if exists receiver_cloud,delaun;
create table receiver_cloud(the_geom POINT) as select ST_MAKEPOINT(ST_X(the_geom), ST_Y(the_geom), soundlevel) the_geom from fountains_1;
insert into receiver_cloud values ((SELECT ST_UPDATEZ(ST_TRANSLATE(ST_POINTN(ST_TOMULTILINE(ST_EXTENT(the_geom)),1),-1,1),0) from receiver_cloud));
create table delaun as select ST_Delaunay(ST_ACCUM(the_geom)) the_geom from receiver_cloud;
drop table if exists tri_lvl,tricontouring_noise_map;
create table tri_lvl as select * from ST_EXPLODE('delaun');
create table tricontouring_noise_map AS SELECT * from ST_TriangleContouring('TRI_LVL', 20,25,30,35,40,45,50,55,60,65,70,75,80,85);
drop table if exists multipolygon_iso;
create table multipolygon_iso as select IDISO, ST_UNION(ST_ACCUM(the_geom)) THE_GEOM FROM tricontouring_noise_map GROUP BY IDISO;
drop table if exists contouring_noise_map;
create table contouring_noise_map as select the_geom,idiso from ST_Explode('MULTIPOLYGON_ISO');
```
## 7.3 Median sound level sound maps
* Get a sound map from the median sound map
```sql
-- BIRDS
DROP TABLE BIRDS_I_ordered IF EXISTS;
create table BIRDS_I_ordered as SELECT soundlevel, the_geom, id_receiver from BIRDS_I order by id_receiver, -soundlevel;
DROP TABLE BIRDS_I_ordered2 IF EXISTS;
create table BIRDS_I_ordered2 as SELECT 
   f.id_receiver id_receiver,
   f.the_geom the_geom,
   f.soundlevel soundlevel,
   CASE WHEN @currvalue=f.id_receiver THEN
       SET(@currcount, @currcount+1) ELSE
       SET(@currcount, 1)  
   END as rank,
   SET(@currvalue, f.id_receiver) AS whatever
FROM BIRDS_I_ordered f;
-- rank=60/2 median
drop table BIRDS_L50 if exists;
create table BIRDS_L50 (the_geom geometry, soundlevel float) as select the_geom, soundlevel from BIRDS_I_ordered2 where rank=30;

-- PEDESTRIANS
DROP TABLE PEDESTRIANS_I_ordered IF EXISTS;
create table PEDESTRIANS_I_ordered as SELECT soundlevel, the_geom, id_receiver from PEDESTRIANS_I order by id_receiver, -soundlevel;
DROP TABLE PEDESTRIANS_I_ordered2 IF EXISTS;
create table PEDESTRIANS_I_ordered2 as SELECT 
   f.id_receiver id_receiver,
   f.the_geom the_geom,
   f.soundlevel soundlevel,
   CASE WHEN @currvalue=f.id_receiver THEN
       SET(@currcount, @currcount+1) ELSE
       SET(@currcount, 1)  
   END as rank,
   SET(@currvalue, f.id_receiver) AS whatever
FROM PEDESTRIANS_I_ordered f;
-- rank=60/2 median
drop table PEDESTRIANS_L50 if exists;
create table PEDESTRIANS_L50 (the_geom geometry, soundlevel float) as select the_geom, soundlevel from PEDESTRIANS_I_ordered2 where rank=30;

-- FOUNTAINS
DROP TABLE FOUNTAINS_I_ordered IF EXISTS;
create table FOUNTAINS_I_ordered as SELECT soundlevel, the_geom, id_receiver from FOUNTAINS_I order by id_receiver, -soundlevel;
DROP TABLE FOUNTAINS_I_ordered2 IF EXISTS;
create table FOUNTAINS_I_ordered2 as SELECT 
   f.id_receiver id_receiver,
   f.the_geom the_geom,
   f.soundlevel soundlevel,
   CASE WHEN @currvalue=f.id_receiver THEN
       SET(@currcount, @currcount+1) ELSE
       SET(@currcount, 1)  
   END as rank,
   SET(@currvalue, f.id_receiver) AS whatever
FROM FOUNTAINS_I_ordered f;
-- rank=60/2 median
drop table FOUNTAINS_L50 if exists;
create table FOUNTAINS_L50 (the_geom geometry, soundlevel float) as select the_geom, soundlevel from FOUNTAINS_I_ordered2 where rank=30;

-- TRAFIC
DROP TABLE TRAFIC_I_ordered IF EXISTS;
create table TRAFIC_I_ordered as SELECT soundlevel, the_geom, id_receiver from TRAFIC_I order by id_receiver, -soundlevel;
DROP TABLE TRAFIC_I_ordered2 IF EXISTS;
create table TRAFIC_I_ordered2 as SELECT 
   f.id_receiver id_receiver,
   f.the_geom the_geom,
   f.soundlevel soundlevel,
   CASE WHEN @currvalue=f.id_receiver THEN
       SET(@currcount, @currcount+1) ELSE
       SET(@currcount, 1)  
   END as rank,
   SET(@currvalue, f.id_receiver) AS whatever
FROM TRAFIC_I_ordered f;
-- rank=60/2 median
drop table TRAFIC_L50 if exists;
create table TRAFIC_L50 (the_geom geometry, soundlevel float) as select the_geom, soundlevel from TRAFIC_I_ordered2 where rank=30;

-- From points to map (here for BIRDS_L50)
drop table if exists receiver_cloud,delaun;
create table receiver_cloud(the_geom POINT) as select ST_MAKEPOINT(ST_X(the_geom), ST_Y(the_geom), soundlevel) the_geom from BIRDS_L50;
insert into receiver_cloud values ((SELECT ST_UPDATEZ(ST_TRANSLATE(ST_POINTN(ST_TOMULTILINE(ST_EXTENT(the_geom)),1),-1,1),0) from receiver_cloud));
create table delaun as select ST_Delaunay(ST_ACCUM(the_geom)) the_geom from receiver_cloud;
drop table if exists tri_lvl,tricontouring_noise_map;
create table tri_lvl as select * from ST_EXPLODE('delaun');
create table tricontouring_noise_map AS SELECT * from ST_TriangleContouring('TRI_LVL', 20,25,30,35,40,45,50,55,60,65,70,75,80,85);
drop table if exists multipolygon_iso;
create table multipolygon_iso as select IDISO, ST_UNION(ST_ACCUM(the_geom)) THE_GEOM FROM tricontouring_noise_map GROUP BY IDISO;
drop table if exists contouring_noise_map;
create table contouring_noise_map as select the_geom,idiso from ST_Explode('MULTIPOLYGON_ISO');
```

## 7.4 Spectral emergence sound maps

* Get an emergence sound map
```sql

create index on FOUNTAINS_I(id_receiver);
create index on BIRDS_I(id_receiver);
create index on PEDESTRIANS_I(id_receiver);
create index on TRAFIC_I(id_receiver);

ALTER TABLE FOUNTAINS_I ALTER COLUMN imap SET NOT NULL;
ALTER TABLE FOUNTAINS_I ALTER COLUMN ID_RECEIVER SET NOT NULL;
ALTER TABLE FOUNTAINS_I ADD PRIMARY KEY (ID_RECEIVER,imap);
ALTER TABLE BIRDS_I ALTER COLUMN imap SET NOT NULL;
ALTER TABLE BIRDS_I ALTER COLUMN ID_RECEIVER SET NOT NULL;
ALTER TABLE BIRDS_I ADD PRIMARY KEY (ID_RECEIVER,imap);
ALTER TABLE TRAFIC_I ALTER COLUMN imap SET NOT NULL;
ALTER TABLE TRAFIC_I ALTER COLUMN ID_RECEIVER SET NOT NULL;
ALTER TABLE TRAFIC_I ADD PRIMARY KEY (ID_RECEIVER,imap);
ALTER TABLE PEDESTRIANS_I ALTER COLUMN imap SET NOT NULL;
ALTER TABLE PEDESTRIANS_I ALTER COLUMN ID_RECEIVER SET NOT NULL;
ALTER TABLE PEDESTRIANS_I ADD PRIMARY KEY (ID_RECEIVER,imap);

-- Birds > trafic & fountains & > 40 dB (city background sound level)
drop table B_TF if exists;
create table B_TF as select t.id_receiver id_receiver, t.the_geom the_geom, 100.*count(*)/900. ratio from FOUNTAINS_I f, BIRDS_I b, TRAFIC_I T
WHERE F.ID_RECEIVER = b.ID_RECEIVER 
AND F.ID_RECEIVER = T.ID_RECEIVER 
AND b.A1_4000 > 10*log10(power(10,F.A1_4000/10)+power(10,T.A1_4000/10)) 
AND b.soundlevel>40
and f.imap = 1 and b.imap < 31 and t.imap < 31
GROUP BY t.id_receiver, t.the_geom;

ALTER TABLE B_TF ALTER COLUMN id_receiver SET NOT NULL;
ALTER TABLE B_TF ADD PRIMARY KEY (id_receiver);
drop table B_TF_full if exists;
create table B_TF_full as SELECT a.the_geom the_geom, ISNULL(c.ratio, 0) ratio
FROM full_grid_r a LEFT OUTER JOIN B_TF c ON a.id_full= c.id_receiver;


-- Voices > Trafic & fountains
drop table V_TF if exists;
create table V_TF as select t.id_receiver id_receiver, t.the_geom the_geom, 100.*count(*)/900. ratio from FOUNTAINS_I f, PEDESTRIANS_I p, TRAFIC_I T 
WHERE F.ID_RECEIVER = p.ID_RECEIVER AND F.ID_RECEIVER = T.ID_RECEIVER AND (p.A1_500 > 10*log10(power(10,F.A1_500/10)+power(10,T.A1_500/10)) or p.A1_1000 > 10*log10(power(10,F.A1_1000/10)+power(10,T.A1_500/10))) AND p.soundlevel>40
and f.imap = 1 and p.imap < 31 and t.imap < 31
GROUP BY t.id_receiver, t.the_geom ;
ALTER TABLE V_TF ALTER COLUMN id_receiver SET NOT NULL;
ALTER TABLE V_TF ADD PRIMARY KEY (id_receiver);
drop table V_TF_full if exists;
create table V_TF_full as SELECT a.the_geom the_geom, ISNULL(c.ratio, 0) ratio
FROM full_grid_r a LEFT OUTER JOIN V_TF c ON a.id_full= c.id_receiver;

-- Road > fountain 
drop table R_F if exists;
create table R_F as select t.id_receiver id_receiver, t.the_geom the_geom, 100.*count(*)/60. ratio from FOUNTAINS_I f, TRAFIC_I T 
WHERE F.ID_RECEIVER = T.ID_RECEIVER AND 
( t.soundlevel > F.soundlevel
) 
AND t.soundlevel>40
and f.imap = 1
GROUP BY t.id_receiver, t.the_geom ;
ALTER TABLE R_F ALTER COLUMN id_receiver SET NOT NULL;
ALTER TABLE R_F ADD PRIMARY KEY (id_receiver);
drop table R_F_full if exists;
create table R_F_full as SELECT a.the_geom the_geom, ISNULL(c.ratio, 0) ratio
FROM full_grid_r a LEFT OUTER JOIN R_F c ON a.id_full= c.id_receiver;


drop table if exists receiver_cloud,delaun;
create table receiver_cloud(the_geom POINT) as select ST_MAKEPOINT(ST_X(the_geom), ST_Y(the_geom), ratio) the_geom from R_F_full;
insert into receiver_cloud values ((SELECT ST_UPDATEZ(ST_TRANSLATE(ST_POINTN(ST_TOMULTILINE(ST_EXTENT(the_geom)),1),-1,1),0) from receiver_cloud));
create table delaun as select ST_Delaunay(ST_ACCUM(the_geom)) the_geom from receiver_cloud;
drop table if exists tri_lvl,tricontouring_noise_map;
create table tri_lvl as select * from ST_EXPLODE('delaun');
create table tricontouring_noise_map AS SELECT * from ST_TriangleContouring('TRI_LVL', 10,20,30,40,50,60,70,80,90,95,101);
drop table if exists multipolygon_iso;
create table multipolygon_iso as select IDISO, ST_UNION(ST_ACCUM(the_geom)) THE_GEOM FROM tricontouring_noise_map GROUP BY IDISO;
drop table if exists contouring_noise_map;
create table contouring_noise_map as select the_geom,idiso from ST_Explode('MULTIPOLYGON_ISO');
```