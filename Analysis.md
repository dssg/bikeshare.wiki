We began our project with exploratory analysis of bike share programs. Exploratory analysis is nothing more than glorified data sleuthing: we wanted a holistic understanding of bike share usage patterns.

We started by looking at the bike share program in Boston and its general daily usage patterns. To do this, we examined each station individually and looked at each minute during the day (00:00, 00:01, 00:02, etc). For each minute, we determined the average number of bikes available as well as the standard deviation at each minute. 

What we found is that the general trends (in terms of mean number of bikes) in many stations seem to be complementary. 

<p align="center">
<img src="https://raw.github.com/dssg/bikeshare/master/for_wiki/Cambridge%20St.%20at%20Joy%20St..png"/>
</p>

<p align="center">
<img src="https://raw.github.com/dssg/bikeshare/master/for_wiki/Colleges%20of%20the%20Fenway.png"/>
</p>

Although these trends appear to be perfectly aligned, the standard deviation of each are alarmingly high. Whatever the reason for the high variability in the data, the uncertainty implies that simple averages are not at all sufficient to predict the the number of bikes available at a station on an arbitrary day. 

Many characteristics of an average day might account for the variability in number of bikes. For example, bike share usage certainly varies on whether it is a weekend or weekday, whether it is raining outside, and whether there is a big event happening at Simmons College (in the case of the station near Fenway). In our model building process, we tried to factor some of these characteristics into our models but weather and event data could both be incorporated more extensively into the data exploration process.