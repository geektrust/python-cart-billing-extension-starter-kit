# python-cart-billing-extension-starter-kit

Starter kit for the **Cart Billing** extension problem. You start with working billing code and extend it to meet the new requirements in the problem statement.

## 📂 Project Structure

```
.
├── run.sh               # Runs the solution with a given input string
├── run_unittests.sh     # Executes all unit tests
├── gt_main_wrapper.py   # Driver code, don't change
├── cart_billing.py      # Existing billing logic: extend it here
├── test_sample.py       # Unit tests
└── README.md            # Documentation
```

## ▶️ Running the Solution

Use `run.sh` to run the program with a cart input string.

### Syntax

```bash
./run.sh '<CUSTOMER_TYPE> <CATEGORY:PRICE:QTY> ... [+PROMO_CODE ...]'
```

### Example

```bash
./run.sh 'Member Electronics:100:1 Books:20:1 +READ25'
```

The whole cart is passed as **one** quoted string. The driver reads only the first argument, so wrap the entire input in a single pair of quotes.

### Input Format

| Part | Format | Example |
|------|--------|---------|
| Customer type | First token | `Regular`, `Member`, `VIP` |
| Cart item | `CATEGORY:PRICE:QTY` | `Electronics:100:1` |
| Promo code | Token starting with `+` | `+SAVE10` |

Tokens are separated by single spaces. Cart items and promo codes can appear in any order after the customer type.

## 🧠 Input Handling Guidelines

- Do not use interactive input (`input()`).
- The input reaches your code as a single string.
- You are responsible for:
  - Splitting the input
  - Extracting the required values
  - Typecasting (`int`, `float`, enum, etc.) where needed

## 🧾 Output Rules

- Print the final result to stdout.
- Follow the exact output format in the problem statement, for example:
  ```
  Order Total: 118.00
  ```
- Print the error messages exactly as specified (e.g. `INVALID CUSTOMER TYPE`, `INVALID CATEGORY`, `INVALID PROMO CODE`).
- Avoid extra spaces, newlines or debug messages.

## 🛠️ Where to Implement

Make your changes in:

```
cart_billing.py
```

`process_cart` is the main entry point. It:

- Receives the input string
- Parses and validates it
- Prints the final output

You may refactor `cart_billing.py` freely (split it into functions, classes or more modules), as long as `process_cart` keeps its name and signature. `gt_main_wrapper.py` calls it, and you must not change the driver.

## 🧪 Running Unit Tests

To run all unit tests:

```bash
./run_unittests.sh
```

### Notes

- Tests check the exact output.
- Formatting matters: spacing, casing and decimal places.
