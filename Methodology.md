We implemented several types of models to predict the number of bikes that will be at a given station after a specified amount of time. Since we currently do not have  data that details which stations bikes were moving between, all models were fit with regard to a single station.

The predictor variables of the models are the current number of bikes at a station, the available slots at a station, the hour of the day, and the current temperature. In addition to these, the logistic models use an autoregressive structure that incorporates the number of bikes at a station fifteen and thirty minutes ago. 

Depending on the year of the observation, the number of bikes at a station is recorded either every minute or every two minutes. 

One issue we faced was that bikes arriving and departing were relatively rare because observations were so frequent. In order to make the bikes leaving and arriving a larger proportion of the data, we aggregated the data to intervals of fifteen minutes. There are several ways to choose the specific way to aggregate (taking the maximum, minimum, or average of the observations), and we are currently assessing which method best suits our needs.

For more details about data used to build the models, see the [data](./data) page of this wiki. 

##<a href="http://en.wikipedia.org/wiki/Poisson_process">Poisson Point Process</a>
The Poisson process models the waiting time between events, in our case a bike arriving at or leaving the station. Because we assume the arrival and leaving processes are independent, the rates for these are modeled separately. 

Below, the number of bikes at a station is shown on the vertical axis, and time is on the horizontal axis. Bikes leaving the station are indicated with green arrows down and corresponding green dots on the time axis below. The Poisson process for bikes leaving the station models the time between these green dots. Likewise for the red dots that indicate bikes arriving at the station. 

<p align="center">
<img src="https://github.com/dssg/bikeshare/blob/master/for_wiki/poisson_schema.PNG?raw=true"/>
</p>

We implemented several types of models to predict the number of bikes that will be at a given station after a specified amount of time. Since we currently do not have  data that details which stations bikes were moving between, all models were fit with regard to a single station.

The predictor variables of the models are the current number of bikes at a station, the available slots at a station, the hour of the day, and the current temperature. In addition to these, the logistic models use an autoregressive structure that incorporates the number of bikes at a station fifteen and thirty minutes ago. 

Depending on the year of the observation, the number of bikes at a station is recorded either every minute or every two minutes. 

One issue we faced was that bikes arriving and departing were relatively rare because observations were so frequent. In order to make the bikes leaving and arriving a larger proportion of the data, we aggregated the data to intervals of fifteen minutes. There are several ways to choose the specific way to aggregate (taking the maximum, minimum, or average of the observations), and we are currently assessing which method best suits our needs.

For more details about data used to build the models, see the [data](./data) page of this wiki. 

##<a href="http://en.wikipedia.org/wiki/Poisson_process">Poisson Point Process</a>
The Poisson process is a model of the waiting time between events, in our case a bike leaving or arriving at the station. We make the reasonable assumption that the arriving and leaving processes are independent. This assumption allows us to model the rates for each of these processes separately. 

Below, the number of bikes at a station is shown on the vertical axis, and time is on the horizontal axis. Bikes leaving the station are indicated with green arrows down and corresponding green dots on the time axis below. Likewise the red dots indicate bikes arriving at the station. The Poisson process for bikes leaving the station models the time between these dots of the same color.

<p align="center">
<img src="https://github.com/dssg/bikeshare/blob/master/for_wiki/poisson_schema.PNG?raw=true"/>
</p>

To begin the simulation we first calculate the rate parameters:
<p align="center">
<img src="http://latex.codecogs.com/gif.latex?\lambda_{arrival} = \bar{X}_{arrival}\\ \lambda_{departure} = \bar{X}_{departure}" border="0"/>
</p>
We then add the rate parameters together for the simulation, and  the waiting time for either event (a bike arriving _or_ leaving) has a rate parameter <img src="http://latex.codecogs.com/gif.latex?\lambda_{departure}+\lambda_{arrival}" border="0"/>. 

To perform the simulation, we draw from an exponential distribution where <img src="http://latex.codecogs.com/gif.latex?\lambda = \lambda_{departure}+\lambda_{arrival}" border="0"/>. This gives us the time the next event happens but not what type of event it is. To decide whether the event is an arrival or departure, we flip a <img src="http://latex.codecogs.com/gif.latex?\hat{p}" border="0"/> coin where  

<p align="center">
<img src="http://latex.codecogs.com/gif.latex?\hat{p} = \mathbb{P}(arrival) = \frac{\lambda_{arrival}}{\lambda_{departure}+\lambda_{arrival}}" border="0"/>
</p>

and departure with probability <img src="http://latex.codecogs.com/gif.latex?1 -\mathbb{P}(arrival)" border="0"/>

We use this result to update the number of bikes at the station and simulate the waiting time to the next event.

If the simulation produces an arrival to a station that is already full, we treat that as though a rider showed up at the station but was unable to return his bike, and hence went to another station. The same is true of a departure from a station that is empty. This process ensures that the number of bikes produced by the simulation is between zero and the number of slots at the station.

##<a href="http://en.wikipedia.org/wiki/Logistic_regression">Binary Logistic Regression</a>
The binary logistic regression predicts the probability that any given slot at a station is full.  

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

## Other Methods Considered
We also tried ordinal logistic regression, linear regression, and k-nearest neighbors regression.  These methods were not as successful for predicting the number of bikes for a variety of reasons. K-nearest neighbors was unsuccessful because the homogeneity of observations resulted in the model not being able to differentiate between candidate neighbors that were exact matches for the unlabeled point. We encountered problems with linear regression because the lack of boundary constraints. We dismissed ordinal regression at this time because of implementation issues.