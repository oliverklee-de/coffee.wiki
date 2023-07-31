# TDD exercises with coffee

1. Add a `title` getter and setter to the `CoffeeBeverage` model.
2. Add a `Price` model with a `float` amount with getter and setter.
3. Attach the `Price` to the `CoffeeBeverage`.
4. Create a `Discount` model with a `string reason` and a price.
5. Add a `Priced` interface for things that have a price. (The interface should only enforce the getter.) Add tests that the `CoffeeBeverage` and the `Discount` implement this interface.
6. Create an `Order` model that has an arbitrary number of `Priced` things.
7. Implement calculating the total of the `Order`.
8. Implement pretty-printing the `Order` with the items with title and price, and the total.