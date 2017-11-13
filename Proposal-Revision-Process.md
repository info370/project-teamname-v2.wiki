# Project Proposal Revisions
## Feedback Evaluation
TODO: Create a new page in your wiki titled "Proposal Revision Process" and synthesize all the feedback you received. Try to capture and draw connections across all of the feedback you received, even if you don't initially believe that you will find the feedback useful.

For ease of access, all feedback we received has been included below.
#### CUPS
###### Project Description:
- as you mentioned, a large scope requires sub goals in case you don't complete the initial plan, maybe elaborate on exactly what the deliverables for subgoals would be
- "Safety, Cost, Time, and Accessibility or Convenience?" If you don't have enough time to complete all of these optimizations, I suggest narrowing down to which optimizations are most feasible

###### Techical Description:
- well planned, ensure that you work with the pathfinding API well before due date perhaps to determine feasibility in 4 to 5 weeks if you continue with your scope

###### Logistics:
- tasks and due dates, if you decide to go with your preliminary analysis instead of full scope, add additional components that you can complete between the preliminary analysis time and the due date, to add some more complexity but not all the way to your full scope

##### Key Takeaways
- Project scope is large. Introduce additional subgoal deliverables.
- Additional due dates to assist with above point, though execution is well planned.
- API knowledge.
- "Safety, Cost, Time, and Accessibility or Convenience?" Focus on one.

#### DataPlus
Obviously, you all realize that the scope of which you are going for is quite large and have put into place a safety net of just at least completing "the intermediate step of creating exploratory visualizations and performing analysis with the data". Now the concept you have is phenomenal and if executed properly could not only be a very successful with UW students but with tourists as well. One suggestion that I have is to possibly redefine your overall goal so that it's not a complete application that answers all of the three questions but one that perfectly answers the first question of if the area where one is standing is safe. Answering the first question might be much more feasible within this quarter and then the next question would be simply answered based on a quick query of the persons time and coordinates to see if that area is safe or not at that time. Then, if you still have time, you can alter your goal once again and answer the third question, tho that would be the hardest to do. That way not only do you accomplish your goals within the class's timeframe but you wouldn't feel discoured if you didn't complete your initial goal even though you knew it might not work. Basically, I'm saying that you should discuss the other two questions until you complete the first one as to not cause discouragement. Otherwise, the proposal was well laid out and I wanted to also mention that using hotspots to convey areas of higher crime rates is a great choice as it will be very effective and easy to understand.

##### Key Takeaways
- Decision Context is awesome, can be useful for UW students and tourists as well. 
- Project scope is large
- Simplify app to answer one question well as opposed to 3 with reduced exactness.


#### Team Awesome Part II: The Rise of Suraj
It sounds like your 370 project is going to be a lot of work with building an app and all. Are you already familiar with working with these APIs and do you know how you would be able to use them in conjunction with your data? Perhaps you should consider other stopping points, like making your own API for other people to work on top of.

With a 60 day log, it seems like you would be making a more static map that might not account for things like the timing of incidents and other environmental factors.

Maybe you would find it interesting to use Twitter data and identify dangerous places in a more dynamic and real time way.

##### Key Takeaways
- Large amount of work to build an app.
- Introduce alternate stopping points.
- API knowledge.

#### Fragile Families
You are aware that your scope is pretty daunting, so I would try to center around a particular decision context that can be achieved during the quarter. Your proposal seems like you are going in a direction and feel like you will just figure out what you will end up turning in when the time comes. I would recommend writing about something small, and then if you have more time or that small thing leads to another, pursue that, instead of trying to cover every base and picking pieces from each as your final artifact.

I think your data set is very interesting and I think your artifact will be useful. See if you can see when these crimes occur and if that data changes the route that the user should take (if they are walking home at 10pm vs 2am).

Overall your description is detailed and answers just about every question that needed to be answered.

##### Key Takeaways
- Project scope is "pretty daunting"
- Shrink size and expand as time allows.
- Data is compelling, and final artifact seems useful

#### JAAKT
###### Decision Context
I think you guys really understand the decision you are trying to inform, and the potential consequences of your project findings. When defining the most optimal route, it may also be interesting to take into account “safe areas” (i.e. well lit or public streets, locations near emergency telephones, etc.) into your calculation. As avoiding “crime” areas does not necessarily mean the path is “safe.” How you go about defining and optimizing “safety” will be a big aspect of your project. This is just an idea to consider.

###### Technical Feasibility
I would agree with your concerns that your project may be too large for the scope and duration of this class. Doing your analysis, creating heatmaps/visualizations, and working with Google Maps and pathfinding APIs is quite a lot to take on, with a lot of technical effort and learning. However, I think you guys understand this risk and have plans in place to mitigate it.

If you do end up doing the automated route suggestion, I found this stackoverflow thread that may be useful: https://stackoverflow.com/questions/2440967/blacklisting-specific-roads-from-google-maps-mapquest
It seems that the Google Maps API does not currently have a functionality for avoiding specific locations. But someone was able to find a workaround of avoiding a road, by iterating all paths that do not contain that road. This could be a potential piece in your model, if avoiding “risk” areas is how the suggested “safest route” will be generated. You can also generate “safe” routes, by adding additional points/destination to the directions, in order to force the path away from “risk” areas.

Overall, really thorough and well-written proposal. I am excited to see the final product of your project.

##### Key Takeaways
- Define safe.
- How we optimize safety is crucial.
- Proposal seems thorough in most areas, risks are mitigated

#### Data Seance
###### Project Description
- your decision context is strong, and I like how you've honed in on one target audience.
- I feel like you kind of jumped into some higher level negative impacts of your analysis.
- "What time of night would be the safest for me to travel?" <-- maybe generalize this to time broadly?
- if you are going to focus at night time, then change the way you are presenting your proposal
- "Our last subgoal would be how would we optimize the following aspects when considering a route: Safety, Cost, Time, and Accessibility or Convenience?" <-- I feel like this is more of a technical description or way of approaching modeling.
- "create an application" <-- maybe outside of the scope of this class?

###### Technical Description
- You addressed the previous issue I had, so maybe move introducing the idea to here.
- I think you've well explored the potential data sources, and hurdles you will have to face.
- Maybe look to other places and see if you can apply different data to this same place?
- Explore research that's already been done in this problem space?

###### Logistics 
- Your due dates are clear, but maybe include some time for modeling
- Good idea for putting a visualization milestone in so you have some visual progress of what you've done.

##### Key Takeaways
- generalize time
- application outside scope of class?
- different data to apply
- Decision context is strong and target audience is well defined

#### ES3
My main question after reading your proposal is what specific area your project will cover. At some point, students live far enough away that they won't be walking home - you should define the borders of your target area. I'm also curious how you'll weight different aspects of the crime incidents to create a heat map, such as frequency, severity, number of people involved, etc.

##### Key Takeaways
- define the area we will cover
- how will we define aspects of crime incidents.

#### Greg's Feedback
##### Project Description
- Any other crime log information would be very good to have, besides arrests. Especially to get any seasonal trends.
- One challenge here is that it is hard to account for the level of foot traffic in an area. For example, there might be a very dangerous part of UDistrict, where if you walk there, you always get robbed - but no one almost ever walks there, so there are few reported crimes. On the other extreme, a relatively safe area might be traversed by everyone, so even with a low crime rate, the absolute number of incidents is high. You might be able to use a prior distribution here for foot traffic and subjectively set it for different areas.
- Might be an api for [compiling bus locations] with google maps.

##### Technical Description
- Try to meet with UWPD - walk to their office - and talk about getting this data for this purpose, in some form Having a mock up application may help make them more interested.
- Maybe also consider using data like "well lit or not" and other factors traditionally seen to correlate with crime / conventional wisdom. You could make that part of your model.

##### Logistics
- Should add more details here to estimate feasibility. Tasks are above but not with the timing information.
- Flesh out details here and make the tasks more concrete - for example, with what datasets and assign tasks to specific team members / sets of them. Without this it is hard to evaluate the feasibility of the project. The points in the plan you have are good - keep them - but make them concrete and describe how you will do each one.
- Start creating routing application as mobile app or mobile website, just use google maps to do the directions without modification. See if there is an open source app you can leverage.
- My recommendation on ordering of tasks here: 1) make a map of incidents. 2) make a model of incidents by area, leaving some data out for validation (given area, predict crime rate) 3) try different aggregations for spatial data (eg street vs. block, etc), to define the "areas" for the map in 2).

##### Key Takeaways
- Decision Context is strong.
- Some logistics/data may be difficult to compile, recommendation is to go to UWPD to see how data can be compiled.
- Data compilation can be more complex, have different factors such as "well lit areas" and others.
- Need to flesh out tasks assigned to team members and divide them further into subtasks.


#### Summary/Synthesis
- Many, MANY statements about our scope being too large. 
- We may want to cut down our goal number, define time/area/safety and other terms better. Both have to do with improving precision.
- Make our end game tinier, maybe an API or smaller app, and then work on it more later if we can. 
- Introduce subgoals and make sure to work with APIs and other tools early to insure that we finish in a timely fashion.

## Feedback Integration
TODO: In your "Proposal Revision Process" wiki page, explain your justification for including or excluding the feedback you have received.

We believe that all concerns about the scope of our project are entirely justified. While an exciting and potentially very useful project, our "danger area and route planner" application may be too daunting to create in the limited time we have left. We will cut down on our vision a little bit, but we will still complete an application as our end goal, not an API as some others have suggested.

Accuracy and understanding is always key, both in the creation and in the implementation of any app. We will discuss how to optimize safety; as of currently, we will likely weigh this using crime rate within x miles of an area with an additional factor being the "violence" of said crime, such as "drug possession" being low and "murder" being high. The topic of what specific "area" we will cover in our application was also raised, and we will need to decide upon and justify a certain "x mile" walk from campus. Finally, we will expand the application to include all times, and not mention specifically "night times". Quite frankly, we realize now we should not have made that distinction in the first place: crime can occur at any time, and it would not be too burdensome to include both day and night in our application.

There are some comments about the structures of our goals that we agree with and disagree with. We agree that additional deliverables should be implemented, such as a modeling checkpoint, as they help with keeping us on a schedule with our deliverables, ensuring we aren't overwhelmed in the final hours of our project. Our revised proposal will have multiple artifacts, with our "final artifact" being the last deliverable. By structuring it this way, we can keep all of our initial goals from our very large scope, while still having a decent artifact to turn in if things do not progress as planned. As a result, we do not need to cut any of our goals as was previously suggested.

## Revision
TODO: Create a new page in your wiki titled "Revised Project Proposal" (or something equivalent) and write your revised proposal on that wiki page. It's ok if your copy directly from your original proposal (but not others'). Do NOT make edits directly onto your previous proposal. We want to see the change!

## Our Feedback Process
The process we've gone through to determine which feedback to incorporate and which to let go has been fairly simple. Obviously the first step we took was to read through all of the responses we received. From there, we took the key points from each and compiled them into a list. Then we found that the majority of responses touched on at least one of two things: the scope of our final artifact, or the definition of the problem. This prompted a group discussion over these two topics, where we managed to come to a consensus on how to proceed, as outlined above.

Overall, the process we took may summed up as:
 1) Collection of feedback
 2) Finding common key points
 3) Discussion of takeaways and how to proceed
 4) Consensus and implementation

Note that some feedback has been left aside; some suggestions, such as implementing our artifact as an API, were considered but not moved forward with. This was to stay in line with our team's highest level goal, which is to create a functional application that may answer our decision context. These suggestions will still be kept in mind, however, in case circumstances change. 