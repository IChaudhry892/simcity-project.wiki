# Pollution System

## Purpose
This system manages industrial impact across the city, tracking pollution generation and spread from industrial zones and other sources.

## Data Storage and Maintenence
### Pollution Tracking
- Each MapObject contains a pollution level
- Pollution spreads across adjacent cells at a rate of 1 less unit of pollution per cell away from the source
- Industrial zones are the initial pollution sources

### Key Data Structures
```cpp
class MapObject {
protected:
    int pollution;    // Pollution level for each cell
public:
    virtual int getPollution() const;
    virtual void setPollution(int amount);
};
```

### Pollution Distribution
- Stored in individual cell objects
- Initial state created based on the final region state
- Pollution starts in industrial zones and spreads 3 times

## Functionality
### Pollution Display
```cpp
void SimCity::displayRegionPollution() {
    cout << "Region Pollution Map:" << endl;
    for (int i = 0; i < region.size(); i++) {
        for (int j = 0; j < region[i].size(); j++) {
            MapObject* cell = region[i][j];
            if (cell != nullptr) {
                cout << cell->getType() << "(" 
                     << cell->getPollution() << ")\t";
            }
        }
        cout << endl;
    }
}
```
```cpp
void SimCity::displaySpecifiedPollution(int topLeftY, int topLeftX, 
                                      int bottomRightY, int bottomRightX) {
    // Displays pollution levels for a specific region area
}
```

### Pollution Spread
```cpp
void SimCity::spreadPollution(){
    // Modifies region's pollution levels to create an initial pollution state
    // Spreads pollution over 3 iterations
}
```

### Visualization
1. Full Region View
   - Shows pollution levels for the entire city map
   - Format: CellType(PollutionLevel)
   - Displays total pollution of the entire city
2. Specified Region Analysis
   - Shows pollution levels for the specified region map
   - Format: CellType(PollutionLevel)
   - Displays total pollution of the specified region