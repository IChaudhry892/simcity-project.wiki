# SimCity Project Overview

## Introduction
SimCity is a text-based city simulation that models urban development through different types of zones (Residential, Commercial, and Industrial) and manages resources like workers, goods, and pollution. The simulation runs in time steps and allows users to analyze city growth and development.

## Major Components
1. [**Configuration and Initialization**](configuration-and-initialization)
   - Handles reading configuration files and setting up the initial region state
   - Manages the basic simulation parameters and region layout
2. [**Residential Zone Functionality**](residential-zone-functionality)
   - Manages residential development with population growth up to 5 per zone
   - Provides workers for commercial and industrial zones
3. [**Industrial Zone Functionality**](industrial-zone-functionality)
   - Manages industrial development with population growth up to 3 per zone
   - Requires workers to grow
   - Produces goods for commercial zones and generates pollution
4. [**Commercial Zone Functionality**](commercial-zone-functionality)
   - Manages commercial development with population growth up to 2 per zone
   - Requires workers and goods to grow
5. [**Pollution Functionality**](pollution-functionality)
   - Tracks and spreads pollution across the region
6. [**Region Analysis**](region-analysis)
   - Provides detailed analysis of the whole region and a user-specified region
   - Generates population and pollution reports
7. [**Earthquake Simulation**](earthquake-simulation)
   - Simulates natural disaster simulation
   - Reduces population of affected zones
   - Temporarily disables zones to limit growth after an earthquake

## System Diagram 
<img width="1062" height="1682" alt="Project2Design.drawio" src="https://github.com/user-attachments/assets/4b6be33e-1eae-484e-8f2a-d0692b01d4bc" />
<img width="811" height="381" alt="SimCity_Diagram_1" src="https://github.com/user-attachments/assets/d93e720e-5d85-4142-976a-4eb63fb60c5c" />
<img width="701" height="651" alt="SimCity_Diagram_2" src="https://github.com/user-attachments/assets/2be59702-8f5e-400b-89c1-c8c897926d84" />


### Key Data Structures
1. Region Grid: 2D vector of MapObject pointers (`std::vector<std::vector<MapObject*>> region`) in the SimCity class
   - Stores all city cells and their states
   - Uses inheritance polymorphism for different MapObject types
2. City MapObjects
   - Parent class: MapObject
   - Derived classes: Road, PowerPlant, Powerline, RoadPowerline
3. Zones
   - Parent class: MapObject
   - Derived classes: Zone -> ResidentialZone, IndustrialZone, CommercialZone

### Resource Management
- Workers: Tracked through (`availableWorkers`) in the SimCity class
- Goods: Tracked through (`availableGoods`) in the SimCity class
- Population: Stored in every derived Zone class
- Pollution: Stored in every derived MapObject class