FinnTS exposes a single ```forecast_time_series``` function that uses ensemble techniques to try out different time series models and produce a single reconciliable function. It requires one to input data in a particular format ([details](https://www.example.com/my%20great%20page)). This document provides a brief overview of the individual code components that build up ```forecast_time_series```.

1. Load environment
2. Verify and validate forecasting inputs
3. Configure forecasting run
4. Data preparation
5. Model Fitting (per combo)
    1. Model factory
    2. Recipe factory
    3. Job scheduler
        * Sequential
        * Parallel (Ownbox, and Azure Batch)
    4. Model selection
        * Best Averages
        * Ensembles
6. Backtesting & Model Results
7. Forecasting Reconciliation
