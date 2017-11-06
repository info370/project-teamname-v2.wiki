## Project Description
Pedestrian safety and personal crime have always been issues for urban centers, and the city of Seattle is no exception. In particular, there is an enormous population of students at the University of Washington who commute to and from campus on foot. As members of this population, our decision context focuses around what to do when faced with the decision “What’s the safest route home.” Many options exist for on-foot commuters, including public transit, ridesharing, and walking/biking. The best option should have the lowest risk of crime, and  be as low-cost as possible (free is better). While it may seem obvious that riding in a vehicle would negate many of the risks associated with walking in urban areas, these services cost a nonsignificant amount of time and money to coordinate for the individual, and for a commute that may only span several blocks, there are many cases where walking is the simplest solution. The obvious party affected by this decision are the members of the University of Washington who live close enough to campus to consider walking. In addition, there are other groups who may be affected by an individual’s decision whether to walk, and which route to take. Businesses may suffer revenue if the general area has been labeled as “unsafe” by our analysis. Criminals may gain access to this information and use it to identify common routes pedestrians will take to avoid them. Police may find the data useful for informing decisions about where to station additional officers.
 
Govind's part HERE:

## Technical Description

Tyler's part HERE:

We will conduct our analysis using the Seattle Police’s data as our input, as well as the UW Police’s “60 day crime-log”, correlating time, location, and type of crime to find out when and where crimes are most likely to be commit. Our intended output will be heatmaps of crimes at different times of day, showing hotspots for violent crime such as theft so that civilians can avoid them. We will also likely have, as an output, route options for different times of day, so that civilians can take the “least risky” path to get from point A to point B on UW campus. Relationships we hope to find would be a correlation between time and location, in order to get a probability for crime at a specified location during any given time. In addition, finding out if certain types of crimes are more likely to occur in certain locations during specific times is another relationship we hope to shed light on, as it would help to know if there are areas more prone to violent crime. The expected results are that we find certain “hotspots” for crime, and are able to point civilians away from those locations, allowing us to help people safely navigate campus.

Major challenges we anticipate include finding out how to successfully use the data to suggest routes, as properly mapping a route in connection to safety and distance concerns will likely prove to be a formidable test. In addition, gathering data will take more time than should be necessary, as the 60 day crime-log is in a PDF form, so we must manually pull data from it instead of being able to work with it immediately. We also feel that it may be challenging to create a unique, useful visualization; currently we have “settled” on heatmaps, but that may be too basic to draw anyone’s attention, causing us to fail to assist the public. Finally, we may have to deal with possible social consequences of our findings, as we may impact certain businesses or locations if we pinpoint their areas as being criminal hotspots.

## Logistics

### Tasks and Due Dates
* Identify data sources required for analysis, and collect the data through scraping: Due 11/15
* Perform any data cleaning necessary and compile the cleaned data into a database: Due 11/25
* Create any exploratory visualizations of the data needed and perform preliminary analysis: Due 11/29
* Prepare mockups of the final artifact: Due 12/3
* Plan and prepare presentation: Due 12/3
* Complete final artifact: Due 12/8

### Assignments
Below is a breakdown of responsibilities for each team member. These are not explicitly task based assignments, but rather based on the type of work for each task listed above.
* Govind: API research & Backend development
* Jon: Gather additional data sources & frontend development
* Kinsley: Data cleaning, manipulation & management, & data API
* Nathan: Data scraping & frontend development
* Tyler: API research & Backend development

### Risks
This project has the potential to be quite huge and complex. It is possible that our proposed final artifact exceeds the scope of a quarter, as it is rather ambitious and may require a fair deal of technical knowledge. To mitigate the risk of not having a final artifact at the end of the project sprint, we have introduced the intermediate step of creating exploratory visualizations and performing analysis with the data. This in itself could be presented as the final product, as it will provide insights in regards to potential crime hotspots and might suggest trends. The only part this would not capture of the proposed artifact is the automated route suggestion based on our research.
