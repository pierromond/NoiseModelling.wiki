# Introduction

In this tutorial, we will create multi-source sound maps from the framework described in Aumond et al., 2017.

# 1. Prepare data
## 1.1 Import geographic database from geofabrik
* Import geofabrik database shapefiles from [http://download.geofabrik.de/europe/france/pays-de-la-loire-latest-free.shp.zip](http://download.geofabrik.de/europe/france/pays-de-la-loire-latest-free.shp.zip)
## 1.2 Import to OrbisGis and fence the data 
* Add geofabrik database folder (gis.osm.*.shp) in OrbisGis v.>5.1 (don't forgot to only select *.shp to import)
* Import the data and extract information only on the study area (you can download fence.shp on [http://...](http://...) or draw it)
``` sql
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
```
## 1.2 Transform to Lambert 93 coordinate system
* Transform from WGS84 (4326) to Lambert93 (2154)
``` sql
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

drop table BUILDINGS_NS if exists;
Create table BUILDINGS_NS as select ST_TRANSFORM(ST_SETSRID(THE_GEOM, 4326), 2154) the_geom, PK, CODE, FCLASS, NAME, OSM_ID from BUILDINGS_GEOF ;

drop table LANDUSE_NS if exists;
Create table LANDUSE_NS as select ST_TRANSFORM(ST_SETSRID(THE_GEOM, 4326), 2154) the_geom, PK, CODE, FCLASS, NAME, OSM_ID from LANDUSE_GEOF ;

drop table FENCE_NS if exists;
Create table FENCE_NS as select ST_TRANSFORM(ST_SETSRID(THE_GEOM, 4326), 2154) the_geom from FENCE;
```
 
# 2. STEP 1 - Spatial distribution of the potential sound source of interest
## 2.1	Fountains
* Choose every fountain in OSM database except wallace fountain.
``` sql
drop table fountains if exists;
create table fountains as select * from POIS_NS where FCLASS = 'fountain' and NAME <> 'Fontaine Wallace';
```
## 2.2 Pedestrians
### a) Define "walkable" areas
* Create pedestrian walkways defined as 
> pedestrian walkways with a 10m buffer 
``` sql
drop table pedestrian_walkways if exists;
create table pedestrian_walkways as select ST_UNION(ST_ACCUM((ST_BUFFER(the_geom, 10)))) the_geom from ROADS_NS
where FCLASS <> 'pedestrian' 
and FCLASS <> 'path'
  and FCLASS <>   'footway'
    and FCLASS <> 'living_street'
   and FCLASS <>  'crossing'
   and FCLASS <>  'steps';
```
* Create sidewalks defined as 
> road with large buffer (roads) + road with smaller buffer (sidewalks) - roads large buffer (roads)
``` sql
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
CASEWHEN(FCLASS='residential',3.5,
CASEWHEN(FCLASS='bus_guideway',1.75,
CASEWHEN(FCLASS='escape',1.75,
CASEWHEN(FCLASS='raceway',3.5,
CASEWHEN(FCLASS='road',1.75,
CASEWHEN(FCLASS='unclassified',3,0)))))))))))))))))), FCLASS, PK FROM ROADS_NS;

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
CASEWHEN(FCLASS='residential',2.5,
CASEWHEN(FCLASS='bus_guideway',2,
CASEWHEN(FCLASS='escape',1.5,
CASEWHEN(FCLASS='raceway',1.5,
CASEWHEN(FCLASS='road',1.5,
CASEWHEN(FCLASS='unclassified',1.5,0)))))))))))))))))), FCLASS, PK FROM ROADS_NS;

drop table sidewalks_roads if exists;
create table sidewalks_roads(the_geom geometry) as select ST_UNION(ST_ACCUM(ST_BUFFER(a.the_geom, a.wb+b.lt))) FROM roads_large a, roads_small b where a.PK=b.PK;

drop table sidewalks if exists;
create table sidewalks as select ST_DIFFERENCE(st_union(st_accum(b.the_geom)), st_union(st_accum(a.the_geom))) the_geom from roads a, sidewalks_roads b;
```
* Create walkable areas defined as 
> walkable areas = Sidewalks + pedestrian paths + Public square + parks – parkings - waterways – buildings
``` sql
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

### b) CALCUL DE LA DENSITE des pietons en fonction de lequation de leo
* Entrée : taille du quadrillage
* Création des cartes de densités (kernel) – Boutiques, restaurants, metro, tramway 
* Application de l’équation de montreal
* pieton_densite.sql (5 min)

### c) PLACEMENT DES AGENTS
* Sur les tesselate 
* pieton_agents.sql

## 2.3 OISEAUX
### a) Zones ou il est possible de positionner les oiseaux « zones verdures »
* Création de « patés de maison » (table blocks)
* Zone = « patés de maison » – bâtiments – routes – chemins de fer – eau – eglises – parkings – bâtiments des parcs – arbres parc + coupoles arbres de rue
* // A faire : enlever le centre des ronds-points
* // A faire diminuser le temps de ST_difference
* oiseaux_loc.sql (500 sec.)

### b) CALCUL DE LA DENSITE des OISEAUX « PEU AU PIF » 
* Deux fois plus dense dans les parcs que sur les arbres et les îlots urbains.
* oiseaux_densite.sql (5 min)

### c)	PLACEMENT DES AGENTS
* Sur les tesselate 
* oiseaux_agents.sql 

## 2.4	Traffic
* TODO
 
# 3. STEP 2 - Calculation of the sound propagation matrix
## 3.1	Tables RECEPTEUR
* Entrée : buildings_ns.shp
* ICI IL FAUT PASSER SUR L’AUTRE VERSION DE OG
* recepteurs.sql 

## 3.2	Tables sources à 100dB
* Sulate 
* sources.sql 

## 3.3	PropaS
* ICI IL FAUT PASSER SUR L’AUTRE VERSION DE OG
* PropaS.sql

# 4. STEP 3 - Stochastic activation of the sound sources for n iterations of the noise map
## 4.1 fountain
## 4.1 pedestrian
## 4.1 traffic
## 4.1 bird songs

# 5. STEP 4 - Calculation of original sound indicators
## 4.1	Instantanées
* Leq1s.sql 

