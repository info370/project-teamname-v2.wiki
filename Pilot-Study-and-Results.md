# Pilot Study and Results
## Do the profits from excessive pre orders of video games encourage publishers to release low quality products?
Uncertainty: It is uncertain to show whether the quality of the game actually relates to the sales of the game. For example, if there were a high number of preorders for a low quality game, there may be a chance that there would be a similar number of preorders for a possible sequel to the game or a similar entry and the quality may increase for the game itself.

Pilot Study:  Cross-reference pre-orders to see how they actually relate to ratings, or if there are other factors which determine pre-order number.

Files Used for Pilot: VGDataScrapeage.rmd & Video Game Presale Orders Pilot Study.rmd

Results: 
* The dataset that can be made from preorder sales and rating is massive. Trying to segment out a subset for the use of a pilot study proved to be rather difficult, as we were pulling data from two sources VGChartz and Metacritic. Trying to cross-reference these sources into one dataset proved to be more work than we anticipated for the time we had to conduct the pilot study. We did manage to create data collection tools for both sites, but there is a large amount of behind the scenes work that will need to be done to combine them.
* Despite the hiccups, we did find reason to believe that there is a relationship between presales and reviews of games. For example Super Mario Odyssey was number 2 on the presales list for the week of September 16th and netted a very respectable score of 97 on Metacritic.  
* We may have to reconsider the viability of our question: Our uncertainty remains uncertain at this juncture, and we are unsure if we have the resources available to sufficiently answer our question. It may be that we just did not have enough time to comb through the resources we do have, but that will have to be discussed.


## Can a general trend be found of when certain types of crimes occur, and can that be used to inform the public of areas to avoid at certain times?
Uncertainty: The data available exists as 911 dispatches and initial police reports. That means the alleged crimes detailed in these reports are described and classified either by the person calling 911 or the opinion of the officer who is dispatched, meaning the data may misrepresent if there was a crime and what the crime was.

Pilot Study: See Rnotebook in Repo.

Results: 
* At first, it was determined that roughly 61% of registered 911 calls had Initial Type Groups (the category of crime code determined by the dispatcher when they receive the call) and Event Clearance Group (the clearance code, a crime code from the same list, that the officer filing a report at the scene fills it) that did not match.
* We realized that there was some important data cleaning we neglected to do: in many cases, the crime codes were actually the same before and after an officer arrived at the scene, but the Group and Subgroup had been swapped, we assume due to clerical error. To test what effect this had, we chose to assume that all the groups and subgroups were swapped and ran the same code after swapping them. We found only 30% of the results were actually mismatched, assuming all rows suffered from the error.
* It may be that the true number lies between the two percentages, since there’s not a good way to tell whether the data points were swapped or if they simply don’t match for every row
* After reviewing these findings, we’re conflicted about how important the rate of mismatches actually is. There are any number of reasons why a regular citizen wouldn’t know the exact language the police use to classify crimes, so it might make sense that many calls will be misclassified. Also, the 911 dispatcher likely deals with a large number of calls at any given time, which might lead to a large margin of error. We don’t think it’s unreasonable to assume that the most reliable description for which crime occurred at a given location will be entered by the police officers who respond to the call and assess the situation. 
