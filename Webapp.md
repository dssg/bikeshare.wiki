# Bikeshare Web App

We built a simple web app prototype that maps current and predicted number bikes across Washington DC's bikeshare system. The webapp is currently live at [bikeshare.dssg.io](http://bikeshare.dssg.io/). Predictions are generated using a [pandas](http://pandas.pydata.org) and [statsmodels](http://statsmodels.sourceforge.net) implementation of the Poisson model discussed [here](https://github.com/dssg/bikeshare/wiki/Methodology).

The app is built on Flask (Python minimalist web framework) and uses external libraries [Mapbox](http://www.mapbox.com/) (which uses [Leaflet](http://leafletjs.com/)) for web mapping and [Bootstrap](http://getbootstrap.com/2.3.2/) for UI.

### Prepping the app - estimating the model and generating predictions

Coefficients from the Poisson model are necessary to make the hundreds of station predictions that are shown in the app.
Run `poisson_web.py`'s `save_poisson_results()` to estimate the Poisson model and save the resulting coefficients to a pickle file. (The directory these files are saved to can be changed in `poisson_web.py`). This model estimation script takes approximately 2 hours and should be run weekly or monthly. It can be automated with a cron job.

Once we've estimated our Poisson model and pickled our model coefficients, we can use them to predict the number of bikes  at every station in DC's bikeshare system 15 to 120 minutes from now. Generating predictions for every DC station at every one of those timesteps takes approximately 5 minutes. These predictions are pickled (to `cache.p`) and displayed in the app when the user loads the page. (If the predictions were generated when the user requested them instead of being pre-generated, the user would have to wait a while before seeing the results.) 

This step is executed by `predictions.py` should be set to a cron job that runs every 5 minutes. If you don't do this, the predictions shown on the app will quickly grow stale.

## Running the app
Execute the following commands on your server to set up the app's environment and run the app:
````
git clone https://github.com/dssg/bikeshare
cd bikeshare/web
virtualenv ./
. bin/activate
pip install -r requirements.text
python app.py
````

This will serve the app using Flask's puny development server. You should serve with a production-grade Python web server like [gunicorn](http://gunicorn.org/) instead.

To exit virtualenv:

````
deactivate
````