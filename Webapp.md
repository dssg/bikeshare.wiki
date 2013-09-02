# Bikeshare Web App

We built a simple web app prototype that maps current and predicted number bikes across Washington DC's bikeshare system. The webapp is currently live at [bikeshare.dssg.io](http://bikeshare.dssg.io/).

The app is built on Flask (Python minimalist web framework) and uses external libraries [Mapbox](http://www.mapbox.com/) (which uses [Leaflet](http://leafletjs.com/)) and [Bootstrap](http://getbootstrap.com/2.3.2/).

## Necessary Steps

### Preparation

Parameters are necessary to make predictions.
Run `poisson_web.py`'s `save_poisosn_results()` to get the Poisson coefficients, which are saved to pickled files (the directory can be changed in `poisson_web.py`). This script takes approximately 2 hours and should be updated weekly or monthly.

Estimating the number of bkes for each station takes approximately 5 minutes. This should be set to a cron job, and is run by `predictions.py` which is saved to `cache.p`. 

## How To Run The Flask Web App
````
git clone https://github.com/dssg/bikeshare
cd bikeshare/web
virtualenv ./
. bin/activate
pip install -r requirements.text
python app.py
````

To exit virtualenv:

````
deactivate
````