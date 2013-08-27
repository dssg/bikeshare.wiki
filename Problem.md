##What Happens Now

While bike share is an excellent way to expand the commuting options of city residents, it is not perfect. All bike share systems share a central flaw: because of commuting patterns, bikes tend to pile up downtown in morning and in residential areas in the afternoon. This imbalance can make using bike share difficult because people can’t take out bikes from empty stations or finish their rides at full stations.

We can see potential problems in the following graph that shows use patterns for two different Washington, D.C., stations, with data averaged over all Mondays during the course of a year. The green line shows a residential station, which empties out quickly in the morning and fills up gradually later in the day. In contrast, the purple line shows a downtown station that has an influx of bikes as commuters arrive to start the workday. The pattern reverses as riders take bikes out to return home. From a rider's perspective, if you arrive at a residential station between 9 and 1, you might have trouble getting a bike, and on the other hand, if you show up with a bike at a downtown station between 10 and 4, you might have trouble docking your bike.

<p align="center">
<img src="https://github.com/dssg/bikeshare/blob/master/for_wiki/stations_over_time.PNG?raw=true"/>
</p>

To combat this problem, bike share operators drive trucks around redistributing bikes from full stations to empty ones. In bike share parlance, this redistribution is called **rebalancing**. Right now, operators rebalance by <a href="http://www.cabitracker.com/status.php">looking at how long</a> stations have been empty or full and dispatching the nearest available rebalancing truck. So they can only see the current number of bikes at each station - not how many will be there in an hour or two. This is fine for **reacting** to empty and full stations, but we think we could do better by helping dispatchers **anticipate** problem stations ahead of time. 

##How We Can Help

To help bike share operators transition from this reactive to a proactive approach to rebalancing, we are building a tool to predict the number of available spots and bikes at any given station. By analyzing weather and bike share station trends, as well as taking into account the number of bikes currently at the station, we predict how many bikes will be at the station in the future. Using our predictions, dispatchers can proactively adjust the distribution of bikes before stations are actually empty or full, diffusing problems that could hinder riders. 