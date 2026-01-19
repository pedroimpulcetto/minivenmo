# MiniVenmo

A social payment application featuring users, credit cards, and payment feeds. This project implements a simplified version of Venmo with user management, payment processing, friend connections, and activity feeds.

## Running the Tests

This project uses Python's built-in `unittest` framework. Follow these steps to run the tests:

### Method 1: Run with verbose output

To see more detailed test output, use the `-v` (verbose) flag:

```bash
python -m unittest -v main.py
```

### Method 2: Run a specific test

To run a single test method:

```bash
python -m unittest main.TestUser.test_create_user
```

## Test Coverage

The test suite includes the following test cases:

- **`test_this_works`**: Basic exception handling test
- **`test_create_user`**: Verifies user creation with default values
- **`test_pay_with_balance`**: Tests payment using user balance
- **`test_pay_with_card`**: Tests payment using credit card when balance is insufficient
- **`test_pay_with_insufficient_balance`**: Verifies exception is raised when balance is too low and no card is available
- **`test_retrieve_feed`**: Tests the payment feed functionality
- **`test_add_friend`**: Tests adding friends functionality
- **`test_venmo_run`**: Integration test that runs the full MiniVenmo demo
