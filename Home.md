**High Level Description Page**

**Major Functionality Components:**  
- Residential Zone: [Link to Residential Zone Functionality](Residential Zone Functionality)

- Pollution Functionality: [Link to Pollution Functionality](Pollution Functionality)

- Industrial Zone: [Link to Industrial Zone Functionality](Industrial Zone Functionality)

- Commercial Zone: [Link to Commercial Zone Functionality](Commercial Zone Functionality)

- Analysis File: [Link to Analysis Component](Analysis Component)

- Region file: [Link To Region Functionality](Region Functionality)

**Team Members:** Elisa Arbaiza, Shinji Kato, Kiyana Baghbadrani, Nikki Black

**Description:**
Overall, this simulation can read and parse through a .txt file and a .CSV file, which is then made available to create different maps. An initial map is created, displayed, and used to create smaller maps based on collected information. These are then passed by reference to other function folders and updated based on the parameters of the program requirements. 

**Data Storage:**
The data is stored in vectors of vectors such as string, char, and ints. These can be parsed through bidirectionally. These dynamic arrays allow for creating a matrix-like setup that can be accessed and updated using indexed points. They can also grow and shrink based on the information they take in. They are especially useful for this type of program where the initial program information is unknown. 

**Functionality:**
Seven major functions were created. Region files were created to make an initial map that can be referenced and inherited by all other functions. The residential file has priority in growing the population. Inside this function, we can check adjacent cells for populations, create workers, and pass that information on to the commercial and industrial functions. There the population is updated through functions and passed back by reference to the initial regionLayout. The creation of the industrial function introduces the production of goods as well as the production of pollution. These are based on population. Over each timestep, these functions are called and checked. 
 

**Diagram of Entire System:**
 [annotated-Project1_Design.pdf](uploads/236361dd2e8204d8bc12610de9c39a16/annotated-Project1_Design.pdf)