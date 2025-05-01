**Team Member:** Nikki Black

**Description:**

The region is a class type that creates five different functions inside. We can access the file initially and create the region map. As well as display the regionmap.

**Data Storage:**

This data is stored in variables passed by inheritance to the main function to be referenced by the other program components. There are vectors of vectors that are initialized once the file is opened. This allows zones to be created based on rules and an easy way to iterate and display regions.  

**Functionality:**

getRegion is the function that can readin the file name from the user in main and open the file. If it is inaccessible, then an error is returned. If it is opened, then the regionMap is created. The information is passed to the display region to be output in the main for the initial display requirement at timestep 0;
CreateRegionsMaps creates smaller vectors that are assigned based on the information read from the vector created in getRegion. 
This information can then be inherited by the main or any other function files that require access to the zones through the getCharMap call.