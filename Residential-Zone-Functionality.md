# Residential Zone System

## Purpose
This system manages residential zones in the city. It's responsible for residential population growth and the generation of workers for commercial and industrial zones.

## Data Storage and Maintenence
### Class Structure
   ```cpp
   class ResidentialZone : public Zone {
       char type;        // 'R' for Residential - Inherits from MapObject class
       int pollution;    // Tracks pollution level - Inherits from MapObject class
       int population;   // Range: 0-5 - Inherits from Zone class
   };
   ```

### Population Management
- Population levels: 0 to 5
- Population growth produces 1 worker

### Growth Requirements Storage
- Adjacent cell population counts
- Powerline connectivity status

## Functionality
### Growth Evaluation
A residential zone evaluates growth based on these rules:
   ```cpp
   if (population == 0 && (PowerlineAdjacent || adjPop1 >= 1)) {
       newPopulation = 1;
   } else if (population == 1 && adjPop1 >= 2) {
       newPopulation = 2;
   } else if (population == 2 && adjPop2 >= 4) {
       newPopulation = 3;
   } else if (population == 3 && adjPop3 >= 6) {
       newPopulation = 4;
   } else if (population == 4 && adjPop4 >= 8) {
       newPopulation = 5;
   }
   ```

### Growth Requirements
1. Level 0 -> 1: Power access or 1+ adjacent population
2. Level 1 -> 2: 2+ adjacent cells with a population ≥ 1
3. Level 2 -> 3: 4+ adjacent cells with a population ≥ 2
4. Level 3 -> 4: 6+ adjacent cells with a population ≥ 3
5. Level 4 -> 5: 8+ adjacent cells with a population ≥ 4

### Display Representation in Region Map
- Empty zone: 'R'
- Populated zone: Population value (1-5)