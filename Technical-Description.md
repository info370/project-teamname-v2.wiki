# Decision Context
Pedestrian safety and personal crime have always been issues for urban centers, and the city of Seattle is no exception. In particular, there is an enormous population of students at the University of Washington who commute to and from campus on foot (28% commute by foot, 7% by bike). As members of this population ourselves, our decision context focuses around what to do when faced with the decision “What’s the safest route home.” In order to find the optimal path to walk from A to B in terms of safety, a decision should be made of where to walk based on the factors that are most important to pedestrian safety.

# Data
Our primary data set comprises roughly 1 year's worth of 911 incident response data made available by SPD. In this data set, there is an entry for each incident reported. Each entry includes information indicating the classification of the incident reported, where it was reported, when it was cleared, and in some cases, an at scene time is also provided. You can access the SPD data [here](https://data.seattle.gov/Public-Safety/Seattle-Police-Department-911-Incident-Response/3k2p-39jp) .

We also made use of bus stop location data provided by the City of Seattle. This set included the stop ID, name, and location of each bus stop in Seattle. You can download this data [here](http://metro.kingcounty.gov/GTFS/) .

Additionally, we were able to obtain data from University of Washington Police Department beyond the 60 day incident log that they make publicly available on their website, however, due to the limited information provided for each entry, we were unable to effectively include the UWPD data in our analyses. This is because we wanted to focus on time of incident and location. In the UWPD data, an exact time of the report was not given, just a time range for the incident. Since we were basing our time analysis on report time, there was not a graceful way of introducing the UWPD data into the mix. Furthermore, locations were provided as addresses as opposed to latitude and longitude. There are APIs that facilitate the conversion process, but the addresses were not in a consistent format which meant it was difficult to automate the process.

The UWPD 60 day log is available [here](http://police.uw.edu/crimedata/60daylog/)

# Method
Time is a huge factor when discussing pedestrian safety in an area, or so we’re told. Common wisdom states that night time is more dangerous than day time, but is this even true? When do incidents get reported, and how does that change where the centers of incident are located. We decided to look at a year’s worth of SPD data in order to gain some insight.

### Data Preparation & Cleaning

#### SPD
![allCrimes](imgs/allCrimes.png)

First of, we wanted to make sure we used as much data as possible. Using reports for all years on record would have been ideal, but the full data set was too large to handle easily. Instead, we decided to use just the past year’s worth, from November 1st, 2016, all the way to October 31, 2017. That insured that we were analyzing a full year’s worth of data, and that most, if not all incidences were closed at the time of our analysis, and therefore included in the data set. We filtered the data down to the following incident types that we identified as potentially pertaining to pedestrians:
- Strong arm robbery
- Person with a weapon (not gun)
- Hazards
- Harassment
- Threats
- Fight disturbance
- Crisis complaint - general
- Armed robbery

Next, we performed a distance computation to calculate the distance from a point we decided to center our analysis on. Since our target area was that which is within walking distance of the University of Washington, we decided to use the center of Red Square as our center. We then filtered the data down to that which is within 2600 meters of Red Square which is roughly 1.5 miles away. Both of these values are arbitrary, but it allowed us to focus our analysis on a smaller set of the data, that has significance for us. We used the Vincenty Formula to calculate the distances, which factors in the curvature of the earth.

Apart from filtering, there was no need to clean the SPD data, as it is quite complete. There are some rows that are missing an element, but leaving these entries in did not have a significant impact on our analysis.

#### Bus Stops
We performed the same distance computation on the bus stop dataset and filtered it to stops that exist within the same distance of Red Square as defined. No data cleaning was required as this dataset is complete.

### Verify Time Independence
Before we proceeded, we wanted to determine whether or not the time of year had any meaningful effect on the number of observations. If several months had demonstrated much higher incident rates than others, it may have skewed the results of any analysis we did. For this reason, we decided to examine the distribution of incidents per month for the last year.

![crimes per month](imgs/crimes-month.png)

As seen above, there isn’t much variance in the frequency of reported incidents per month in our area for the past year. We investigated this further by performing a Kruskal-Wallis Test to check the independence of Month and Number of incidents

Since our null hypothesis, that the count of incidents for each month is consistent, was given a p-value of 0.4433, we were not able to reject the null, and concluded that the number of incidents was independent of month.

### Examine the breakdown of incident types.
![crimes type locations](imgs/crimesByType.png)

Next, we looked at the distribution of incidents across the categories we identified as relating to pedestrians. If there was no significant variation, we could continue to look at the data set as a whole, but if there was significant variation, we would need to handle things a bit more carefully. Below is the histogram of the Event Clearance Descriptions (what the reported incident was classified as in the SPD’s computer system) we created:

![crime types](imgs/crimeTypes.png)

As seen above, there were significant differences in the types of incidents that were reported, with Crisis Complaints comprising a large number of them. This could simply be due to a large number of mental health crises in the U-District. More likely, however, officers are unsure of what to classify a incident in an incident report and they simply choose a catch all category that comes closest to describing what happened. Regardless, this uneven distribution meant that when we performed the clustering, we would need to be careful to account for the significant weight these incidents would inflict upon the cluster centers.

### Clustering
To perform the bulk of our analysis, we decided to leverage a k means clustering algorithm. K means clustering is a type of unsupervised learning that can identify groupings in a dataset that occur organically, as opposed to being defined. The idea was that we could use clustering to identify potential hotspots of incidents. Using this, we could investigate the way the clusters moved under different circumstances. Additionally, using clusters removed the risk of identifying a particular address as dangerous, and instead specifying a region.

To perform our k means clustering, we leveraged the functions defined in the following code snippets below:
```R
#extract the lat and long from a dataframe, and run kmeans on it
# x = one of our dataframes
# clusters = how many centers you want kmeans to work with when clustering
fit.clusters <- function(x, clusters) {
  # selecting just ID and location data
  df_loc <- x %>% dplyr::select(CAD.CDW.ID, Latitude, Longitude)
  # fitting model
  fit <- kmeans(df_loc, clusters)
  fit$centers # look at cluster sizes and means. want clusters to be about equal size
  return(fit)
}

#make a plot that will tell you how many clusters might work for a given dataframe
# x = a dataframe
# max = the maximum number of clusters you want to try
find.num.clusters <- function(x, max) {
  if(max > nrow(x)) { stop('Cannot fit more clusters than there are rows in dataframe')}
  df_loc <- x %>% dplyr::select(CAD.CDW.ID, Latitude, Longitude)
  wss = c()
  for (i in 1:max) {
    wss[i] <- sum(kmeans(df_loc, centers=i)$withinss)
  }
  plot(1:max, wss, type="b", xlab="Number of Clusters",
     ylab="Within groups sum of squares")
}

#plot the number of observations in each cluster
# x = a fit object returned from kmeans() or the fit.clusters() function above
plot.cluster.sizes <- function(x) {
  cluster.size <- data.frame(data.frame('clusters' = 1:nrow(x$centers), x$size))
  ggplot(data = cluster.size, aes(x = clusters, y = x.size)) +
  geom_bar(stat = 'identity')
}
```

# Results
### Time of day
To perform the clustering we subdivided the 24 hour day into 6 time ranges as follows:
- Morning: 6:00 to 10:00
- Mid Day: 10:00 to 14:00
- Afternoon: 14:00 to 18:00
- Evening: 18:00 to 22:00
- Night: 22:00 to 2:00
- Early Morning: 2:00 to 6:00

Our objective was to analyze how the cluster centers moved depending on the time of day, if they did at all.
Below are maps of all the incidents followed by the resulting clustering for each time period for our initial run. Note that due to the way k means works, the resulting clusters change run to run. The maps below merely represent one run of the algorithm.

##### Morning
![](imgs/morning.png)
![](imgs/c-morning.png)
##### Mid day
![](imgs/midday.png)
![](imgs/c-midday.png)
##### Afternoon
![](imgs/afternoon.png)
![](imgs/c-afternoon.png)
##### Evening
![](imgs/evening.png)
![](imgs/c-evening.png)
##### Night
![](imgs/night.png)
![](imgs/c-night.png)
##### Early Morning
![](imgs/earlyMorning.png)
![](imgs/c-earlyMorning.png)

As mentioned earlier, we were curious as to whether crisis reports would skew our results. We therefore decided to look into the composition of each cluster, to determine if there was an effect. As no surprise, crisis reports were the largest group in each cluster. We decided to filter them out and perform another run of the clustering. Below are the updated clusters for each time period.

##### Morning
![](imgs/cc-morning.png)
##### Mid day
![](imgs/cc-midday.png)
##### Afternoon
![](imgs/cc-afternoon.png)
##### Evening
![](imgs/cc-evening.png)
##### Night
![](imgs/cc-night.png)
##### Early Morning
![](imgs/cc-earlyMorning.png)

As one can see, removing the crisis reports shifted the clusters, giving a closer approximation of where incidents were occurring. That said, there is still quite a bit of room for improvement on the implementation of clustering. As demonstrated in the maps, the density of crimes near the Ave pulled the clusters in substantially. This means that incidents on the outside edges of our area probably lie in different clusters that lie outside of our 2600 meter radius. It would be interesting to expand our area of analysis, and see how the clustering works with more points.

### Proximity
We decided to also investigate if bus stops had an impact on the frequency of incidents. To perform this analysis, we calculated the distance from each incident recorded to each bus stop within our 2600 meter radius of Red Square. We then filtered the result to find the bus stops that had at least 1 incident within a 20 meter radius of it. Of the 297 bus stops within 2600 meters of Red Square, 49 had a incident within 20 meters. We took it a step further and identified the most dangerous stops based on number of incidents within close proximity. These are depicted on the map below.

![proximity to bus stops](imgs/busStops.png)

What does this show? Comparing these results to the clusters shows that these stops often fall into close proximity of the incident hotspots identified in the clustering. The one exception to this is the stop near Children's Hospital on Sand Point Way. When clustering, no center occurred near this point, however, looking at all the data plotted by time, one can see that incidents are occurring here in every time range. The clusters are likely pulled away as a result of the high density of incidents near the Ave.

Unfortunately, its difficult to say if the proximity of these bus stops to the clusters is a result of the bus stops themselves, or if the bus stops just happen to fall in the clusters. Further analysis would be required, but it could be rather difficult to isolate this as a factor.

### Debunking the myth...
When we plotted all the incidents for each time period, we noticed something interesting, something we did not expect to find: the afternoon map seemed to have the largest density of crimes. We decided to investigate this just a bit further by creating a histogram of the incidents per time period:

![debunked](imgs/crimesByTime.png)

To our surprise, incidents seem to be normally distributed around the afternoon period. Our original intuition told us that there would be more at night, but this is not the case. So are you at more risk during the night time? Maybe not...

# Future Work
This exploration has provided us with some interesting insights so far, but it should not stop here. There is substantial room for improvement and further development, and the above is just as far as we were able to get in a couple weeks.

There is a great deal that the bus stop analysis could be expanded in efforts to determine if there really is a relationship between bus stops and incidents. Do they make an area more safe, or less safe? The tricky part would be isolating the interplay to identify what the trend is.

The clustering could and should be refined, and expanded to a larger portion of the city. By including a larger area, the clustering should theoretically improve, and might lead to better insights. Furthermore, this is only a year's worth of data, but the city provides much more. How do clusters change between years? If they do change, could we relate this to the development of the city?

As far as are you more at risk at night, well, there's a lot more research that needs to be done first. The incidents should be broken down by type. It might be there are more incidents during the day, but the more violent ones happen at night. Furthermore, it could be the larger amount of people out during the day relates to more incidents.

When we started this project, our goal was to create a "route finding" app, that would make suggestions on a fancy algorithm that calculated risk on a number of factors. Ultimately, that ended up being substantially out of the scope of this class, but is it still possible in the future? Based on our analysis, there is reason to believe time of day does have a significant impact as to how many incidents occur and where they occur. Additionally, there might be bus stops that are more at risk than others.

We did look into the Google Maps API, and the technology is there to route find based on a set of points to avoid. Granted it would take a lot of processing power to iterate through all the possibilities. Theoretically though, if the risk algorithm existed, it would be possible. Maybe when this whole college thing blows over, we can come back and take a look at it. Only time will tell. 
