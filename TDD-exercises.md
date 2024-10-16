# TDD exercises with coffee

1. Clone this project to your machine and do a `composer install`.
2. Get the tests to run on your machine (either on the command line using `vendor/bin/phpunit tests/` or in PhpStorm).
3. Add a `title` getter and setter to the `CoffeeBeverage` model.
4. Add a `Price` model with a `float` amount (which is allowed to be positive, zero or negative) with getter and setter.
5. Attach the `Price` to the `CoffeeBeverage`.
6. Create a `Discount` model with a `string title` and a price.
7. Add a `Priced` interface for things that have a price. (The interface should only enforce the getters.) Add tests that the `CoffeeBeverage` and the `Discount` implement this interface.
8. Create a `Basket` model that has an arbitrary number of `Priced` things.
9. Implement calculating the total of the `Basket`.
10. Implement pretty-printing the `Basket` with the items with title and price, and the total.