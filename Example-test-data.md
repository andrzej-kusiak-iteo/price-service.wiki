```sql
INSERT INTO products (product_id, name, price)
VALUES ('53005805-c051-4656-b78a-50f9365a7e3a', 'Product1', 2.99);

INSERT INTO products (product_id, name, price)
VALUES ('058153a8-eb86-40a4-beb9-c4e9de5217c6', 'Product2', 5.99);


INSERT INTO discounts (discount_id, product_id, amount_factor, percentage)
VALUES (1, '53005805-c051-4656-b78a-50f9365a7e3a', null, 33);

INSERT INTO discounts (discount_id, product_id, amount_factor, percentage)
VALUES (2, '058153a8-eb86-40a4-beb9-c4e9de5217c6', 1.50, null);
```