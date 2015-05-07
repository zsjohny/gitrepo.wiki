# Introduction 
### Prices we're handling in our business logic:

##### 1. Supplier Price 
Supplier price(Sprice) is the total price from the Supplier(Cruise Line) Directly, it will contain everything that it can contain from the supplier at each stage, and it will be in the Currency returned from the Supplier as well. But the supplier may not provide part of the taxes, then Sprice will not contain taxes. I.E. Sprice always contains Cruise Fare, may or may not contain Taxes, Port Fees or other Fees however, depends on the Suppilier.

##### 2. Cruise Fare - including two parts: 

* **Non-Commissionable Fare** - Non-Commissionable Fare (NCF) is part of the Cruise Fare, and it is not Commissionable. 
* **Gross Price** - Gross Price is another part of the Cruise Fare, and it is Commissionable. 

```python
Cruise Fare = Gross Price + NCF
```
##### 3. Commission 

Commissions are calculated upon Gross Price, since it is the Commissionable part of each cruise fare.
Commission Settings can be 
* Percentage:   e.g 15%
* Fixed Value:  e.g 100RMB

* **YLLY Commission Setting** - The Commission YLLY get from Each Cruise Line based on agreements. 
* **Agency Commission Setting** - The Commission YLLY give to Each Affiliate.
..* There is a Default Setting
..* Cruise Line Setting could overwrite the Default ones

```python
Commission = Gross Price*Percentage%+Fixed Value
```

##### 3. Breakdowns - Can be Different from different cruise lines.

For example: 
NCL:
```python
        <breakdown>
          <item category="fare" currency="USD" description="Cruise Fare" quantity="2" totalcost="658.00" />
          <item category="tax" currency="USD" description="Taxes &amp; Fees" quantity="2" totalcost="179.10" />
        </breakdown>
```
MSC:
```python
        <breakdown>
          <item category="fare" currency="USD" description="Cruise Fare" quantity="2" totalcost="458.00" />
          <item category="tax" currency="USD" description="Miscellanous Taxes" quantity="2" totalcost="231.20" />
          <item category="tax" currency="USD" description="Surcharges" quantity="2" totalcost="300.00" />
        </breakdown>
```

##### 4. Exchange Rate

* **Exchange Rate** - Prices showing on WEB are all in RMB after applying the Exchange Rate 
Setting has two levels
Default: in Django Admin Constance  › Config, applied when no Cruise Line Exchange Rate set.
Cruise Line: for each cruise line http://en.ylly.com/admin/web/cruiseline/



##### 5. Tooltip
* **Tooltip** - Supplier Prices showing on WEB tooltip are all in USD and per cabin based on double-occupancy


##### 6. Price Components to show 

**Affiliate Price** - This is the price components that shows to Affiliates:
```python
>>> Total(Cruise Fare) 
>>> Total(NCF)

Below breakdowns will be based on OPs selection
For example:
>>> Total(Taxes)
>>> Total(Port Fee)
>>> Total(Shore Excursion)
>>> Total(Visa Fee)
>>> Total Price:
>>> Total(Commission)
```

**Customer Price** - Final Price components for Customer:
```python
>>> Total(Cruise Fare) 
>>> Total(Taxes)
>>> Total(Port Fee)
>>> Total Price
```



