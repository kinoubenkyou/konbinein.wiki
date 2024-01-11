# order

- `order` has many `product_item`

```python
product_total = sum(product_item.product_total)
shipping_total = sum(product_item.shipping_total)
total = product_total + shipping_total
```

# product item

- `product_item` has many `shipping_item`

```python
product_total = quantity * unit_price
shipping_total = sum(shipping_item.total)
total = product_total + shipping_total
```

# shipping item

```python
shipping_total = product_item.quantity * unit_fee + fixed_fee
total = shipping_total
```