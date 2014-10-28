### AFFILIATE PRICE AMOUNT DISCOUNT EXAMPLE

Initial data:
* Raw Price from Traveltek: $900
* 360youlun Discount from Cruiseline: 10%
* Affiliate Margin for Customers: 10%
* Affiliate Discount: 5%

Price from Cruiseline Before 360youlun discount:
```python
>>> raw_price = 900
>>> youlun_discount = 0.10
>>> raw_price / (1 - youlun_discount)
1000
```

Cabin, Price (This is price that affiliate pays to 360youlun):
```python
>>> affiliate_discount = 0.05
>>> raw_price / (1 - youlun_discount) * (1 - affiliate_discount)
950
```

“Amount” field = $1045 (This is the price that is initially generated in the editable “Amount” field):
```python
>>> affiliate_margin = 0.10
>>> raw_price / (1 - youlun_discount) * (1 - affiliate_discount) * (1 + affiliate_margin)
1045
```