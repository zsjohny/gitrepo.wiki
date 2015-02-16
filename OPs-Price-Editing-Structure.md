#### 1. Price Component: 
Price Component is a certain type of Price Entity used in our Price Model. Generally Speaking Each Price Component may have five parts or less: 

|getPrice|Markup|Total|Footnote|Commissionable|
|-------|-------|-------|-------|-------|

For example: Cruise Fare, Gross Price, NCF, Taxes, Port Fess

#### 2. Price Section: 
Basic Section: This Section is always there no matter LIVE or NOT.

|Cruise Fare|Gross Price|NCF|
|-------|-------|-------|

#### 3. Breakdown Section:
Breakdown Section: This Section can be different when LIVE or NOT.

* Live: 

|Dynamic Based on VT API Breakdowns |
|------------------------------------|

* Non- Live: 

|Taxes|Port Fee|
|-------|------|

Open Image:  [Open Image](https://github.com/360youlun/youlun/wiki/assets/price.png)
![](https://github.com/360youlun/youlun/wiki/assets/price.png)