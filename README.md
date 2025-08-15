# Seoul-Bike-Demand-Forecasting-Public


### 
The dataset contains hourly Seoul bike rental records along with weather and temporal attributes such as temperature, humidity, wind speed, visibility, dew point, solar radiation, rainfall, snowfall, season, holiday status, and whether the rental service was operating. The objective is to analyze patterns in demand to support operational decisions for minimizing customer waiting times by ensuring an adequate bike supply.

The analysis is conducted in several stages:

Demand Distribution Analysis, examining hourly, seasonal, and weekday variations in rentals to interpret behavioral trends.

Holiday Effect Testing, using boxplots and statistical hypothesis tests, Anderson–Darling for normality, followed by two-sample t-test or Kruskal–Wallis test, to determine whether rental counts differ significantly between holidays and non-holidays.

Feature Selection, applying correlation analysis and the Lasso algorithm to identify variables most predictive of rental demand.

Forecasting Models, implementing ARIMA for time series prediction, Linear Regression (with selected features), and Random Forest (with all features) to forecast demand. Model performance is evaluated using R^2 and MSE. Overfitting prevention strategies are applied where relevant.

Future Forecast, the best-performing model is selected and used to predict demand for the three days following the last available observation.

Python libraries used include SciPy, scikit-learn, statsmodels and pandas.
