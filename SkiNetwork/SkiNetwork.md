---
layout: default
title: North American Ski Network
permalink: /SkiNetwork/
use_math: true
---


### **Lagged Correlations Between Snowfall**
***12/12/2026***

I'd rather be on the slopes than coding, but there is only so much snow in Montana right now and my skis aren't waxed. Until then, finding a clear timelagged relationship between resorts to identify a storm chasing path is the next best thing. I used the past 4 years of OpenGeo data restricted to winters. Using ARIMA, I CV split and grid searched the best parameters for prediction (p, q between 0 and 5). This helped me identify the best estimated snowfall lag between resorts. I only allowed for edges to form between the nearest geographic neighbors (k = 3, after initially trying k = 5) and for sufficiently strong relationships. This was also my first experience with custom icons, which I scraped from [ZRankings](https://www.zrankings.com/). 

<iframe src="lag_network.html" width="100%" height="500px" style="border:none;"></iframe>

Test results are positive, but more assessment should be done. ARIMA slightly reduced mean RMSE from the baseline ARMA model, but overall mean tested R-squared is low. Coefficients on edges seem pretty small (maximum value is 1), so the lack of high percent strength is troubling, especially since the weather system should be more predictable because meteorologists have been doing it forever. Next I will develop a forecasting tool using the model and see if we may assess some predictions. The simple conclusion is if you see this model and know it is snowing in X location, you can form a path from X to Y and penalize confidence at each step. I think accounting for certain meteorological tendencies (El Nino) on a wider range of data would be advantageous for the model. I'm sure meteorologists have a much more scientific approach to weather confidence, but this was a fun project to gauge relationships between resorts.

