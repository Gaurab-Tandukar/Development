# 🌿 WeCare: Grow Naturally

A Python-based command-line inventory management system for buying, selling, and tracking products — with automatic invoice generation.

---

## 📁 Project Structure

```
├── main.py              # Entry point — loads the app and handles user menu
├── read.py              # Reads product.txt and creates Product objects
├── Operation.py         # Buy and sell logic with console bill printing
├── write.py             # Invoice file generation and product file updater
└── product.txt          # Flat-file database of products (CSV format)
```

---

## 🧱 Concepts Used

- **OOP** — `Products` class with attributes and methods
- **Collections** — Lists and Dictionaries for product storage
- **Primitive Datatypes** — `int`, `float`, `bool`, `str`
- **Exception Handling** — `try/except` for invalid inputs and missing files
- **File Handling** — Reading from and writing to `.txt` files
- **Conditional & Looping Statements**
- **Functions** — Modular design across multiple files

---

## 🗂️ Module Overview

### `read.py` — Data Loader
Reads `product.txt` (comma-separated) and populates `productList` with `Products` objects.

**`Products` class fields:** `productId`, `productName`, `brand`, `quantity`, `costPrice`, `country`

**Methods:**
- `productDisplay()` — Pretty-prints a single product's details
- `buy_sell_display()` — Prints product in tabular format for menus

---

### `main.py` — Entry Point & Menu 🚀
Loads the application and handles the main menu loop.

**Menu Options:**
| Choice | Action |
|--------|--------|
| `1` | 📋 Display all products |
| `2` | 📦 Restock products (Buy) |
| `3` | 💰 Sell to customers |
| `4` | 🚪 Exit |

---

### `Operation.py` — Buy & Sell Logic ⚙️

#### 🛒 `buy()`
- Prompts for supplier name (first item only), product ID, and quantity
- Applies **13% VAT** on top of cost price
- Increases product quantity in inventory
- Calls `update_OG_product_file()` and generates a buy invoice

#### 💵 `sell()`
- Prompts for customer name (first item only), product ID, and quantity
- Selling price is set at **2× cost price**
- Applies a **buy 3 get 1 free** scheme automatically
- Decreases product quantity in inventory
- Calls `update_OG_product_file()` and generates a sell invoice

Both functions support adding multiple products to a single bill via `buyMore()` / `sellMore()`.

---

### `write.py` — Invoice & File Writer 🧾

| Function | Description |
|---|---|
| `buy_note(buyList)` | Writes a formatted buy invoice to `buy_note N.txt` |
| `sell_note(sellList)` | Writes a formatted sell invoice to `sell_note N.txt` |
| `update_OG_product_file()` | Overwrites `product.txt` with updated quantities |

Invoice files are auto-numbered (e.g., `buy_note 1.txt`, `sell_note 2.txt`).

---

## ▶️ Getting Started

### Prerequisites
- Python 3.x
- No external libraries required — just the standard library! ✅

### Setup

1. Create a `product.txt` file in the project root with one product per line in this format:
    ```
    ProductName,Brand,Quantity,CostPrice,Country
    ```
    Example:
    ```
    Aloe Vera Gel,Himalaya,100,250,India
    Neem Face Wash,Patanjali,80,150,India
    ```

2. Run the application:
    ```bash
    python main.py
    ```

---

## 🧾 Sample Invoice

**Buy Invoice (`buy_note 1.txt`):**
```
==============================================================================
                        WeCare: Grow Naturally
==============================================================================
    Bill no:    1
    Supplier:   John Doe
    Date:       2026-6-8
    Time:       10hr:30min:5s
------------------------------------------------------------------------------
S.N.  ID        Name                Brand        Quantity   Price    Total
------------------------------------------------------------------------------
 1    1        Aloe Vera Gel       Himalaya      2          250      565.0
------------------------------------------------------------------------------
    Total Amount (including Vat):                                      565.0
------------------------------------------------------------------------------
                  Thank you for doing Business With Us!
==============================================================================
```

**Sell Invoice** follows the same layout and also shows 🎁 **free items** given out.

---

## 💡 Key Business Rules

- 🏷️ **Selling price** is always `costPrice × 2`
- 🧾 **VAT on purchases** is fixed at **13%**
- 🎁 **Free item scheme on sales:** every 3 units sold = 1 unit free (deducted from stock)
- 📦 Stock is updated in `product.txt` after every buy or sell transaction
- 🔢 Bill numbers increment automatically per session

---

## ⚠️ Known Limitations

- Data is loaded into memory at startup — changes to `product.txt` while the app is running won't be reflected
- Bill number counters reset to 1 each time the program is restarted
- Supplier/customer name is only captured for the first item in a multi-item transaction; subsequent items use an empty string
