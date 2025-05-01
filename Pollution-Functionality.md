**_Team Member: Kiyana Baghbadrani_**

**Overview**

The Pollution Functionality in this project simulates the spread of pollution from industrial zones to surrounding areas. It ensures that pollution expands logically within the city grid while avoiding obstacles and boundaries.

**Implementation Details**

The pollution system is implemented through the Pollution class, which includes the following key components:

**pollutionMap**: A `multimap<int, int>` that tracks polluted locations.

**spreadPollution()**: This function spreads pollution from industrial zones to adjacent empty areas ('-').

**How It Works**

The function iterates through all industrial zones identified in the city map.

For each industrial zone, it checks its eight surrounding cells.

If a neighboring cell is empty ('-'), it gets converted into a polluted area.

The function ensures pollution does not spread out of bounds of the city map.

The polluted locations are recorded in pollutionMap.

**Example**

Consider a small section of the city grid before and after pollution spread:

Before:

```
- - I - -
- - - - -
- - - - -
```

After:

```
P P I P P
P - - - P
P - - - P
```

Where `I` represents an industrial zone and `P` represents polluted areas.

**Key Considerations**

Pollution only spreads to empty spaces and does not overwrite other zones.

The system can be extended to decay pollution over time for a more dynamic simulation.

Optimization techniques can be applied to efficiently process large city grids.

**Conclusion**

The pollution functionality provides a realistic way to simulate the environmental impact of industrial zones in a city simulation, making it a crucial component of the overall project.