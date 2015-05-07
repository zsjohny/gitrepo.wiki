#### 1. Current Logic and will be changed in SEARCH BY NUMBER OF PASSENGERS Feature.

Cruise Search Page:  
Cruise Detail Page:  
```python
Sprice(double-occupancy)*Exchange Rate/2
```

Cabin Grade Page:
```python
Sprice(double-occupancy)*Exchange Rate
```

Passenger Page:
Confirmation Page:
Booking Successful Page:
```python
Price Breakdowns
```

#### 2. Rounding
##### Prices Presenting should be Round decimals to the nearest hundredth WHEN
* ANY PRICE BREAKDOWNS(Confirmation Page, Successful Page, Booking Detail Page, Booking Summary Widget when breakdown)
* OPs Editing Price(BS)

```python
If the actual price from VT is 0 expected results showing up on breakdown is 0
If the actual price from VT is 3248.00 expected results showing up on breakdown is 3248.00
If the actual price from VT is 3248.60 expected results showing up on breakdown is 3248.60
If the actual price from VT is 3248.66 expected results showing up on breakdown is 3248.66
If the actual price from VT is 3248.6666... expected results showing up on breakdown is 3248.67
If the actual price from VT is 3248.1111... expected results showing up on breakdown is 3248.11
```

##### Prices Presenting should be rounded up to integer WHEN

* Other Places(Cruise Search, Cruise Detail, Cabin Grade)


```python
If the actual price is 3248.00 expected results showing up on website is 3248.
If the actual price is 3248.01 expected results showing up on website is 3249.
If the actual price is 3248.6666 expected results showing up on website is 3249.
If the actual price is 3248.1111 expected results showing up on website is 3249.
```

* More details about pricing structure is [here](https://docs.google.com/document/d/1t1rrB1U9AqB2Nj-FinDJkpqf8C-1LwaUQVQBzHoSKn8/edit#heading=h.cu25qqsoqnue)

#### 3. Price status options
* **"available"** - The price `value` is available and `value_formatted` is displayed to the end-user. (i.e. the price amount with currency).
* **"sold"** - The price is not available (`value=0` or there is no price object) and `value_formatted` is displayed to the end-user. (i.e. "Sold out")
* **"call"** - The Cruise Line for which the price is for has no pricing source i.e. `pricing_source="no_price"` so `value_formatted` is displayed to the end-user. (i.e. "Call" as a link to Online Booking form)

##### 4. Exchange Rate

* **Exchange Rate** - Prices showing on WEB are all in RMB after applying the Exchange Rate 
Setting has two levels
Default: in Django Admin Constance  › Config, applied when no Cruise Line Exchange Rate set.
Cruise Line: for each cruise line http://en.ylly.com/admin/web/cruiseline/
