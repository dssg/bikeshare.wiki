Our models use real-time bike share station data, weather data, and rebalancing data. We next discuss what these data contain as well as how we obtain them.

##Real-Time Bike Share Station Availability

[Alta Bicycle Share](http://www.altabicycleshare.com/) runs the bike share systems in [Boston](thehubway.com/), [Washington D.C.](http://www.capitalbikeshare.com/), [Minneapolis](https://www.niceridemn.org/), [New York](http://citibikenyc.com/), and [Chicago](http://divvybikes.com/). The website for each system allows public access to either an XML ("Version 1") or JSON ("Version 2") API. 

Every few minutes, these APIs provide the location of each station and update the number of available bikes and free spaces at the station.  

Take a peek at [Boston's](http://www.thehubway.com/data/stations/bikeStations.xml) XML API and [Chicago's](http://divvybikes.com/stations/json) JSON API. Each version of the API has a different data schema, which we explain below.

Researcher [Oliver O'Brien](http://oobrien.com/) has been crawling these APIs since each system launched, and his scrapers extract data from each API every 2 minutes. He gave us this historical data, which we imported into a PostgreSQL database. To add to this historical data, we have written scrapers (`scrapers`) that update our database every minute. Unfortunately, we cannot distribute the historical data at this time, but you are more than welcome to use our scrapers to gather your own data.

We also use historical weather data as a predictor in our models. We've written scripts that extract it from Forecast.io (details below).

###Schema of XML API (Version 1)
Boston, Washington D.C., and Minneapolis all use the XML API. 

Our script [create_db.sql](https://github.com/dssg/bikeshare/blob/master/data/create_db.sql) builds two types of tables, one at the individual station level called `bike_ind_<cityname>` (e.g., `bike_ind_boston`) and the other at the aggregated city level called `bike_agg_<cityname>` (e.g., `bike_agg_boston`). The tables use the following schema:

####Individual Level Table

|tfl_id | bikes | spaces |timestamp|
|------|:-----:|:-------:|:-----------------------|
| 5	| 7 | 10	| 2011-07-28 11:58:12 |
| 8 	| 5 | 6 	| 2011-07-28 11:58:12 |



####Aggregated Level Table 

timestamp | bikes | spaces | unbalanced 
---------------------|:----:|:------:|:----
2013-07-04 17:54:03| 838 | 1058 | 364
2013-07-04 17:52:03| 826 | 1070 | 368

###Schema of JSON API (Version 2)
Chicago and New York use the JSON API. The APIs use a slightly different schema than the XML API cities. The tables we build are still at the individual and aggregated levels:

####Individual Level Table

tfl_id | bikes | spaces | total_docks | timestamp
---------|:---------:|:--------:|:---------:|:----------
  72 | 0 | 39 | 39 | 2013-05-24 19:32:02  
  79 | 15 | 15 | 32 | 2013-05-24 19:32:02  

####Aggregated Level Table 
timestamp | bikes | spaces | unbalanced |total_docks 
-----------------|:---------:|:--------:|:---------:|:----------
2013-07-04 17:58:04 |  3670 |   6900 |       2007 |       11285 
2013-07-04 17:56:04 |  3677 |   6893 |       2017 |       11285   

### Notes on our PostgreSQL configuration
We maintain cityname naming conventions (These are way city names are represented in the database) of 
`newyork`,`washingtondc`,`boston`,`minneapolis`,`chicago`

A series of metadata tables also exist in our PostgreSQL to tie a station's id (the `tfl_id` field) to its latitude, longitude, and other information. The tablenames follow the `metadata_cityname` convention (e.g., `metadata_boston`).

##Weather Data
Using a scraper, we extract hourly temperature and precipitation information from Forecast.io.

##Rebalancing Data
Each time a bike share driver picks up or drops off bikes at a station, the bike share company records the trip. We refer to this as rebalancing data. A bike share city most helpfully provided us with the rebalancing data from a year of rebalancing trips. This data details what station a bike started at, what station a bike ended up at, and the times associated with pick-up and drop-off. 

During our model development process we are assessing how much being aware of these rebalancing events affects how well we can predict the events that trigger the rebalancing of a station (i.e., whether a station is full or empty). Our intuition is that our models will not be very sensitive to the relative rarity of rebalancing events, but we are running experiments to test this hypothesis. If the models are not particularly sensitive, we will most likely not use rebalancing data going forward.

##Getting Station and Weather Data: Scrapers
We have built scrapers to fetch real-time bike station and weather data.

- Scrapers that update the database are deployed within a cronjob to  update the `ind` tables each minute. If you duplicate the database, you will need to set this cronjob up.

- Metadata scrapers are for the metadata tables. Many thanks to Anna Meredith & [Patrick Collins](https://github.com/capitalsigma) for their code contributions on this. 

- Weather scrapers get temperature and precipitation data from [Forecast.io](http://forecast.io), using the corresponding [python wrapper](https://github.com/ZeevG/python-forcast.io). This scraper obtains hourly weather data. To keep/get the weather data you will need a forecast.io API key. Follow the steps below to retrieve the weather data. 
	1.  Set the `dbuser`,`dbname`,and `dburl` environmental varibles to the proper credentials for postgres. Also set the `FORECASTIOKEY` environmental variable to your forecast.io key. 
	2. Make sure that the tables specified in `data/create_db.sql` exist.
	3. Each city has its own script to load weather data, named as `historical_[[city_name]].py` (e.g., [historical_boston.py](https://github.com/dssg/bikeshare/blob/master/scrapers/weather/weather_updater.py)). Simply run that script to load in the data for each city. 
	4. To keep the data fresh, schedule an hourly cronjob (see `scrapers/crontab.example`) of [weather_updater.py](https://github.com/dssg/bikeshare/blob/master/scrapers/weather/weather_updater.py).