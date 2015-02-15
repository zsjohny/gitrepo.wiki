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

* **Exchange Rate** - Prices showing on WEB are all in RMB after applying the Exchange Rate Setting in Django Admin Constance  › Config.

##### 5. Tooltip
* **Tooltip** - Supplier Prices showing on WEB tooltip are all in USD and per cabin based on double-occupancy

# Price Representing

Price Presenting:
Cruise Search Page:  
Cruise Detail Page:  
Cabin Grade Page:
* **Sprice(double-occupancy)*Exchange Rate/2**

Passenger Page:
Confirmation Page:
Booking Successful Page:
* **Sprice(number of passengers)*Exchange Rate/2**


* All Prices Presenting（Except the OPs calculating in BS）should be rounded to the most appropriate integer.

** If the actual price is 3248.6666 expected results showing up on website is 3249.
** If the actual price is 3248.1111 expected results showing up on website is 3248.

* More details about pricing structure is [here](https://docs.google.com/document/d/1t1rrB1U9AqB2Nj-FinDJkpqf8C-1LwaUQVQBzHoSKn8/edit#heading=h.cu25qqsoqnue)

# Example

Initial data:
* **Supplier Price** from VT for Per cabin based on double-occupency: $900
* Exchange Rate: 6
* Price showing on Cruise Detail Page Per Person: $900*6/2 = ￥2700


**Affiliate Price** - This is the price that shows to Affiliates:
```python
>>> Cruise Fare: 
>>> NCF:
>>> Taxes:
>>> Port Fee:
>>> Commission:
>>> Shore Excursion:
>>> Visa Fee:
>>> Total Price:
>>> Profit:
```

**Customer Price** - Final price for Customer:
```python
>>> Cruise Fare: 
>>> Taxes:
>>> Port Fee:
>>> Total Price:
```

# Pricer

Our price business logic is unified and available in `common/pricer.py:Pricer`.


# Price status options
* **"available"** - The price `value` is available and `value_formatted` is displayed to the end-user. (i.e. the price amount with currency).
* **"sold"** - The price is not available (`value=0` or there is no price object) and `value_formatted` is displayed to the end-user. (i.e. "Sold out")
* **"call"** - The Cruise Line for which the price is for has no pricing source i.e. `pricing_source="no_price"` so `value_formatted` is displayed to the end-user. (i.e. "Call" as a link to Online Booking form)