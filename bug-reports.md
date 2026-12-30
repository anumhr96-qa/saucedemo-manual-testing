# Bug Reports: Sauce Demo (30 Dec 2026)

Environment: Chrome on desktop, saucedemo.com. All four bugs are open.

| Bug ID | Test case | Title | Steps to reproduce | Expected | Actual | Severity |
|---|---|---|---|---|---|---|
| BUG01 | TC15 | Checkout can be started with an empty cart | 1. Log in as standard_user<br>2. Open the cart without adding products<br>3. Click Checkout | Checkout is blocked with a clear message | Checkout: Your Information page opens with no warning | Medium |
| BUG02 | TC17 | Checkout accepts fields containing only spaces | 1. Add a product and start checkout<br>2. Enter only spaces in all fields<br>3. Click Continue | A required-field error is shown | Order overview page opens | Medium |
| BUG03 | TC18 | Checkout accepts an invalid postal code | 1. Add a product and start checkout<br>2. Enter a name and `abc!@#` as postal code<br>3. Click Continue | An invalid postal code error is shown | Order overview page opens | Medium |
| BUG04 | TC19 | Checkout accepts numbers and symbols as a name | 1. Add a product and start checkout<br>2. Enter `123` and `@#$` as names and `12345`<br>3. Click Continue | A name validation error is shown | Order overview page opens | Low |
