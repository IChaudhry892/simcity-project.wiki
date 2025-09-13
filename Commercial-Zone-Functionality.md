# Commercial Zone System

## Purpose
This system manages commercial development in the city. It requires both goods and workers to grow, creating a dynamic relationship between residential and industrial zones.

## Data Storage and Maintenence
### Class Structure
   ```cpp
   class CommercialZone : public Zone {
       char type;        // 'C' for Commercial - Inherits from MapObject class
       int pollution;    // Tracks pollution level - Inherits from MapObject class
       int population;   // Range: 0-2 - Inherits from Zone class
   };
   ```

### Population/Resource Management
- Population levels: 0 to 2
- Population growth consumes 1 good and 1 worker

### Growth Requirements Storage
- Adjacent cell population counts
- Powerline connectivity status
- Available workers count
- Available goods count

## Functionality
### Growth Evaluation
A commercial zone evaluates growth based on these rules:
   ```cpp
   if (population == 0 && (PowerlineAdjacent || adjPop1 >= 1) && 
       availableWorkers >= 1 && availableGoods >= 1) {
       newPopulation = 1;
       city.updateAvailableWorkers(-1);
       city.updateAvailableGoods(-1);
   } else if (population == 1 && adjPop1 >= 2 && 
              availableWorkers >= 1 && availableGoods >= 1) {
       newPopulation = 2;
       city.updateAvailableWorkers(-1);
       city.updateAvailableGoods(-1);
   }
   ```

### Growth Requirements
1. Level 0 -> 1:
   - Power access or 1+ adjacent population
   - 1 available worker
   - 1 available good
2. Level 1 -> 2:
   - 2+ adjacent cells with a population ≥ 1
   - 1 available worker
   - 1 available good

### Display Representation in Region Map
- Empty zone: 'C'
- Populated zone: Population value (1-2)