# SELLING SYSTEM

A console-based supermarket selling system written in C++ — my final project for the **Programming 2** course. It manages customers, product stock, and checkout orders entirely through an interactive terminal menu, demonstrating core OOP principles: **inheritance, encapsulation, and composition**.

## Features

### Customer management
- Register a customer (personal info + ID, username, account balance)
- View the customer list and each customer's personal information
- Customer accounts hold a balance used to pay for orders

### Stock management
- Add products to stock with ID, quantity, and unit price
- View the full stock list
- Add quantity to an existing product by ID
- Update a product's unit price by ID

### Checkout
- Create an order linked to a customer ID
- Add multiple products to an order (type `OK` to finish)
- Stock is validated per product — insufficient quantity is rejected
- Customer balance is validated — orders over the available funds are cancelled
- Stock quantities decrease automatically after a successful order
- Prints a formatted bill with the total price

## OOP Design

```
Person (base class)
 └── Customer : public Person   (inheritance — adds ID, username, balance)
Product                          (stock item: ID, quantity, unit price)
Order                            (composition — holds a vector<Product>, computes total)
```

| Class | Responsibility |
|---|---|
| `Person` | Base class storing full name, phone number, email |
| `Customer` | Inherits `Person`; adds customer ID, username, account balance with add/subtract operations |
| `Product` | Product ID, stock quantity, unit price; supports restocking and price updates |
| `Order` | Order ID, customer ID, list of `Product` items; calculates total price and prints the bill |

Each class uses private fields with public getters/setters (encapsulation), and overrides `printInformation()` for polymorphic display.

## Architecture

The checkout flow — from the main menu through customer lookup, per-item stock validation, and balance settlement to the printed bill:

![Checkout flow diagram](docs/checkout-flow.svg)

## Getting Started

### Prerequisites
- A C++ compiler (g++, clang++, or MSVC) supporting C++11 or later

### Compile and run

```bash
g++ -std=c++11 Selling_system.c++ -o selling_system
./selling_system
```

On Windows with MinGW:

```powershell
g++ -std=c++11 Selling_system.c++ -o selling_system.exe
.\selling_system.exe
```

### Usage

The main menu offers:

```
1. PERSON    → register customers, view customer list / personal info
2. PRODUCT   → stock products, view stock, add quantity, update price
3. CHECKOUT  → create an order, validate stock and balance, print bill
0. EXIT
```

Example checkout flow: choose `3`, enter the order ID and customer ID, add products one by one (enter `OK` when done) — the system checks stock, deducts the total from the customer's balance, and prints the bill.

## Project Structure

```
SELLING-SYSTEM/
└── Selling_system.c++   # full source (single file)
```

## License

This project is licensed under the [MIT License](LICENSE).
