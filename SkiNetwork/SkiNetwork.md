---
layout: default
title: North American Ski Network
permalink: /SkiNetwork/
use_math: true
---


### **Lagged Correlations Between Snowfall**
***12/12/2026***

Is there a clear timelagged relationship between snowfall and ski resorts? I used the past 4 years of OpenGeo data restricted to winters. Using ARIMA, I CV split and grid searched the best parameters for prediction (p, q between 0 and 5). This helped me identify the best estimated snowfall lag between resorts. I only allowed for edges to form between the nearest geographic neighbors (k = 3, after initially trying k = 5) and for sufficiently strong relationships. This was also my first experience with custom icons, which I scraped from [ZRankings](https://www.zrankings.com/). 

<iframe src="lag_network.html" width="80%" height="500px" style="border:none;"></iframe>

Test results are positive, but more assessment should be done. ARIMA slightly reduced mean RMSE from the baseline ARMA model, but overall mean tested R-squared is low. Coefficients on edges seem pretty small (maximum value is 1), so the lack of high percent strength is troubling, especially since the weather system should be more predictable because meteorologists have been doing it forever. Next I will develop a forecasting tool using the model and see if we may assess some predictions. The simple conclusion is if you see this model and know it is snowing in X location, you can form a path from X to Y and penalize confidence at each step. I think accounting for certain meteorological tendencies (El Nino) on a wider range of data would be advantageous for the model. I'm also a little skeptical of ARIMA and it's error distribution assumptions, so maybe a Tweedie GLM would be helpful.

Another note: the digraph has the same confounding issues as any experimental design. If X leads Y and X leads Z, then any Y-Z relationship should be scrutinized. This is a classical instance of confounding variables. Inference should be conducted using shortest paths only to minimize the confounding effects.
