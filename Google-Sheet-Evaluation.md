## **Model performance evaluation with Google Sheets**

1) Open Google Sheets, edit the file name-"NFLX-Evaluation"
2) Enter this formula on cell A1--> =GOOGLEFINANCE("NFLX,"price",DATE(2022,6,10),DATE(2023,6,10)), press enter

The picture should be appeared as below.

![image](https://github.com/RusnaAida24/NFLX-prediction-Prophet/assets/92347993/ecfa8d60-6dea-4ae5-a7a8-9509cbba76e2)


3) Change the column A type into the format of number-date 
4) Import downloaded forecast file from local computer and place it in the new sheets
5) Copy and paste column "yhat" from forecast to the first sheet (column C). "yhat" column should has 30 rows more than "date" and "close" columns. Change the format of column "yhat" into number-financial
6) Click Ctrl+A and start to create the charts

![NFLX-Evaluation](https://github.com/RusnaAida24/NFLX-prediction-Prophet/assets/92347993/efffd0a5-f523-4370-91ce-e40244896361)

Based on the chart, actual value(blue line) is higher than forecasted value(red line) means Netflix stock price is going down. It is a good selling opportunity and bad buying opportunity.
