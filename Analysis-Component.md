**Team Member:** Shinji Kato

**Purpose of the Component**
The Analysis component is responsible for outputting simulation results in a user-friendly format. Its primary role is to help users observe how the city evolves over time by printing the state of the map, population distributions, available resources, pollution levels, and regional statistics.

This component enhances the transparency and understandability of the simulation by producing both numerical and visual output. Additionally, it allows the user to select a specific rectangular region to analyze in detail, providing useful feedback for localized evaluation.

**Data Handling**
This component is stateless—it does not store data internally. Instead, it receives the following from the simulation:
- zoneMap (vector<vector<char>>) – shows zone types (e.g., R, C, I)
- popMap (vector<vector<int>>) – holds population numbers
- pollutionMap (vector<vector<int>>) – tracks pollution values

**Key Functions**
- printInitialMap() – shows the starting map
- printStepInfo() – shows timestep stats (workers, goods)
- printMapWithPopulation() – overlays population on the map
- printFinalMap() – shows the final zone map
- summarizeZones() – counts zone types
- summarizePopulation() – totals population per zone type
- summarizePollution() – totals all pollution
- analyzeArea() – lets the user select a region and view local stats 
- totalPopulation() – helps detect if simulation should continue