Our models use real-time bike share station data, weather data, and rebalancing data. We next discuss what these data contain as well as how we obtain them.

##Real-Time Bike Share Station Availability

[Alta Bicycle Share](http://www.altabicycleshare.com/) runs the bike share systems in [Boston](thehubway.com/), [Washington D.C.](http://www.capitalbikeshare.com/), [Minneapolis](https://www.niceridemn.org/), [New York](http://citibikenyc.com/), and [Chicago](http://divvybikes.com/). The website for each system allows public access to either an XML ("Version 1") or JSON ("Version 2") API. 

Every few minutes, these APIs provide the location of each station and update the number of available bikes and free spaces at the station.  

Take a peek at [Boston's](http://www.thehubway.com/data/stations/bikeStations.xml) XML API and [Chicago's](http://divvybikes.com/stations/json) JSON API. Each version of the API has a different data schema, which we explain below.

Researcher [Oliver O'Brien](http://oobrien.com/) has been crawling these APIs since each system launched, and his scrapers extract data from each API every 2 minutes. He gave us this historical data, which we imported into a PostgreSQL database. To add to this historical data, we have written scrapers (`scrapers`) that update our database every minute. Unfortunately, we cannot distribute the historical data at this time, but you are more than welcome to use our scrapers to gather your own data.

### All Alta APIs (as of 9/2013)
- [Boston](thehubway.com/data/stations/bikeStations.xml)
- [Minneapolis](https://secure.niceridemn.org/data2/bikeStations.xml)
- [Washington DC](http://www.capitalbikeshare.com/data/stations/bikeStations.xml)
- [New York](http://citibikenyc.com/stations/json)
- [Chicago](http://divvybikes.com/stations/json)

###Schema of Alta XML API (Version 1)
Boston, Washington D.C., and Minneapolis all use the XML API. 

Our script [create_db.sql](https://github.com/dssg/bikeshare/blob/master/data/create_db.sql) builds two types of tables, one at the individual station level called `bike_ind_<cityname>` (e.g., `bike_ind_boston`) and the other at the aggregated city level called `bike_agg_<cityname>` (e.g., `bike_agg_boston`). The tables use the following schema:

**Individual-level table**

|tfl_id | bikes | spaces |timestamp|
|------|:-----:|:-------:|:-----------------------|
| 5	| 7 | 10	| 2011-07-28 11:58:12 |
| 8 	| 5 | 6 	| 2011-07-28 11:58:12 |

**Aggregated-level table**

timestamp | bikes | spaces | unbalanced 
---------------------|:----:|:------:|:----
2013-07-04 17:54:03| 838 | 1058 | 364
2013-07-04 17:52:03| 826 | 1070 | 368

###Schema of Alta JSON API (Version 2)
Chicago and New York use the JSON API. The APIs use a slightly different schema than the XML API cities. The tables we build are still at the individual and aggregated levels:

**Individual-level table**

tfl_id | bikes | spaces | total_docks | timestamp
---------|:---------:|:--------:|:---------:|:----------
  72 | 0 | 39 | 39 | 2013-05-24 19:32:02  
  79 | 15 | 15 | 32 | 2013-05-24 19:32:02  

**aggregated-level table**
timestamp | bikes | spaces | unbalanced |total_docks 
-----------------|:---------:|:--------:|:---------:|:----------
2013-07-04 17:58:04 |  3670 |   6900 |       2007 |       11285 
2013-07-04 17:56:04 |  3677 |   6893 |       2017 |       11285   

### Notes on our PostgreSQL configuration
We maintain cityname naming conventions (These are way city names are represented in the database) of 
`newyork`,`washingtondc`,`boston`,`minneapolis`,`chicago`

A series of metadata tables also exist in our PostgreSQL to tie a station's id (the `tfl_id` field) to its latitude, longitude, and other information. The tablenames follow the `metadata_cityname` convention (e.g., `metadata_boston`).

## Weather Data
We also use historical weather data as a predictor in our models. We've written scrapers (`scrapers/weather`) that fetch hourly temperature and precipitation information for all Alta cities from weather data service [Forecast.io](Forecast.io). Details below.

## Rebalancing Data
Each time a bike share driver picks up or drops off bikes at a station, the bike share company records the trip. We refer to this as rebalancing data. Washington DC helpfully provided us with  rebalancing data covering a year of rebalancing trips. This is trip data, so it details what station a bike started at, what station a bike ended up at, and the times associated with pick-up and drop-off. The data is used to clean the data going into our predictive model, thus correcting improving predictions (more details [here](https://github.com/dssg/bikeshare/wiki/methodology#incorporating-rebalancing-data-into-the-model).)

## Getting Station and Weather Data: Scrapers
Ok, so how are we actually getting this real-time bike station and weather data?

- For bikeshare, we have scrapers from both Alta API versions. Every minute, they get the state of all stations in every Alta city, and adds rows to the relevant `ind` PostgreSQL tables. These scrapers are deployed with a cronjob that runs each minute. If you bootstrap our database, you will need to set this cronjob up to start gathering data. And you'll have to backfill the historical data using a dump from somebody who's been collecting it - Alta's APIs provide real-time data only.

- We also have metadata scrapers to fill our metadata tables about each bikeshare system's station names and locations. Many thanks to Anna Meredith & [Patrick Collins](https://github.com/capitalsigma) for their code contributions on this. 

- Weather scrapers get temperature and precipitation data from [Forecast.io](http://forecast.io), using the corresponding [python wrapper](https://github.com/ZeevG/python-forcast.io). This scraper gets hourly weather data. To keep/get the weather data you will need a forecast.io API key. Follow these steps to retrieve both historical and real-time weather data:
	1.  Set the `dbuser`,`dbname`,and `dburl` environmental variables to the proper credentials for PostgreSQL. Also set the `FORECASTIOKEY` environmental variable to your forecast.io key. 
	2. Make sure that the atables specified in `data/create_db.sql` exist.
	3. Each city has its own scraper script in `scrapers/weather` to load historical weather data, named `historical_[[city_name]].py` (e.g., [historical_boston.py](https://github.com/dssg/bikeshare/blob/master/scrapers/weather/weather_updater.py)). Simply run that script to fetch historical hourly weather data for that particular city, and load it into the database. 
	4. To keep each weather city's data fresh, schedule an hourly cronjob (see `scrapers/crontab.example`) of [weather_updater.py](https://github.com/dssg/bikeshare/blob/master/scrapers/weather/weather_updater.py). If you don't do this, you won't be gathering each city's weather going forward, which you need to continuously train the predictive model.