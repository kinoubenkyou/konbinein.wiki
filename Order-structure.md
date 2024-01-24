# order

- `order` has many `product_item`
- `order` has many `order_shipping_item`

```python
order_shipping_total = sum(order_shipping_item.shipping_total)
product_total = sum(product_item.product_total)
product_shipping_total = sum(product_item.shipping_total)
total = order_shipping_total + product_total + product_shipping_total
```

# product item

- `product_item` has many `product_shipping_item`

```python
product_total = quantity * unit_price
shipping_total = sum(shipping_item.shipping_total)
total = product_total + shipping_total
```

# order shipping item

```python
shipping_total = count(product_item) * unit_fee + fixed_fee
total = shipping_total
```

# product shipping item

```python
shipping_total = product_item.quantity * unit_fee + fixed_fee
total = shipping_total
```