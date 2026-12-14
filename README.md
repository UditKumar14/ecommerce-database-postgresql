# E-Commerce Database Project (PostgreSQL)

A small relational database project that models the basic flow of an online shopping platform: customers, products, carts, orders, payments, inventory and shipments.

This repository is based on the PostgreSQL database export from my first-semester MBA Business Analytics SQL project. 

## Database tables

The project schema contains 12 tables:

- `customers` – customer details
- `addresses` – customer delivery addresses
- `categories` – product categories
- `products` – product information and prices
- `inventory` – stock quantity for each product
- `cart` – a customer's cart
- `cart_items` – products and quantities in a cart
- `orders` – customer orders and order totals
- `order_items` – products included in each order
- `payments` – payment method, status and amount
- `shipments` – courier and shipment tracking details
- `reviews` – customer ratings and comments on products

## Relationships represented

- A customer can have multiple addresses and orders.
- Each customer can have one cart; a cart can contain multiple cart items.
- Categories can contain multiple products.
- Cart items and order items connect products to carts and orders.
- Each order can have a payment record and a shipment record in this schema.
- Customers and products are connected to reviews.

The exact primary keys, foreign keys, unique constraints and check constraints are defined in the SQL file.

## SQL features in the exported schema

- Primary keys and foreign keys
- `UNIQUE` and `CHECK` constraints
- Default values and generated `line_total` column in `order_items`
- Two indexes: `idx_products_name` and `idx_orders_customer`
- Sample records for the e-commerce tables


## Tools

- PostgreSQL 18
- DBeaver
- SQL

## Project scope

This is an academic database model for learning relational database design and SQL. It is inspired by common e-commerce workflows; it is not a production implementation of Amazon or Flipkart.
