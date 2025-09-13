# Region Analysis System

## Purpose
This system provides visualization to examine the city's state, population distribution, resource allocation, and pollution spread.

## Data Storage and Maintenence
### Key Data Structures
`vector<vector<MapObject*>> region;  // Main region grid`

## Functionality
### Zone Representation
   - Residential (R): Population 0-5
   - Commercial (C): Population 0-2
   - Industrial (I): Population 0-3
   - Infrastructure: P (Power Plant), T (Powerline), # (RoadPowerline), - (Road)

### Region Display Methods
1. Basic Region Display
```cpp
void SimCity::displayRegion() {
    // Basic region visualization used at every time step
    // Shows zone types and populations
}
```
2. Final Region Display
```cpp
void SimCity::displayFinalRegion() {
    // Enhanced display with x-axis and y-axis for coordinates
    // Format:
    //     0       1       2   
    //    -----------------------
    // 0 | T       T       T    
    // 1 | T       2       2
}
```
3. Specified Region Display
```cpp
void SimCity::displaySpecifiedRegion(int topLeftY, int topLeftX, 
                                   int bottomRightY, int bottomRightX) {
    // View of selected area using the same method as the final region display
}
```

### Analysis Components
1. Population tracking
2. Resource tracking
3. City status
4. Pollution tracking