We implemented several types of models to predict the number of bikes that will be at a given station after a specified amount of time. All models were fit with regard to a single station, since at this time we do not have trip data available to know which stations bikes were moving between. 

For predictor variables, the models all use the current number of bikes and available slots at a station, hour of the day, and temperature. In addition to these, the logistic models use an autoregressive structure that incorporates the number of bikes at a station 15 and 30 minutes ago. 

Depending on the year of the observation, the number of bikes at a station is recorded either every minute or every two minutes. When we modeled using all of these observations, changes in the number of bikes were extremely rare, since observations were so frequent. We decided to aggregate data to intervals of 15 minutes so that we would see events in a larger proportion of our data. There are several ways to choose the specific way to aggregate (taking the maximum, minimum, or average of the observations) and we are currently in the process of choosing the one that best suits our needs.

For more details about data used to build the models, see the [data](./data) page of this wiki. 

##<a href="http://en.wikipedia.org/wiki/Poisson_process">Poisson Point Process</a>
The Poisson process models the waiting time between events, in our case a bike arriving at or leaving the station. Because we assume the arrival and leaving processes are independent, the rates for these are modeled separately. 

Below, the number of bikes at a station is shown on the vertical axis, and time is on the horizontal axis. Bikes leaving the station are indicated with green arrows down and corresponding green dots on the time axis below. The Poisson process for bikes leaving the station models the time between these green dots. Likewise for the red dots that indicate bikes arriving at the station. 

<p align="center">
<img src="https://github.com/dssg/bikeshare/blob/master/for_wiki/poisson_schema.PNG?raw=true"/>
</p>

After the rate parameters are calculated for the arrival and leaving processes, they are added together for the simulation. So if the process of bikes arriving has a rate parameter <img src="http://latex.codecogs.com/gif.latex?\lambda_{arrival}" border="0"/>, and the process of bikes departing has a rate parameter <img src="http://latex.codecogs.com/gif.latex?\lambda_{departure}" border="0"/>, then the waiting time for either event (a bike arriving _or_ leaving) has a rate parameter <img src="http://latex.codecogs.com/gif.latex?\lambda_{departure}+\lambda_{arrival}" border="0"/>. 

The simulation produces a Poisson process with this combined rate parameter. To decide whether the event is an arrival or departure, the simulation assigns arrival with probability

<p align="center">
<img src="http://latex.codecogs.com/gif.latex?\mathbb{P}(arrival) = \frac{\lambda_{arrival}}{\lambda_{departure}+\lambda_{arrival}}" border="0"/>
</p>

and departure with probability <img src="http://latex.codecogs.com/gif.latex?\mathbb{P}(departure) = 1 -\mathbb{P}(arrival)" border="0"/>

We use this result to update the number of bikes at the station and simulate the waiting time to the next event.

If the simulation produces an arrival to a station that is already full, we treat that as though a rider showed up at the station but was unable to return his bike, and hence went to another station. The same is true of a departure from a station that is empty. This process ensures that the number of bikes produced by the simulation is between 0 and the number of slots at the station.

##<a href="http://en.wikipedia.org/wiki/Logistic_regression">Binary Logistic Regression</a>
The binary logistic regression predicts the probability of any given slot at the station being full.  

To incorporate the current number of bikes at the station, as well as the number of bikes 15 and 30 minutes ago, the Python package <a href="http://statsmodels.sourceforge.net/">statsmodels</a> uses the log odds of the probability of a slot being full. At any observation, we can estimate the probability of a slot being full as 

<p align="center">
<img src="http://latex.codecogs.com/gif.latex?\hat{p} = \frac{number\ of\ bikes\ available}{number\ of\ slots\ available}" border="0"/>
</p>

and the log odds as

<p align="center">
<img src="http://latex.codecogs.com/gif.latex?log\ odds(\hat{p}) = log(\frac{\hat{p}}{1 - \hat{p}})" border="0"/>
</p>

With the incorporation of these three log odds predictors, the equation that models the probability of a slot being full is

<p align="center">
<img src="http://latex.codecogs.com/gif.latex?\hat{p}_{15\ min\ from\ now} = \frac{1}{1-e^{-\delta}}" border="0"/>
</p>

<p align="center">
<img src="http://latex.codecogs.com/gif.latex?where\ \delta = \beta_0 + \beta_1*hour + \beta_2*\mathbb{I}[weekend] +\beta_3 * temperature + \\ \beta_4*log\ odds\ \hat{p}_{now} + \beta_5*log\ odds\ \hat{p}_{15\ min\ ago} + \beta_6*log\ odds\ \hat{p}_{30\ min\ ago}" border="0"/>
</p>

This modeled probability can be used in the <a href="http://en.wikipedia.org/wiki/Binomial_distribution#Probability_mass_function">binomial probability mass function</a> to calculate the probability that there are k bikes at the station, with k from 0 to the number of slots at the station. For our purposes, k of 0, indicating empty, and k equal to the number of slots, indicating full, are of the most interest. To find the expected number of bikes at a station, the probability of a slot being full is multiplied by the number of slots at the station.

## Ordinal Logistic Regression
The ordinal logistic regression uses the same regressors as the binary logistic regression.  However, rather than modeling the probability of a single slot being full, the ordinal logistic regression models the breaks in the logit function that determine which of the possible states (empty, one bike, two bikes, ..., full) is most likely. 

[model equation]

## Gaussian
The Gaussian model assumes that the number of bikes at a station is a continuous outcome, and that the number of bikes is a combination of the effects of the predictor variables and some error, which is normally distributed with mean zero and a constant variance. 

[insert model equation]

This model does not impose any limits on the values the outcome variable can take. This means that the model could predict there will be 25 bikes at a station with only 20 slots. Because this is nonsensical given our prediction goals, we decided to look into other models.