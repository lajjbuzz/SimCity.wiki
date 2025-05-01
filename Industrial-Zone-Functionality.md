**_Team Member: Kiyana Baghbadrani_**

**Overview**

The Industrial Zone Functionality is responsible for managing industrial areas within the city grid. Industrial zones contribute to economic growth by generating jobs and production, but they also introduce environmental consequences such as pollution.

**Implementation Details**

The industrial system is managed through the Industrial class, which includes the following key components:

**industrialZones:** A `multimap<int, int>` storing the coordinates of industrial areas.

**generateIndustry():** Function responsible for placing industrial zones in the city map based on predefined conditions.

**updateIndustry():** Manages changes to industrial zones, including expansion and interaction with pollution.

**How It Works**

The function identifies suitable locations for industrial zones.

Industrial zones are placed in the city grid and recorded in industrialZones.

The system interacts with the pollution module, ensuring that industrial zones contribute to pollution spread.

If the city expands, the function may allow industrial zones to grow into nearby available spaces.

**Example**

Consider a small section of the city grid before and after industrial zones are added:

Before:

```
- - - - -
- - - - -
- - - - -
```

After:
```
- I I - -
- I - - -
- - - - -
```
Where `I` represents an industrial zone.

**Key Considerations**

Industrial zones are placed based on economic factors and zoning rules.

They interact with the pollution system, affecting nearby areas.

The system can be expanded to include industry levels (e.g., small factories vs. large plants).

**Conclusion**

The industrial zone functionality plays a crucial role in city simulation by enabling economic activity while balancing environmental effects. It can be enhanced with additional factors such as worker demand and industry specialization.