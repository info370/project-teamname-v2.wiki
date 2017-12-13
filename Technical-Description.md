# Decision Context
Pedestrian safety and personal crime have always been issues for urban centers, and the city of Seattle is no exception. In particular, there is an enormous population of students at the University of Washington (28% commute by foot, 7% by bike) who commute to and from campus on foot. As members of this population ourselves, our decision context focuses around what to do when faced with the decision “What’s the safest route home.” In order to find the optimal path to walk from A to B, a decision should be made of where to walk based on the factors that are most important to pedestrian safety.

## Data
We used data from the City of Seattle and City of Seattle Police Department. Our primary data set comprises roughly 1 year's worth of 911 incident response data made available by SPD. In this data set, there is an entry for each incident reported. Each entry includes information indicating the classification of the crime reported, where it was reported, when it was cleared, and in some cases, an at scene time is also provided. Additionally, we were able to obtain data from University of Washington Police Department beyond the 60 day crime log that they make publicly available on their website, however, due to the limited information provided for each entry, we were unable to effectively include the UWPD data in our analyses.

# Method
Time is a huge factor when discussing pedestrian safety in an area, or so we’re told. Common wisdom states that night time is more dangerous than day time, but is this even true? When do crimes get reported, and how does that change where the centers of crime are located. We decided to look at a year’s worth of SPD data in order to gain some insight.

### Data Preparation
![allCrimes](imgs/allCrimes.png)

First of, we wanted to make sure we used as much data as possible. Using reports for all years on record would have been ideal, but the full data set was too large to handle easily. Instead, we decided to use just the past year’s worth, from November 1st, 2016, all the way to October 31, 2017. That insured that we were analyzing a full year’s worth of data, and that most, if not all incidences were closed at the time of our analysis, and therefore included in the data set. We filtered the data down to the following crime types that we identified as potentially pertaining to pedestrians:
- Strong arm robbery
- Person with a weapon (not gun)
- Hazards
- Harassment
- Threats
- Fight disturbance
- Crisis complaint - general
- Armed robbery

### Verify Time Independence
Before we proceeded, we wanted to determine whether or not the time of year had any meaningful effect on the number of observations. If several months had demonstrated much higher crime rates than others, it may have skewed the results of any analysis we did. For this reason, we decided to examine the distribution of crimes per month for the last year.

![crimes per month](imgs/crimes-month.png)

As seen above, there isn’t much variance in the frequency of reported crimes per month in our area for the past year. We investigated this further by performing a Kruskal-Wallis Test to check the independence of Month and Number of Crimes

Since our null hypothesis, that the count of crimes for each month is consistent, was given a p-value of 0.4433, we were not able to reject the null, and concluded that the number of crimes was independent of month.

### Examine the breakdown of crime types.
Next, we looked at the distribution of crimes across the categories we identified as relating to pedestrians. If there was no significant variation, we could continue to look at the data set as a whole, but if there was significant variation, we would need to handle things a bit more carefully. Below is the histogram of the Event Clearance Descriptions (what the reported crime was classified as in the SPD’s computer system) we created:

![crime types](imgs/crimeTypes.png)

As seen above, there were significant differences in the types of crimes that were reported, with Crisis Complaints comprising a large number of them. This could simply be due to a large number of mental health crisises in the U-District. More likely, however, officers are unsure of what to classify a crime in an incident report and they simply choose a catch all category that comes closest to describing what happened. Regardless, this uneven distribution meant that when we performed the clustering, we would need to be careful to account for the significant weight these crimes would inflict upon the cluster centers.

### Clustering
To perform our clustering, we leveraged the functions defined in the following code snippets:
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

*TODO*
# Results
### Proximity
![proximity to bus stops](imgs/busStops.png)
297 total stops and 49 with more than 1 crime within
### Time of day
