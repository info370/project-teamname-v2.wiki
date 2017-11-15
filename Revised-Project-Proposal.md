## Project Description
Pedestrian safety and personal crime have always been issues for urban centers, and the city of Seattle is no exception. In particular, there is an enormous population of students at the University of Washington (28% commute by foot, 7% by bike) who commute to and from campus on foot. As members of this population, our decision context focuses around what to do when faced with the decision “What’s the safest route home.” Many options exist for on-foot commuters, including public transit, ridesharing, and walking/biking. The safest option should have the lowest risk of crime, be the most well lit, have signalized crosswalks, and be as low-cost as possible (free is better). Our project will seek to find the optimal combination of these traits. While it may seem obvious that riding in a vehicle would negate many of the risks associated with walking in urban areas, these services cost a nonsignificant amount of time and money to coordinate for the individual, and for a commute that may only span several blocks, there are many cases where walking is the simplest solution. 

The obvious party affected by this decision are the members of the University of Washington who live close enough to campus to consider walking. For our purposes, we will consider close to be within a 3 mile radius of Red Square. In addition, there are other groups who may be affected by an individual’s decision whether to walk, and which route to take. Businesses may suffer revenue if the general area has been labeled as “unsafe” by our analysis. Criminals may gain access to this information and use it to identify common routes pedestrians will take to avoid them. Police may find the data useful for informing decisions about where to station additional officers.

Within the main decision context of individuals choosing the safest route, there are three further questions that can be asked. The first question would be, "What areas are the mostly likely to see the most crime?". The second question would be, "What times are safest for me to travel?". These questions should be asked because the answers can definitely influence the user's decision in that he/she can pick a route that would be based on what areas would be safe at a given point in the day. It can also influence a decision into using a ride sharing app instead of walking if the area the user were in was unsafe or was prone to criminal activity. Our last subgoal would be how would we optimize the following aspects when considering a route: Safety, Cost, Time, and Accessibility or Convenience? 

Answering this question will allow us to create an application that will return the most optimal route for a user to take and whether or not to actually walk on that route depending on time, accessibility, or convenience. In terms of data, we will use data collected by the Seattle Police Department about misdemeanor and felony arrests along with property and violent crime reports in University District. The website typically provides a csv formatted file that anyone can download, so we will parse that data and clean it for our application. We will also use a 60 day crime log provided by the University of Washington Police Department. We may also compile cost logs from ride sharing services such as Uber and Lyft, and finally, we will compile bus stop locations throughout University District.

## Technical Description
Ideally, the final output of our project would be an interactive application capable of calculating and displaying the safest route for a user to take from the university campus to their home. This would most likely be in the form of a web page containing a rendered “Google Maps” element with the suggested path overlaid on top of it. While this sounds fairly simple, we recognize that creating such a project is actually quite complex and may be difficult to finish within 4 to 5 weeks. Between gathering and cleaning our data, drawing meaningful conclusions from it, learning to interface with an existing pathfinding API and actually building the web app, we have quite a few hurdles to clear within a short time period. In anticipation of slower progress, we’ve decided that at the very least we will be presenting a slideshow containing our conclusions about the data we analyze, and at least a single demonstration of how that information may be leveraged to address our decision context.

From what we’ve found so far, the data we gather about criminal incidents and 911 reports is going to all come from a single source, the Seattle Police Department. This may present some concern if the data we have are ultimately incorrect, unreliable, or irrelevant. But after minor investigation we greatly doubt that’s the case. Alternatively, we may be able to gather some information from the U.W. Police Department’s crime logs. If we move forward with analyzing the risk/reward balance of walking versus using a rideshare, gathering data relevant to that may be difficult due to its availability. Similarly, including public transit options like taking the bus may be troublesome for the same reason.

We will conduct our analysis using the Seattle Police’s data as our input, as well as the UW Police’s “60 day crime-log”, correlating time, location, and type of crime to find out when and where crimes are most likely to be commit. Our intended output will be heatmaps of crimes at different times of day, showing hotspots for violent crime such as theft so that civilians can avoid them. We will also likely have, as an output, route options for different times of day, so that civilians can take the “least risky” path to get from point A to point B on UW campus. Relationships we hope to find would be a correlation between time and location, in order to get a probability for crime at a specified location during any given time. In addition, finding out if certain types of crimes are more likely to occur in certain locations during specific times is another relationship we hope to shed light on, as it would help to know if there are areas more prone to violent crime. The expected results are that we find certain “hotspots” for crime, and are able to point civilians away from those locations, allowing us to help people safely navigate campus.

Major challenges we anticipate include finding out how to successfully use the data to suggest routes, as properly mapping a route in connection to safety and distance concerns will likely prove to be a formidable test. In addition, gathering data will take more time than should be necessary, as the 60 day crime-log is in a PDF form, so we must manually pull data from it instead of being able to work with it immediately. We also feel that it may be challenging to create a unique, useful visualization; currently we have “settled” on heatmaps, but that may be too basic to draw anyone’s attention, causing us to fail to assist the public. Finally, we may have to deal with possible social consequences of our findings, as we may impact certain businesses or locations if we pinpoint their areas as being criminal hotspots.

## Logistics
### Tasks, Due Dates, and assignments.
- Identify data sources required for analysis, and collect the data through scraping: Due 11/15
   - UWPD Data: Kinsley and Tyler
   - SPD Data: Govind and Jon
   - City info data: Nathan
- Perform any data cleaning necessary and compile the cleaned data into a database: Due 11/21
   - UWPD Data cleaning: Kinsley and Tyler
   - SPD Data cleaning: Govind and Jon
   - City data cleaning: Nathan
   - Compile data: Entire Team
- Create any exploratory visualizations of the data needed and perform preliminary analysis: Due 11/25
   - Determine features that will be predictive of risk of crime: Govind and Tyler
   - Explore models that can classify coordinates in a 2D space: Nathan and Jon
   - Fit a model that can classify crime-prone areas: Kinsley
- Create initial “heat map” of riskier areas in city: Due 11/28
   - Creation of map, visuals, and other “front-end” elements: Nathan and Jon
   - Importing and usage of data, other “back-end” elements: Govind, Tyler, and Kinsley
   - If time, begin creation of path-determination algorithm: Anyone available
- Prepare mockups of the final artifact: Due 11/29
   - Brainstorming: Entire Team
   - Sketch/InVision of design: Nathan and Jon
- Plan and prepare presentation: Due 12/3
   - Make slides: Kinsley
   - Practice and Rehearse for presentation: Govind and Tyler
- Complete final artifact: Due 12/8
   - Final artifact, stage 1(Backup deliverable: Functionality attached to map)
       - Apply model to set of waypoints for a given A to B path
           - “Finding of path”, drawing of path on map: Jon and Nathan
       - Report the ‘risk factor’ from the model for waypoints that are significantly at risk
           - Creation and integration of model: Kinsley, Tyler, Govind
    - Final artifact, stage 2 (Final deliverable: Working application/webpage)
           - Use the model to iteratively exclude waypoints and calculate new paths until the risk factor for each waypoint is below a threshold: All team members 

## Risks
This project has the potential to be quite huge and complex. It is possible that our proposed final artifact exceeds the scope of a quarter, as it is rather ambitious and may require a fair deal of technical knowledge. To mitigate the risk of not having a final artifact at the end of the project sprint, we have introduced the intermediate step of creating exploratory visualizations and performing analysis with the data. This in itself could be presented as the final product, as it will provide insights in regards to potential crime hotspots and might suggest trends. The only part this would not capture of the proposed artifact is the automated route suggestion based on our research.

