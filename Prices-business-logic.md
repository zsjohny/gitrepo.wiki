# Introduction

These are the prices we're handling in our business logic:

* **Raw price** - The price taken from Traveltek that has cruise line's discount already applied as negotiated with each cruise line.
* **Vendor price** - The Raw price without cruise line's discount. Computed on our side.
* **Affiliate price** - The Vendor price with affiliate's discount applied. Computed on our side.
* **Customer price** - The Affiliate price with affiliate's margin applied. Computed on our side.

# Important notes

* All prices should be rounded to the most appropriate integer.

> If the actual price is 3248.6666 expected results showing up on website is 3249.

> If the actual price is 3248.1111 expected results showing up on website is 3248.

* More details about pricing structure is [here](https://docs.google.com/document/d/1t1rrB1U9AqB2Nj-FinDJkpqf8C-1LwaUQVQBzHoSKn8/edit#heading=h.cu25qqsoqnue)

# Example

Initial data:
* **Raw Price** from Traveltek: $900
* Cruise Line's Discount for 360youlun: 10%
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