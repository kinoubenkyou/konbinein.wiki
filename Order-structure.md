# order

- `order` has many `product_item`

# product item

- `product_item` has many `shipping_item`

```python
total = quantity * unit_price
```

# shipping item

```python
total = product_item.quantity * unit_fee + fixed_fee
```