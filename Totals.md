order

```python
total = product_total + shipping_total
product_total = sum(product_item.total)
shipping_total = sum(order_shipping_item.total)
```

product_item

```python
```

order_shipping_item

```python
total = item_total + discount_total
discount_total = sum(order_shipping_discount_item.total)
```