# Stock Price Prediction with LSTM

An LSTM neural network that predicts the next-day closing price of a stock from its past prices.

## Data

- Daily prices downloaded with [yfinance](https://pypi.org/project/yfinance/): Apple (`AAPL`), 2015-01-01 to 2023-12-31, 2,264 trading days. Change `ticker` in the notebook to try another stock. An internet connection is needed to download the data.

## Method

1. Exploration: closing price plot with 50-day and 200-day moving averages.
2. Preprocessing: closing prices scaled to 0-1 with `MinMaxScaler`, then cut into windows of the previous 60 days.
3. Split: first 80% of days for training, last 20% for testing (in time order, not shuffled).
4. Model: two LSTM layers (50 units each) with Dropout, followed by Dense layers, trained for 5 epochs with the Adam optimizer.
5. Evaluation: predicted against actual prices on the test period, RMSE of about 6.76 USD.
6. A short forecast of future days is also plotted.

## Limitations

- Only past closing prices are used, with no news, market data or other stocks, so the model mostly follows recent price levels. Stock prices are very hard to predict, and this is a learning project, not a trading tool or financial advice.
- The scaler is fitted on the whole dataset before the split, which lets a little information from the test period leak into training. A stricter version would fit it on the training part only.
- One stock, one split and only 5 training epochs, with no hyperparameter tuning.
- The multi-day forecast feeds the model its own predictions, so errors grow with each day.

## How to run

```
pip install -r requirements.txt
jupyter notebook "Stock Price Prediction.ipynb"
```

## Tools

Python, Pandas, NumPy, yfinance, scikit-learn, TensorFlow/Keras, Matplotlib, Seaborn
