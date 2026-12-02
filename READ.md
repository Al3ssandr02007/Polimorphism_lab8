
1
Product is the reference type and Book is the object type. The reference type determines which methods I can call, while the object type determines which overridden method runs.
2
Because getAuthor() is not defined in Product, even if the object is a Book.
3
Java uses the calculatePrice() method of the actual object at runtime. This is why different products have different discounts.
4
@Override tells the compiler that I am overriding an inherited method and helps me detect mistakes.
5
Because Electronics extends Product and ProductService already works with Product references.
6
The reference type remains Product, but the object type changes from Book to Software after the second assignment.
7
I added a Keyboard costing 50.00 with a 12-month warranty. I expected a final price of 47.50 after the 5% discount and a total of 257.00.
Output:
Java Programming | Base price: 45.0 | Author: John Smith
Final price: 40.50
Video Editor | Base price: 80.0 | Licence: Annual
Final price: 64.00
Notebook | Base price: 10.0
Final price: 10.00
Headphones | Base price: 100.0 | Warranty: 24 months
Final price: 95.00
Keyboard | Base price: 50.0 | Warranty: 12 months
Final price: 47.50
Total: 257.00

Process finished with exit code 0

The result was correct
