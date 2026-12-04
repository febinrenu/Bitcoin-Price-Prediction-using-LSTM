# Bitcoin Price Prediction using LSTM

> Case study: [febin-renu.vercel.app/work/bitcoin-lstm](https://febin-renu.vercel.app/work/bitcoin-lstm)  
> Part of the portfolio of [Febin K Renu](https://febin-renu.vercel.app).

## Overview

This project focuses on predicting the price of Bitcoin using Long Short-Term Memory (LSTM) networks. LSTM is a type of recurrent neural network (RNN) that is well-suited for time series forecasting tasks due to its ability to learn long-term dependencies. The project involves data preprocessing, building an LSTM model, training the model on historical Bitcoin price data, and evaluating its performance.

## Features

- Data exploration and preprocessing
- Building and training the LSTM model
- Evaluating model performance
- Visualizing predictions vs actual prices

## Prerequisites

Make sure you have the following installed:

- Python 3.7 or higher
- Jupyter Notebook or any Python IDE

## Installation

Clone the repository:

```
git clone https://github.com/febinrenu/Bitcoin-Price-Prediction-using-LSTM.git
cd Bitcoin-Price-Prediction-using-LSTM
```
## Usage

Open the Jupyter Notebook

Navigate to and open Bitcoin_Price_Prediction.ipynb.

Run the cells sequentially to:

- Explore and preprocess the data
- Build and train the LSTM model
- Evaluate the model and visualize the results

## Project Structure

```
Bitcoin-Price-Prediction-using-LSTM/
│
├── data/
│   └── bitcoin_price.csv
│
├── models/
│   └── lstm_model.h5
│
├── notebooks/
│   └── Bitcoin_Price_Prediction.ipynb
│
├── README.md
└── requirements.txt
```

## Results

After training the model, the predictions are plotted against the actual prices to visualize the model's performance. The notebook contains detailed steps and explanations.

## Contributing

Contributions are welcome! Please fork the repository and submit a pull request for any enhancements or bug fixes.

## Acknowledgements

The LSTM implementation is inspired by various tutorials and examples available online.

Special thanks to the contributors of open-source libraries such as TensorFlow, Keras, and pandas.


