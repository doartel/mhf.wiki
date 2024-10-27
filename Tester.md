# Component description
The goal of the tester is to get data from the Time Series DataBase and to check if the arbitrage opportunity exists.

# Behaviour
The tester will run every day once the market data prices are up-to-date.
The tester will take the latest market data available.

# Technical description
* Python code
* QuantLib library for financial computations
* Cron job to trigger python code