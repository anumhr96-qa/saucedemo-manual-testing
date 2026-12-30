# Test Cases: Sauce Demo (run on 30 Dec 2026)

| ID | Module | Test case | Expected result | Priority | Status |
|---|---|---|---|---|---|
| TC01 | Login | Valid login | Products page opens | High | Not run |
| TC02 | Login | Wrong password | Error says the username and password do not match | High | Not run |
| TC03 | Login | Empty fields | Error says Username is required | Medium | Not run |
| TC04 | Login | Locked out user | Error says the user is locked out | High | Not run |
| TC05 | Products | Sort by price, low to high | Prices are in ascending order | Medium | Pass |
| TC06 | Products | Sort by name, Z to A | Names are in reverse alphabetical order | Low | Not run |
| TC07 | Products | Images and details match | Name, price and image match the list | Medium | Not run |
| TC08 | Cart | Add two products | Cart badge shows 2 | High | Pass |
| TC09 | Cart | Remove a product | Product is removed and badge disappears | High | Pass |
| TC10 | Cart | Cart kept after browsing | The product is still in the cart | Medium | Not run |
| TC11 | Checkout | Complete an order | Order confirmation is shown | High | Not run |
| TC12 | Checkout | Missing first name | Error says First Name is required | High | Pass |
| TC13 | Checkout | Missing postal code | Error says Postal Code is required | Medium | Pass |
| TC14 | Checkout | Total is correct | Total equals item prices plus tax | High | Not run |
| TC15 | Checkout | Checkout with empty cart | Checkout is blocked with a clear message | Medium | Fail |
| TC16 | Logout | Logout and go back | Products page is not accessible | High | Not run |
| TC17 | Checkout | Only spaces in all fields | A required-field error is shown | Medium | Fail |
| TC18 | Checkout | Invalid postal code | An invalid postal code error is shown | Medium | Fail |
| TC19 | Checkout | Numbers and symbols as name | A name validation error is shown | Low | Fail |
| TC20 | Login | Open products page without login | Login page shows with an error | High | Not run |
