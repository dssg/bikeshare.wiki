## About
Bike share is citywide bike rental - you can take a bike out at a station on one street corner and drop it off at another.

Popular in Europe and Asia, bike share has landed in the United States - Boston, DC, and New York - in the past few years. Soon San Francisco and Seattle will join these bike share cities with systems of their own.

These systems share a central flaw: because of commuting patterns, bikes tend to pile up downtown in morning and in residential in the afternoon. This imbalance can make using bike share difficult because people can’t take out bikes from empty stations or finish their rides at full stations.

To combat this problem, bike share operators drive trucks around redistributing bikes from full stations to empty ones. In bike share parlance, this redistribution is called rebalancing. To identify the full and empty stations, bike share operators currently use real time information about the number of bikes at a specific station.

To help bike share operators transition from this reactive to a proactive approach to rebalancing, we are building a tool to predict the number of spots & bikes in any given station.

This wiki is the central place to learn about bike share rebalancing issues in the context of this project, the data we used, the methods we used to solve it, and our findings.

Here in Chicago, we're working with Divvy Bike Share to help rebalance bikes. 

![Divvy bike share](http://dssg.io/img/partners/divvy.jpg)

## Sections
- [Problem: Bikeshare Rebalancing and System Availability](./wiki/problem)
- [Data: Realtime and Historical Bikeshare System Status](./wiki/data)
- [Methodology: A series of statistical models](./wiki/methodology)
- [Results: Validating our Models](./wiki/results)
- [Analysis: Station Statistics and Information](./wiki/analysis)
- [Future-Work](./wiki/future-work)
- [Webapp: A tool for Bikeshare Rebalancing Dispatchers](./wiki/webapp)