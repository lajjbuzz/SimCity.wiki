 **Team Member** 

Elisa Arbaiza

**Purpose of Component**

The residential zone files handle the scenarios that residential zones may face during the simulation. Two functions are used to check the adjacency of the cell. 

**How Data is Stored and Maintained**

The "isAdjacentToPower" function checks if the cell is adjacent to a powerline. The function returns false if the adjacent cell is not “T” or “#.”

The " countAdjacentPopulation " function is used to check if the cell is adjacent to a population number. The function returns the adjacent population number. 

**Functionality for Component**

The “simulateResidentialGrowth” function runs the different scenarios and updates the population number. 

- The first if statement takes care of the scenario where the cell population is 0 and is adjacent to a powerline. The cell population increases by 1.

- The second else-if statement takes care of the scenario where the cell population is 0 and is adjacent to at least one cell with a population of at least 1. The cell population increases by 1.

- The third else-if statement takes care of the scenario where the cell population is 1 and is adjacent to at least two cells with a population of at least 1. The cell population increases by 1. 

- The fourth else-if statement takes care of the scenario where the cell population is 2 and is adjacent to at least four cells with a population of at least 2. The cell population increases by 1. 

- The fifth else-if statement takes care of the scenario where the cell population is 3 and is adjacent to at least six cells with a population of at least 3. The cell population increases by 1. 

- The sixth else-if statement takes care of the scenario where the cell population is 4 and is adjacent to at least eight cells with a population of at least 4. The cell population increases by 1.