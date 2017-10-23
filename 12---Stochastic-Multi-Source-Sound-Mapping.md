# 1. Introduction
In this tutorial, we will create multi-source sound maps from the framework described in Aumond et al., 2017.
The sound maps are built on the open-source GIS software [OrbisGIS](http://orbisgis.org), based on the free databases Open Street Map and Geofabrik.

In the given example, the sources of interest are fountains, human voices, bird songs and road traffic. However, if necessary the modelling can be extend to any other source of interest.  
>**Contact: pierre.aumond@ifsttar.fr**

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
    - [4.4. TRAFFIC](#44-traffic)
        - [4.4.1. a) Locate cars point sources](#441-a-locate-cars-point-sources)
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