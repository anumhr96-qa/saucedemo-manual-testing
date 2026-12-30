# Test Plan: Sauce Demo (practice project)

| Item | Details |
|---|---|
| Application | https://www.saucedemo.com (public practice shop) |
| Objective | Check that a shopper can log in, manage the cart and place an order |
| In scope | Login, product list and sorting, cart, checkout, logout |
| Out of scope | Payments, performance, security, API testing |
| Test types | Functional, negative, UI, cross-browser smoke |
| Environment | Chrome on desktop |
| Test data | standard_user and locked_out_user, with the demo password shown on the login page |
| Entry criteria | Site loads and the demo login details are visible |
| Exit criteria | All High priority cases run; every failure has a bug report |
| Risks | Public site may change or be unavailable |
