**Trader Performance vs Market Sentiment Analysis**
    
Google Colab Notebook:

https://colab.research.google.com/drive/1VuAZwWr7y7QvKuhAxzGKo2e9vUUqqgZj?usp=sharing

 Note: Due to GitHub file size limitations, large CSV files are not uploaded to the repository.  
The datasets were loaded directly into Google Colab for analysis.


Overview:

This project analyzes the relationship between trader performance and market sentiment in the cryptocurrency market. The goal is to understand how trader profitability, risk behavior, and positioning change across different market sentiment phases such as Fear and Greed.
The analysis combines historical trader data from Hyperliquid with the Bitcoin Fear & Greed Index to uncover actionable insights that can support smarter trading strategies.

 A)Datasets Used:

1. Historical Trader Data (Hyperliquid)
Includes trade-level information such as execution price, trade size, side (buy/sell), timestamps, and closed PnL.

2. Bitcoin Market Sentiment Dataset (Fear & Greed Index)
  Provides daily market sentiment classifications including Fear, Greed, Extreme Fear, Extreme Greed, and Neutral.


B)Project Structure:

ds\_shruti\_ingle/

├── notebook\_1.ipynb

├── ds\_report.pdf

├── README.md

├── csv\_files/

│ ├── cleaned\_historical\_trader\_data.csv

│ └── final\_market\_sentiment.csv

└── outputs/

├── avg\_pnl\_by\_sentiment.png

└── pnl\_by\_position.png


C) Methodology:

\- Cleaned and standardized both datasets for consistency.

\- Converted timestamps into datetime format and normalized them to daily granularity.

\- Merged trader data with market sentiment using the date column.

\- Performed feature engineering such as profit/loss flags and position type (long/short).

\- Conducted exploratory data analysis to compare trader behavior across sentiment phases.

\- Visualized key findings to support insights.


D) Key Insights:

\- Traders achieve **higher average profitability during Greed phases** compared to Fear periods.

\- Trade sizes and risk-taking behavior increase during Greed, reflecting higher market confidence.

\- Long positions perform better during Greed, while short positions show stronger performance during Fear.

\- Extreme market sentiment amplifies both potential profits and risks.


E) Tools & Technologies:

\- Python

\- Pandas

\- NumPy

\- Matplotlib

\- Google Colab



G) How to Run:

1\. Open `notebook\_1.ipynb` using the Google Colab link.

2\. Run all cells sequentially from top to bottom.

3\. Review generated charts in the `outputs/` folder.

4\. Refer to `ds\_report.pdf` for summarized insights and conclusions.








