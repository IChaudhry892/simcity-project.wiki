# Configuration and Initialization System

## Purpose
This system is responsible for setting up the simulation by reading input files (config.txt and region.csv) and creating the initial city layout. 

## Data Storage and Maintenence
### Key Data Structures
1. Configuration Parameters:
   ```cpp
   std::string regionFile;
   int timeLimit;
   int refreshRate;

2. Region Layout:
   ```cpp
   std::vector<std::vector<char>> regionLayout;
   std::vector<std::vector<MapObject*>> region;

3. Resource Counters:
   ```cpp
   int availableWorkers;
   int availableGoods;

### Data Organization
 - Configuration parameters and resource counters are stored as class members in the SimCity class
 - The initial region layout is read from region.csv as characters and then converted to object instances
 - The region is stored as a 2D Vector of MapObject pointers, allowing polymorphic behavior for different zone MapObject and Zone types

## Functionality
### Configuration - config file
   ```cpp
   bool SimCity::readConfigFile() {
       // Reads configuration file containing:
       // - Region Layout file path
       // - Time Limit
       // - Refresh Rate
   }
   ```

### Configuration - region file
   ```cpp
   bool SimCity::readRegionInitial() {
       // Reads region file containing region layout
       // Stores in regionLayout
   }
   ```

### Region Initialization
   ```cpp
   std::vector<std::vector<MapObject*>> SimCity::initializeRegion() {
       // Converts characters to corresponding objects:
       // 'R' → ResidentialZone
       // 'I' → IndustrialZone
       // 'C' → CommercialZone
       // '-' → Road
       // 'T' → Powerline
       // '#' → RoadPowerline
       // 'P' → PowerPlant
       // Stores in region
   }
   ```

### Simulation Initialization
1. Resource counters are initialized by SimCity constructor
2. Read configuration file
3. Validate configuration parameters
4. Read region layout file
5. Create object instances based on layout
6. Display initial state