# E-Commerce System in C

A command-line e-commerce application written in C, simulating an online store with user accounts, product browsing, a shopping cart, checkout, and a loyalty points program.

> 🎥 **[Watch the video demo](https://youtu.be/d62b7U8uzpw?si=fMn0GXDL6RjfjfBT)**

This was my final project for [CS50x](https://cs50.harvard.edu/x/), Harvard's Introduction to Computer Science.

## Features

- 🔐 **User registration & login** — credentials validated against persistent user records
- 🛍️ **Product browsing** — view available products with ID, name, price, and stock
- 🛒 **Cart management** — add items, set quantities, view cart anytime
- 💳 **Checkout with loyalty discounts** — earn points on every purchase, redeem for future discounts
- 📜 **Order history** — past orders saved and viewable per user

## How to run

```bash
gcc ecommerce.c -o ecommerce
./ecommerce
```

Make sure `products.txt`, `users.txt`, and `orders.txt` are in the same directory (the program reads from them at startup).

## Project structure

| File | Purpose |
|---|---|
| `ecommerce.c` | Main source code — all logic for browsing, cart, checkout, auth |
| `products.txt` | Product catalog (ID, name, price, stock) |
| `users.txt` | User accounts (username, password, loyalty points) |
| `orders.txt` | Order history per user |

## Design decisions

**File-based storage.** I used plain text files instead of a database to keep the project self-contained and easy to inspect. Trade-off: no concurrent-write safety, but fine for a single-user CLI demo.

**Static arrays for in-memory data.** Predictable memory footprint, capped at a fixed number of products and users. Simpler than dynamic allocation for the project's scope.

**Loyalty program.** Earn 1 point per $1 spent, redeem for discounts at checkout. Adds a small gamified loop and gave me an excuse to work with conditional pricing logic.

## What I'd do differently next time

- Hash passwords instead of storing plain text in `users.txt`
- Use a real database (SQLite) instead of text files for any production-style version
- Split the monolithic `ecommerce.c` into separate translation units (auth, cart, store)

---

*Built as my CS50x final project, 2025.*
