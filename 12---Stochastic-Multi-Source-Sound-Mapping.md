# Introduction

In this tutorial, we will create multi-source sound maps from the framework described in Aumond et al., 2017.

# 1. Prepare data
## 1.1 Import geographic database from geofabrik
* Import geofabrik database shapefiles from [http://download.geofabrik.de/europe/france/pays-de-la-loire-latest-free.shp.zip](http://download.geofabrik.de/europe/france/pays-de-la-loire-latest-free.shp.zip)
## 1.2 Import to OrbisGis and fence the data 
* Import geofabrik database folder (gis.osm.*.shp) in OrbisGis v.>5.0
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
## 1.2 Mettre dans le format de coordonnes voulu
* Transformer du WGS84 (4326) en lambert 93 par exemple (2154)
* Coords.sql (3 sec.)

``` sql
drop table NATURAL_A_NS if exists;
Create table NATURAL_A_NS as select ST_TRANSFORM(ST_SETSRID(THE_GEOM, 4326), 2154) the_geom, OSM_ID, CODE, FCLASS, NAME from "NATURAL_A_GEOF";

drop table NATURAL_NS if exists;
Create table NATURAL_NS as select ST_TRANSFORM(ST_SETSRID(THE_GEOM, 4326), 2154) the_geom, PK, CODE, FCLASS, NAME, OSM_ID from "NATURAL_FREE_GEOF";
```
 
# 2. STEP 1 - Positionner + densite les sources sonores
## 2.1	Fountain
* Positionnement des fontaines sauf fontaines wallace (eau potable)
* Fontaine_loc.sql (3 sec.)

## 2.2 Pedestrians
### a) Zones ou il est possible de positionner les pietons « zones marchables »
* Création de trottoirs: Zone = Trottoirs + Places – parkings +parcs – eau – bâtiments 
* //TODO : enlever le centre des ronds points
* pieton_loc.sql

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
 
# 3. STEP 2 - CREER LA MATRICE DE PROPA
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

# 4. STEP 3 - Sound power emission
## 4.1 fountain
## 4.1 pedestrian
## 4.1 traffic
## 4.1 bird songs

# 5. STEP 4 - SORTIR DES CARTES DE NIVEAU SONORES
## 4.1	Instantanées
* Leq1s.sql 

