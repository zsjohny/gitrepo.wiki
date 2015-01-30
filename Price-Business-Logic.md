# Introduction

These are the prices we're handling in our business logic:

* **Supplier Price** - Supplier price(Sprice) is the price from the Supplier(Cruise Line) Direct, and it will be in the Currency returned from the Supplier as well.
* **Non-Commissionable Fare** - Non-Commissionable Fare (NCF) is part of the Supplier Price, and it is not Commissionable. 
* **Gross Price** - Gross Price is another part of the Supplier Price, and it is Commissionable. 
* **Taxes** - The tax value will be added onto the cruise ticket.



Supplier Price = Gross Price + NCF

* **Exchange Rate** - Prices showing on WEB are all in RMB after applying the Exchange Rate Setting in Django Admin Constance  › Config.
* **Tooltip** - Prices showing on WEB tooltip are all in USD and per cabin based on double-occupancy

Price Presenting:
Cruise Search Page:  
Cruise Detail Page:  
Cabin Grade Page:
* **Sprice(double-occupancy)*Exchange Rate/2**

Passenger Page:
Confirmation Page:
Booking Successful Page:
* **Sprice(number of passengers)*Exchange Rate/2**


# Important notes

* All prices should be rounded to the most appropriate integer.

> If the actual price is 3248.6666 expected results showing up on website is 3249.

> If the actual price is 3248.1111 expected results showing up on website is 3248.

* More details about pricing structure is [here](https://docs.google.com/document/d/1t1rrB1U9AqB2Nj-FinDJkpqf8C-1LwaUQVQBzHoSKn8/edit#heading=h.cu25qqsoqnue)

# Example

Initial data:
* **Supplier Price** from VT for a cabin: $900
* Price showing on Cruise Detail Page: $900*6
* Affiliate's Margin for Customers: 10%
* Affiliate's Discount from 360youlun: 5%

**Vendor Price** - Price from Cruise Line before applying its discount:
```python
>>> raw_price = 900
>>> vendor_discount = 0.10
>>> raw_price / (1 - vendor_discount)
1000
```

**Affiliate Price** - This is the price that affiliate pays to 360youlun:
```python
>>> affiliate_discount = 0.05
>>> raw_price / (1 - vendor_discount) * (1 - affiliate_discount)
950
```

**Customer Price** - Final price for Customer:
```python
>>> affiliate_margin = 0.10
>>> raw_price / (1 - vendor_discount) * (1 - affiliate_discount) * (1 + affiliate_margin)
1045
```

# Pricer

Our price business logic is unified and available in `common/pricer.py:Pricer`.

This class is responsible for computing all the price types above described and make them available in various formats. When instantiated it requires vendor discount, as well as affiliate discount and margin.

* `get_vendor_price` - For a given raw price it computes vendor price.
* `get_affiliate_price` - For a given raw price it computes affiliate price.
* `get_customer_price` - For a given raw price it computes customer price per person.

# Price status options
* **"available"** - The price `value` is available and `value_formatted` is displayed to the end-user. (i.e. the price amount with currency).
* **"sold"** - The price is not available (`value=0` or there is no price object) and `value_formatted` is displayed to the end-user. (i.e. "Sold out")
* **"call"** - The Cruise Line for which the price is for has no pricing source i.e. `pricing_source="no_price"` so `value_formatted` is displayed to the end-user. (i.e. "Call" as a link to Online Booking form)