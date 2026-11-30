# Order Book Simulator (C++)

![CI](https://github.com/luke-malone/order-book-sim/actions/workflows/ci.yml/badge.svg)

A small **limit order book and matching engine** written in modern C++ (C++20) – the core piece
of software that every stock exchange and trading system is built around. I'm building it to learn
how exchanges match buyers and sellers, and to practise writing C++ with proper structure and tests.

## What it does

- Keeps a list of **bids** (buy orders) and **asks** (sell orders), each sorted best price first
- When a new order comes in, it's matched against the other side of the book if the prices cross
- Uses **price-time priority**: best price is filled first, and at the same price the order that arrived first goes first
- Supports **partial fills** – if an order is bigger than what's available, the rest stays in the book
- Records every **trade** (buyer, seller, price, quantity). Trades happen at the price of the order already resting in the book

### Example

```
Book:   ASK  10 @ £101
        ASK   5 @ £100

New order: BUY 8 @ £101
  → trade  5 @ £100   (best price first)
  → trade  3 @ £101
Book:   ASK   7 @ £101
```

## Project structure

```
include/orderbook/   header files (Order, OrderBook, MatchingEngine)
src/                 implementation
tests/               unit tests, run with CTest
```

## Building and testing

Needs CMake 3.20+ and a C++20 compiler (GCC, Clang or MSVC).

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build
ctest --test-dir build --output-on-failure
```

Tests run automatically on every push with GitHub Actions.

## What I'm learning

- Designing a C++ project with headers, namespaces and CMake
- Using fixed-size integer types for prices and quantities (no floating point rounding with money)
- How real exchanges decide who gets filled first

## Roadmap

- [ ] Cancel and modify orders (needs a fast lookup by order ID)
- [ ] Market orders
- [ ] Faster book structure – currently a sorted `std::vector`; switching to a `std::map` of price levels
- [ ] Benchmarks: how many orders per second it can handle
- [ ] Switch tests to GoogleTest
