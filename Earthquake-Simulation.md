# Earthquake Feature
The earthquake simulation is a new feature in Project 2 that introduces natural disasters into the city. Each time step (representing one year), there is a small random chance of an earthquake occurring, with the likelihood of occurrence depending on the earthquake’s magnitude. An earthquake can only occur once per simulation. The probability of each earthquake magnitude was based on USGS data on earthquake probabilities in Los Angeles and San Francisco over a 30-year period.

Using these 30-year probabilities, annual probabilities for each earthquake magnitude were derived using the formula:

**Annual Probability = 1 – (1 – P)^1/30**

where **P** is the 30-year probability. To increase the chance of an earthquake occurring within the simulation timeframe, each calculated annual probability was multiplied by 5. Additionally, a magnitude 9.5 earthquake with a 3% chance per time step was included to represent a catastrophic event that destroys the entire city and ends the simulation. Higher magnitudes have a larger radius of effect.

## Magnitude Probabilities per Time Step:
- **Magnitude 6.7:** 15.0% chance; 3x3 radius
- **Magnitude 7.0:** 10.2% chance; 5x5 radius
- **Magnitude 7.5:** 6.1% chance; 7x7 radius
- **Magnitude 9.5:** 3% chance; affects entire city

## Earthquake Impact on Zones:
When an earthquake occurs, zones within the affected radius become temporarily non-functional, with the duration depending on the earthquake’s magnitude. The population in affected zones is also reduced based on magnitude:
- **Magnitude 6.7:** Population reduced by 1;  zone non-functional for 1 time step
- **Magnitude 7.0:** Population reduced by 2;  zone non-functional for 2 time steps
- **Magnitude 7.5:** Population reduced by 3;  zone non-functional for 3 time steps
- **Magnitude 9.5:** City destroyed, simulation ends

This feature introduces realism into the simulation by modeling the impact of earthquakes on city development and resource production/availability.

## Earthquake Diagram/UML Explanation
<img width="1222" height="1622" alt="2110Project2 drawio" src="https://github.com/user-attachments/assets/4c8eb8f6-c6b9-439d-8188-4a49e980ff06" />


### Explanation

#### **Start Node**
- Indicates the start of the earthquake simulation in the current time step.

#### **Step 1: Check for Previous Earthquake**
- **Yes** → Go to the “End” node.
- **No** → Continue to the next step.

#### **Step 2: Generate Random Number**
- Generate a random number between 0 and 100.

#### **Step 3: Determine Earthquake Magnitude**
- **Number ≤ 3.0** → Magnitude 9.5 → Destroy city and go to the “End” node.
- **Number ≤ 9.1** → Magnitude 7.5.
- **Number ≤ 19.3** → Magnitude 7.0.
- **Number ≤ 34.3** → Magnitude 6.7.
- **Number > 34.3** → Go to the “End” node.

#### **Step 4: Select Earthquake Center**
- Generate random center (row, column).

#### **Step 5: Apply Earthquake Effects**
- Apply earthquake effects to the city based on its magnitude.

#### **Step 6: End Earthquake Simulation**
- After the earthquake effects are applied, go to the “End” node. No further earthquakes will occur in the simulation.