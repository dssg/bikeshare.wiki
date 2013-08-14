# Generalized Linear Models

## Gaussian
The Gaussian model assumes that the number of bikes at a station is a continuous outcome, and that the number of bikes is a combination of the effects of the predictor variables and some error, which is normally distributed with mean zero and a constant variance. 

[insert model equation]

This model does not impose any limits on the values the outcome variable can take. This means that the model could predict there will be 25 bikes at a station with only 20 slots. Because this is nonsensical given our prediction goals, we decided to look into other models.

## Binary Logistic Regression
The binary logistic regression predicts the probability of any given slot at the station being full. To find the expected number of bikes at a station, the probability of a slot being full is multiplied by the number of slots at the station. 

[model equation]

## Ordinal Logistic Regression

