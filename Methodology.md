We implemented several different models to predict the number of bikes that will be at a station after a specified amount of time. We had the most success with an autoregressive **binomial logistic model** and a **Poisson Point Process model** that simulates the behavior of bikes leaving and arriving at a station. We detail both of these models below.

**Note**: because we did not have access to bikeshare trip data, which details which stations bikes move between, we fit the models to each station individually instead of modeling the system as a network using graphical models or similar techniques.

###Background: Predictors and Data Aggregation
The predictor variables of the models are 

- the current number of bikes at a station
- the available slots at a station
- the hour of the day
- the current temperature
- the current precipitation 

In addition to these, the logistic model uses an autoregressive structure that incorporates the number of bikes at a station fifteen and thirty minutes ago. 

Depending on the year of the observation, the number of bikes at a station is recorded either every minute or every two minutes. 

One issue we faced was that bikes arriving and departing were relatively rare events because observations were so frequent. In order to make the bikes leaving and arriving a larger proportion of the data, we aggregated the data:

- For the binomial logistic model, to we aggregated the number of bikes to intervals of fifteen minutes. There are several ways to choose the specific way to aggregate - taking the maximum, minimum, or average of the number of bikes in a fifteen minute period. We are currently assessing which method best suits our needs.
- For the Poisson model, we inferred bike arrival and departure events from the bike availability interval observations and counted how many events there were each hour.

###Incorporating Rebalancing Data Into the Model
We also wanted to take into account the effect of the bike share trucks. Our model's goal is to predict which stations will be empty or full if no action is taken by dispatchers. To get a clear picture of this, we needed to incorporate rebalancing data into the data provided about the number of bikes at a station. In this way we separated the changes in the number of bikes into changes caused by bike share rebalancers - deliberately adding or removing bikes to empty or full stations - and changes caused by riders. 

We adjusted the bike availability data, and built our model only using changes caused by riders, which reflected what the state of the station would have been without rebalancing. 

We are currently assessing how much taking into account these rebalancing events affects our predictions of stations being empty or full. Our intuition is that our models will not be very sensitive to the relatively rare rebalancing events, but we are running experiments to test this hypothesis. If the models are not particularly sensitive, we will most likely not use rebalancing data going forward because of the overhead of constantly gathering and incorporating this additional data source.

For more details about data used to build the models, see the [data](./data) page of this wiki. 

##<a href="http://en.wikipedia.org/wiki/Poisson_process">Poisson Point Process</a>
The Poisson process is a model of the waiting time between events, in our case a bike leaving or arriving at the station. We make the reasonable assumption that the arriving and leaving processes are independent. This assumption allows us to model the rates for each of these processes separately. 

To get a sense of what this model is doing, let's take a look at an example. 

<p align="center">
<img src="https://github.com/dssg/bikeshare/blob/master/for_wiki/poisson_schema.PNG?raw=true"/>
</p>

Here, the number of bikes at a station is shown on the vertical axis, and time is on the horizontal axis. Bikes leaving the station are indicated with green arrows down and corresponding green dots on the time axis below. Likewise the red dots indicate bikes arriving at the station. The Poisson process models the *time between these dots of the same color*.

To prepare the data for the simulation, we separately count up the number of bikes that arrived and the number of bikes that left the station during each hourly time period in our data. This data munging was performed with the <a href="http://pandas.pydata.org/">pandas</a> Python package. 

To perform the simulation, we draw from an exponential distribution where 
<p align="center">
<img src="http://latex.codecogs.com/gif.latex?\lambda = \lambda_{departure}+\lambda_{arrival}" border="0"/>
</p> To get a sense for how we calculate the <img src="http://latex.codecogs.com/gif.latex?\lambda" border="0"/>s, let's look at how we calculate <img src="http://latex.codecogs.com/gif.latex?\lambda_{arrival}" border="0"/>. Let <img src="http://latex.codecogs.com/gif.latex?Y_{ij}" border="0"/>  to be the number of arrivals in hour i on day j where 
<p align="center">
<img src="http://latex.codecogs.com/gif.latex?Y_{ij} ~ Poisson(\lambda_{ij})" border="0"/> 
</p>
and 
<p align="center">
<img src="http://latex.codecogs.com/gif.latex?log(\lambda_{ij}) = alpha_i + beta_j + gamma_j" border="0"/>,
</p> and <img src="http://latex.codecogs.com/gif.latex?\alpha_i" border="0"/> is the hour indicator 
, <img src="http://latex.codecogs.com/gif.latex?\beta_j" border="0"/> is the month indicator
and <img src="http://latex.codecogs.com/gif.latex?\gamma_j" border="0"/> is the weekend indicator. To obtain <img src="http://latex.codecogs.com/gif.latex?\lambda_{arrival}"border="0"/> at a particular day and time, we use Maximum Likelihood Estimate to the calculate estimated coefficients <img src="http://latex.codecogs.com/gif.latex?\hat{\alpha_i}, \hat{\beta_j}, \hat{\gamma_j}"border="0"/>. We do a similar calculation to obtain <img src="http://latex.codecogs.com/gif.latex?\lambda_{departure}" border="0"/> and then we sum them to get <img src="http://latex.codecogs.com/gif.latex?\lambda" border="0"/>. We estimated the model using the Python package <a href="http://statsmodels.sourceforge.net/">statsmodels</a>.

To perform the simulation, we draw from an exponential distribution where <img src="http://latex.codecogs.com/gif.latex?\lambda = \lambda_{departure}+\lambda_{arrival}" border="0"/>. This gives us the time the next event happens but not what type of event it is. To decide whether the event is an arrival or departure, we flip a <img src="http://latex.codecogs.com/gif.latex?\hat{p}" border="0"/> coin where  

<p align="center">
<img src="http://latex.codecogs.com/gif.latex?\hat{p} = \mathbb{P}(arrival) = \frac{\lambda_{arrival}}{\lambda_{departure}+\lambda_{arrival}}" border="0"/>
</p>

We use this result to update the number of bikes at the station and simulate the waiting time to the next event.

If the simulation produces an arrival to a station that is already full, we treat that as though a rider showed up at the station but was unable to return his bike, and hence went to another station. The same is true of a departure from a station that is empty. This process ensures that the number of bikes produced by the simulation is between zero and the number of slots at the station.

##<a href="http://en.wikipedia.org/wiki/Logistic_regression">Binomial Logistic Regression</a>
Instead of predicting arrivals and departures at the station across a period of time, the binary logistic regression directly **predicts the number of bikes** at the station at the end of the time interval. It does this by predicting the probability that any given dock at a station is full, and multiplying that times the number of docks at the station.

To incorporate the current number of bikes at the station, as well as the number of bikes 15 and 30 minutes ago, the Python package <a href="http://statsmodels.sourceforge.net/">statsmodels</a> uses the log odds of the probability of a slot being full. At any observation, we can estimate the probability of a slot being full as 

<p align="center">
<img src="http://latex.codecogs.com/gif.latex?\hat{p} = \frac{number\ of\ bikes\ available}{number\ of\ slots\ available}" border="0"/>
</p>

and the log odds as

<p align="center">
<img src="http://latex.codecogs.com/gif.latex?log\ odds(\hat{p}) = log(\frac{\hat{p}}{1 - \hat{p}})" border="0"/>
</p>

With the incorporation of these three log odds predictors (i.e., the log odds for the current time, 15 minutes ago, and 30 minutes ago) along with the inclusion of the temporal and temperature predictor variables, the equation that models the probability of a slot being full is

<p align="center">
<img src="http://latex.codecogs.com/gif.latex?\hat{p}_{15\ min\ from\ now} = \frac{1}{1-e^{-\delta}}" border="0"/>
</p>

<p align="center">
<img src="http://latex.codecogs.com/gif.latex?where\ \delta = \beta_0 + \beta_1*hour + \beta_2*\mathbb{I}[weekend] +\beta_3 * temperature + \\ \beta_4*log\ odds\ \hat{p}_{now} + \beta_5*log\ odds\ \hat{p}_{15\ min\ ago} + \beta_6*log\ odds\ \hat{p}_{30\ min\ ago}" border="0"/>
</p>

This modeled probability can be used in the <a href="http://en.wikipedia.org/wiki/Binomial_distribution#Probability_mass_function">binomial probability mass function</a> to calculate the probability that there are k bikes at the station, where k = {0, 1, … , N} and N is the number of slots. For our purposes, k = 0 (i.e. the station is empty) and k = N (i.e., the station is full) are the most interesting cases. 

Once we run our model we can find the expected number of bikes at a station by multiplying the probability of a slot being full and N, the number of slots at the station.

## Other Methods
We also considered ordinal logistic regression, linear regression, and k-nearest neighbors regression.  These methods were not as successful for predicting the number of bikes for a variety of reasons. K-nearest neighbors was unsuccessful because the homogeneity of observations resulted in the model not being able to differentiate between candidate neighbors that were exact matches for the unlabeled point. We encountered problems with linear regression because the lack of boundary constraints. We dismissed ordinal regression because of implementation issues.