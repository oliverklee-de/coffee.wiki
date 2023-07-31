# TDD exercises with coffee

1. Get the tests to run on your machine.
2. Add a `title` getter and setter to the `CoffeeBeverage` model.
3. Add a `Price` model with a `float` amount with getter and setter.
4. Attach the `Price` to the `CoffeeBeverage`.
5. Create a `Discount` model with a `string reason` and a price.
6. Add a `Priced` interface for things that have a price. (The interface should only enforce the getter.) Add tests that the `CoffeeBeverage` and the `Discount` implement this interface.
7. Create an `Order` model that has an arbitrary number of `Priced` things.
8. Implement calculating the total of the `Order`.
9. Implement pretty-printing the `Order` with the items with title and price, and the total.