##Simulated number of bikes 
Using the rate parameters estimated by the Poisson model and the current number of bikes at a station, we can simulate the stochastic process and infer bike availability in the future. 

![stations_over_time](https://github.com/dssg/bikeshare/blob/master/for_wiki/poisson_simulated_number_of_bikes.PNG?raw=true)

Not only can we simulate conditional distribution, but we can also use the simulation to find the probability that a station will be empty or full within the next hour. 


## Mean Squared Error Validation

To validate our model, we used out-of-sample validation with a rolling time window. We used the first year of data to train our model and predicted, in 15-minute increments, the hour after the training set ended. We then added one day and one hour to our training set and repeated the process. Hence if our first predictions were for a Monday from 9 A.M. to 10 A.M., the second predictions are for a Tuesday from 10 A.M. to 11 A.M. As the size of the training set increases, we predict for times and dates throughout the week. 

We compared our predictions to the actual number of bikes at a station using mean squared error (MSE). We looked at two different versions of MSE: one that focused on the expected number of bikes and one in terms of the probability that a station would be empty or full. For each version, we calculated MSE 15 minutes, 30 minutes, 45 minutes, and 60 minutes in the future. 

To calculate MSE in terms of expected number of bikes, we used our Poisson model to predict the number of bikes at a station. So for example, the MSE at 15 minutes is calculated using

<img src="http://latex.codecogs.com/gif.latex?Error_{15\ min} = \frac{1}{n} \sum (predicted\ bikes_{15\ min} - actual\ bikes_{15\ min})^2" border="0"/>
 
where n is the number of times the model is fit using the rolling training set process described above.

Below is the plot of MSE in terms of number of bikes for several time points after the end of the training window. 

![stations_over_time](https://github.com/dssg/bikeshare/blob/master/for_wiki/mse_poisson_bikes.png?raw=true)

We also compared the predicted probability, predicted by the simulation described above, of a station being empty or full to an indicator of whether the station was actually empty or full. 

<img src="http://latex.codecogs.com/gif.latex?Error_{15\ min} = \frac{1}{n} \sum (predicted\ probability\ empty_{15\ min} - \mathbb{I}(actually\ empty_{15\ min}))^2" border="0"/>

where n is the number of times the model is fit using the rolling training set process described above.

![stations_over_time](https://github.com/dssg/bikeshare/blob/master/for_wiki/mse_ind_poisson.png?raw=true)