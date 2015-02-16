#### 1. Price Component: 
Price Component is a certain type of Price Entity used in our Price Model. Generally Speaking Each Price Component may have six parts: 

|getPrice|Markup|Total|Footnote|Commissionable|Delete|
|-------|-------|-------|-------|-------|------|

```python
Total = getPrice + Markup
```

For example: Cruise Fare, Gross Price, NCF, Taxes, Port Fess

p.s.: Number of Parts can be different from each Price Component.For example Cruise Fare has no commissionable since we use its Gross Price to calculate commission. Addins has no Markup sine itself is extra money will be charged, such as Bank wire transfer Fee.

#### 2. Price Section: 
Basic Section: This Section is always there no matter LIVE or NOT. Below Price Components CANNOT be deleted.

|Cruise Fare|Gross Price|NCF|
|-------|-------|-------|

```python
Cruise Fare = Gross Price + NCF
```

#### 3. Breakdown Section:
Breakdown Section: This Section can be different when LIVE or NOT. Price Components of this section CAN be deleted.

* Live: 

|Dynamic Based on VT API Breakdowns |
|------------------------------------|

* Non- Live: 

|Taxes|Port Fee|
|-------|------|

Open Image:  [Open Image](https://github.com/360youlun/youlun/wiki/assets/price.png)
![](https://github.com/360youlun/youlun/wiki/assets/price.png)