After getting data, we began our project with exploratory analysis of bike share systems. Exploratory analysis is nothing more than glorified data sleuthing: we wanted a holistic understanding of bike share usage patterns.

We started by exploring Boston's bike share system in Boston and its general daily usage patterns. To do this, we examined each station individually and looked at each minute during the day (00:00, 00:01, 00:02, etc). For each minute, we determined the average number of bikes available as well as the standard deviation at each minute. 

What we found is that the general bike availability trends - the mean number of bikes at a station across the day - in many stations seem to be complementary. 

<p align="center">
<img src="https://raw.github.com/dssg/bikeshare/master/for_wiki/Cambridge%20St.%20at%20Joy%20St..png"/>
</p>

<p align="center">
<img src="https://raw.github.com/dssg/bikeshare/master/for_wiki/Colleges%20of%20the%20Fenway.png"/>
</p>

Although the mean-bikes-by-minute at these stations seem perfectly aligned, the standard deviation of the distribution of bikes at each minute of the day is alarmingly high. The *mean* number of bikes at Cambridge St. maybe be 8.2 at 8:00am, but there's a huge spread around that - many days have lots of extra (or fewer) bikes. 

Whatever the reason for the high variability in the data, it suggests that simple averages are not at all sufficient to predict the the number of bikes available at a station on an arbitrary day. In other words, if you predict that the number of bikes at 8:00am at Cambridge St is 8.2, you're going to be wrong much of the time. 

To do better, we need to build a predictive model that captures the forces that are causing so much variation in bikes from one day to another.

Many characteristics of an average day might account for the variability in number of bikes. For example, bike share usage certainly varies on whether it is a weekend or weekday, whether it is raining outside, and whether there is a big event happening at Simmons College (in the case of the station near Fenway). We factored some of these characteristics into [our models](https://github.com/dssg/bikeshare/wiki/methodology).