# FinTech Portfolio Analysis: Monte Carlo Simulation and Stock Clustering
## Author: Prince John Alexander Iornongu-Emmanuel

# Project Overview
This repository contains an advanced financial data analytics framework that implements predictive modeling and unsupervised machine learning algorithms on global equities. The project is split into two primary components:
1. Time-Series Forecasting: Utilizes a Geometric Brownian Motion (GBM) Monte Carlo Simulation to project future stock trajectories against a 14-day evaluation window.
2. Unsupervised Stock Clustering: Extracts structural behavior from global tech, finance, and consumer staples using K-Means Clustering optimized via the Elbow Method and reduced via Principal Component Analysis (PCA).

# Key Features
- Dynamic Data Ingestion: Automated data pipeline powered by yfinance pulling adjusted close parameters, historical prices, and underlying asset characteristics from 45+ blue-chip equities.
- Geometric Brownian Motion Engine: Simulates 1,000 algorithmic forecasting paths calculating structural statistical metrics (MAPE, RMSE, MAE, MSE) dynamically based on user-inputted asset targets.
- Interactive Data Visualizations: Implements robust Plotly fan charts complete with 5th, 50th, and 95th analytical percentile boundaries, heatmaps, and standalone interactive candlestick profiles.
- Quantitative Micro-Structuring: Extracts core indicators (ATR, RSI, EMA, SMA, Volume) alongside Polynomial Feature Engineering Expansion to segregate equities into functional behavior clusters.

# Tech Stack & Dependencies 
- Core Language: Python 3.8+
- Data Manipulation: numpy, pandas
- Scientific Computing: scipy
- Machine Learning & Engineering: scikit-learn
- Visualization Engines: plotly, matplotlib
