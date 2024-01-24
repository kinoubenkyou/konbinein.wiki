# order

- `order` has many `product_item`

```python
product_total = sum(product_item.product_total)
shipping_total = sum(product_item.shipping_total)
total = product_total + shipping_total
```

# product item

- `product_item` has many `shipping_item`
- `product_item` has many `product_discount_item`

```python
product_total = quantity * unit_price
shipping_total = sum(shipping_item.shipping_total)
discount_total = sum(product_discount_item.discount_total)
total = product_total + shipping_total - discount_total
```

# shipping item

- `shipping_item` has many `shipping_discount_item`

```python
shipping_total = product_item.quantity * unit_fee + fixed_fee
discount_total = sum(shipping_discount_item.discount_total)
total = shipping_total - discount_total
```

# product discount item

```python
discount_total = min(product_item.product_total * rate + fix_amount, max_amount)
total = discount_total
```


# shipping discount item

```python
discount_total = min(shipping_item.shipping_total * rate + fix_amount, max_amount)
total = discount_total
```

# discount

```python
max_total > min_item_total * rate + fixed_amount
```