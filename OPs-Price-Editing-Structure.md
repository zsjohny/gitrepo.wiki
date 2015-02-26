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
Commission Setting per booking OVERWRITES Commission Setting per Cruise OVERWRITES Default Commission Settings

```python
Total Price = Total(Cruise Fare) + Total(Breakdowns)
```
```python
Commission of Affiliate = Total(Gross Price+SUM(Total(Commissionable Price Component)))*Affiliate Commission% + Fixed Affiliate Commission Value
```
```python
Commission of YLLY = Total(Gross Price + SUM(Total(Commissionable Price Component)))*YLLY Commission% + Fixed YLLY Commission Value
```
```python
Profit of YLLY = Commission of YLLY - Commission of Affiliate + SUM(Markups)
```

p.s.  



Open Image:  [Open Image](https://github.com/360youlun/youlun/wiki/assets/price.png)
![](https://github.com/360youlun/youlun/wiki/assets/price.png)