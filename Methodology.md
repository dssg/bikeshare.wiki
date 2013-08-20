We implemented several types of model to predict the number of bikes that will be at a given station. We are in the process of assessing the predictive power of these models, but here is a brief outline of the approaches.

## Poisson Point Process
The Poisson process models the rate of bikes arriving at and leaving the station. Because we assume the arrival and leaving processes are independent, the rates for these are modeled separately. 

<p align="center">
<img src="https://github.com/dssg/bikeshare/blob/master/for_wiki/poisson_schema.PNG?raw=true"/>
</p>

## Binary Logistic Regression
The binary logistic regression predicts the probability of any given slot at the station being full. To find the expected number of bikes at a station, the probability of a slot being full is multiplied by the number of slots at the station. 

<img src="http://latex.codecogs.com/gif.latex?p(x) = \frac{1}{1-e^{-(\beta_0 + \beta_1*hour + \beta_2*\mathbb{I}(weekend) +\beta_3 * temperature)}}" border="0"/>

## Ordinal Logistic Regression
The ordinal logistic regression uses the same regressors as the binary logistic regression.  However, rather than modeling the probability of a single slot being full, the ordinal logistic regression models the breaks in the logit function that determine which of the possible states (empty, one bike, two bikes, ..., full) is most likely. 

[model equation]

## Gaussian
The Gaussian model assumes that the number of bikes at a station is a continuous outcome, and that the number of bikes is a combination of the effects of the predictor variables and some error, which is normally distributed with mean zero and a constant variance. 

[insert model equation]

This model does not impose any limits on the values the outcome variable can take. This means that the model could predict there will be 25 bikes at a station with only 20 slots. Because this is nonsensical given our prediction goals, we decided to look into other models.