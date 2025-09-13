# Industrial Zone System

## Purpose
This system manages the growth of industrial zones in the city. It generates goods for commercial zones while requiring workers and producing pollution.

## Data Storage and Maintenence
### Class Structure
   ```cpp
   class IndustrialZone : public Zone {
       char type;        // 'I' for Industrial - Inherits from MapObject class
       int pollution;    // Tracks pollution level - Inherits from MapObject class
       int population;   // Range: 0-3 - Inherits from Zone class
   };
   ```

### Population/Resource Management
- Population levels: 0 to 3
- Population growth produces 1 good and consumes 2 workers
- Generates pollution equal to population

### Growth Requirements Storage
- Adjacent cell population counts
- Powerline connectivity status
- Available workers count

## Functionality
### Growth Evaluation
An industrial zone evaluates growth based on these rules:
   ```cpp
   if (population == 0 && (PowerlineAdjacent || adjPop1 >= 1) && 
       availableWorkers >= 2) {
       newPopulation = 1;
       city.updateAvailableWorkers(-2);
   } else if (population == 1 && adjPop1 >= 2 && availableWorkers >= 2) {
       newPopulation = 2;
       city.updateAvailableWorkers(-2);
   } else if (population == 2 && adjPop2 >= 4 && availableWorkers >= 2) {
       newPopulation = 3;
       city.updateAvailableWorkers(-2);
   }
   ```

### Growth Requirements
1. Level 0 -> 1:
   - Power access or 1+ adjacent population
   - 2 available workers
2. Level 1 -> 2:
   - 2+ adjacent cells with a population ≥ 1
   - 2 available workers
3. Level 2 -> 3:
   - 4+ adjacent cells with a population ≥ 2
   - 2 available workers

### Display Representation in Region Map
- Empty zone: 'I'
- Populated zone: Population value (1-3)