# Stock-Trends-using-Dynamic-Time-Warping-DTW-and-Machine-Learning
Clustering S&amp;P 500 Stock Trends using Dynamic Time Warping (DTW) and Machine Learning 
S&P 500 Time-Series Clustering with Dynamic Time Warping (DTW)
This project groups S&P 500 companies based on their historical weekly stock price trajectories from January 2023 through December 2026. Rather than relying on standard Euclidean distance metrics—which fail to capture delayed or phase-shifted market trends—this project uses Dynamic Time Warping (DTW) combined with K-Means Clustering to identify robust, structurally similar performance patterns.

🛠️ Tech Stack & Key Libraries
Data Acquisition: yfinance (Yahoo Finance API) and pandas (for scraping Wikipedia).
Machine Learning & Clustering: tslearn (for parallelized TimeSeriesKMeans and silhouette_score).
Visualization: matplotlib and seaborn.
Data Manipulation: numpy and pandas.
📋 Project Workflow
1. Data Acquisition & Preprocessing
Scraping S&P 500 Tickers: Pulled the active S&P 500 stock list from Wikipedia.
Market Data Retrieval: Downloaded weekly adjusted closing prices spanning nearly 4 years (2023–2026).
Data Cleaning:
Dropped tickers with completely missing values.
Enforced a threshold requiring at least 80% of historical weekly data to be present.
Applied forward-filling followed by backward-filling (ffill().bfill()) to handle temporary gaps in data.
2. Hyperparameter Tuning (Optimal $k$$k$ Sweep)
Evaluated the Sum of Squared Distances (Inertia/SSD) across potential cluster sizes ($k = 10$$k = 10$ to $k = 140$$k = 140$) in increments of 10.
Utilized parallel processing (n_jobs=-1) to accelerate the highly intensive DTW distance matrix calculations.
Used the Elbow Method to visualize the diminishing returns of increasing cluster counts.
3. Model Development & Evaluation
Selected $k = 25$$k = 25$ to segment the cleaned asset universe.
Fit a TimeSeriesKMeans model using the DTW metric to capture temporal alignments.
Calculated a DTW Silhouette Score of 0.3404 over 495 samples to evaluate cluster coherence and separation.
4. Cluster Visualizations & Analysis
Normalized all time-series prices relative to their starting values ($Price_{t} / Price_{0}$$Price_{t} / Price_{0}$) to evaluate relative growth percentages rather than nominal scale.
Iterated over each cluster to output comparative trendlines, making it easy to identify:
Hyper-growth stocks (such as high-momentum tech firms grouped in Cluster 6).
Highly stable, low-volatility assets.
Assets going through identical corrections or recovery cycles.
📈 Key Findings
Temporal Invariance: DTW successfully clusters together companies with similar business and growth trajectories even if one lags behind the other by several weeks.
Practical Applications: This model can be used to construct market-neutral pair trading strategies, discover hidden sector correlations, and improve asset allocation strategies in a diversified portfolio.
