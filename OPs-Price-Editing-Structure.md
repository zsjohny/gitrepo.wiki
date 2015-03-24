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
Total(Cruise Fare) = Total(Gross Price) + Total(NCF)
```

#### 3. Breakdown Section:
Breakdown Section: This Section can be different when LIVE or NOT. Price Components of this section CAN be deleted.

* Live: 

|Dynamic Based on VT API Breakdowns |
|------------------------------------|

* Non- Live: 

|Taxes|Port Fee|
|-------|------|

* Addable:
Other Breakdown Price Components may be added from dropdown list:

 * Shore Excursion
 * Visa Fee
 * Addins

p.s.Addins has no markup field

#### 4. Settlement Section: 

By default for each Booking, 
* YLLY Commissions are reading from http://en.ylly.com/admin/web/cruiseline/
Affiliate Commissions are reading from http://en.ylly.com/admin/agency/affiliate/
* However, Both YLLY and Affiliate Commission are still editable PER BOOKING. 
Commission Setting per booking OVERRIDES Commission Setting per Cruise OVERRIDES Default Commission Settings

```python
Total Price = Total(Cruise Fare) + Total(Breakdowns)
```
```python
Commission of Affiliate = (Total(Gross Price)+SUM(Total(Commissionable Price Components)))*Affiliate Commission% + Fixed Affiliate Commission Value
```
```python
Commission of YLLY = (getPrice(Gross Price)+SUM(getPrice(Commissionable Price Components)))*Affiliate Commission% + Fixed Affiliate Commission Value
```
```python
Profit of YLLY = Commission of YLLY - Commission of Affiliate + SUM(Markups)
```

#### 5. Example: 
Assumption: 
* Commission for Our Affiliate A is 10%
* OPs found the best price from Supplier S, S is Tourico for example
* Commission YLLY get from Tourico is 15%
* Here Affiliate A is booking a cruise from Tourico, then...

```python
Supplier Name: Tourico
Cruise Fare: 12345.00 + 200 = 12545.00
NCF: 2000.00 + 200 = 2200.00
Gross Price: 10345.00 + 0 = 10345.0

Tax: 300.00 + 0 = 300.00
Port Fee: 600.00 + 0 = 600.00

Total Price : 12545.00 + 300.00 + 600.00 = 13445.00
Commission of Affiliate : 10345.00 * 10% = 1034.50

Commission of YLLY: 10345.00 * 15% = 1551.75
Profit of YLLY: 1551.75 - 1034.50 + 200 = 717.25
```

Price Editing Structure:  [Open Image](https://github.com/360youlun/youlun/wiki/assets/price.png)
![](https://github.com/360youlun/youlun/wiki/assets/price.png)