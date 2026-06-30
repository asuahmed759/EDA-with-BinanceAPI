# EDA with Binance API

Exploratory Data Analysis (EDA) on cryptocurrency market data fetched live from the [Binance API](https://www.binance.com/en/binance-api), using the `python-binance` library.

## Overview

This project connects to Binance, pulls market data such as ticker prices and historical candlestick (kline) data, and explores it using `pandas` for data manipulation and `matplotlib` / `mplfinance` for visualization.

## Features

- Authenticate with the Binance API
- Fetch all current ticker prices
- Fetch historical OHLCV (kline) data for a given trading pair
- Clean and structure the data with pandas
- Visualize price trends and candlestick charts

## Project Structure

```
.
├── EDA_using_Binance.ipynb   # Main analysis notebook
├── requirements.txt          # Python dependencies
├── .env.example               # Template for environment variables
└── README.md
```

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>
```

### 2. Create a virtual environment (recommended)

```bash
python -m venv edavenv
edavenv\Scripts\activate      # Windows
source edavenv/bin/activate   # macOS/Linux
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure API credentials

Create a free Binance account and generate an API key/secret from your [API Management page](https://www.binance.com/en/my/settings/api-management).

Copy `.env.example` to `.env` and fill in your credentials:

```bash
cp .env.example .env
```

```
BINANCE_API_KEY=your_api_key_here
BINANCE_API_SECRET=your_api_secret_here
```

> **Never commit your `.env` file.** It is already excluded via `.gitignore`.

### 5. Run the notebook

Open `EDA_using_Binance.ipynb` in Jupyter or VS Code and run the cells.

## Notes

- A read-only API key is sufficient for this project — no trading permissions are required.
- If you're accessing the Binance API from a region where it's restricted, you may need a VPN to connect successfully.

## License

This project is for educational purposes.
