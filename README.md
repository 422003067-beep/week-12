# week-12
// ABSTRACT CLASS
// This defines the required behavior for different coffee products.
abstract class CoffeeProduct {
  void showType();
}

// BASE CLASS
// This class stores coffee information and manages its price and availability.
class CoffeeItem {
  String name;
  String category;

  // Private variables protect important information from direct changes.
  double _price;
  bool _isAvailable;

  // CONSTRUCTOR
  // This initializes a coffee item with its name, category, price, and status.
  // I created this base class to keep common coffee information
  // in one place and avoid repeating the same code.
  CoffeeItem({
    required this.name,
    required this.category,
    required double price,
    bool isAvailable = true,
  }) : _price = price,
       _isAvailable = isAvailable;

  // GETTERS
  // These allow other parts of the program to read private values.
  double get price => _price;
  bool get isAvailable => _isAvailable;

  // SETTER
  // This updates the price only if the new price is greater than zero.
  set price(double newPrice) {
    if (newPrice > 0) {
      _price = newPrice;
      print('Updated price for $name: ₱${_price.toStringAsFixed(2)}');
    } else {
      print('Warning: Price must be greater than 0 for $name.');
    }
  }

  // METHOD
  // This changes the availability of the coffee item.=-
  void toggleAvailability() {
    _isAvailable = !_isAvailable;
    String status = _isAvailable ? 'Available' : 'Out of stock';
    print('$name is now $status.');
  }

  // METHOD
  // This displays the coffee name, category, price, and availability.
  void displayInfo() {
    String status = _isAvailable ? 'Available' : 'Out of Stock';
    print('[$category] $name - ₱${_price.toStringAsFixed(2)} ($status)');
  }

  // ASYNC METHOD
  // This simulates saving coffee information with a short delay.
  // I used async and await so the program can wait for the
  // saving process to finish before displaying the result.
  Future<String> saveCoffee() async {
    print('Saving $name...');

    await Future.delayed(const Duration(seconds: 2));

    return '$name has been saved successfully!';
  }
}

// INHERITANCE AND POLYMORPHISM
// This class inherits CoffeeItem and implements CoffeeProduct.
// I used inheritance so EspressoCoffee can reuse the properties
// and methods of CoffeeItem without creating them again.
class EspressoCoffee extends CoffeeItem implements CoffeeProduct {
  // CONSTRUCTOR
  // This automatically assigns Espresso as the coffee category.
  EspressoCoffee({required String name, required double price})
    : super(name: name, category: 'Espresso', price: price);

  // This identifies the product as Espresso.
  @override
  void showType() {
    print('$name is Espresso.');
  }

  // This overrides the original displayInfo method.
  @override
  void displayInfo() {
    print('ESPRESSO:');
    super.displayInfo();
  }
}

// INHERITANCE AND POLYMORPHISM
// This class represents non-coffee products.
class NonCoffee extends CoffeeItem implements CoffeeProduct {
  // CONSTRUCTOR
  // This automatically assigns Non-Coffee as the category.
  NonCoffee({required String name, required double price})
    : super(name: name, category: 'Non-Coffee', price: price);

  // This identifies the product as Non-Coffee.
  @override
  void showType() {
    print('$name is Non-Coffee.');
  }

  // This overrides the original displayInfo method.
  @override
  void displayInfo() {
    print('NON-COFFEE:');
    super.displayInfo();
  }
}

// MIXIN
// This provides a discount feature that can be reused by other classes.
mixin Discountable {
  // This calculates and displays a 10% discount.
  void discount(double price) {
    double discountedPrice = price * 0.90;
    print('Discounted Price: ₱${discountedPrice.toStringAsFixed(2)}');
  }
}

// CLASS USING MIXIN
// This class uses the discount feature from Discountable.
class CoffeePromotion with Discountable {}

// MAIN FUNCTION
// This runs the Coffee Shop program and demonstrates its features.
Future<void> main() async {
  print('=== COFFEE SHOP MENU SYSTEM ===\n');

  // Create the original coffee products.
  CoffeeItem coffee1 = CoffeeItem(
    name: 'Iced Caramel Macchiato',
    category: 'Espresso',
    price: 150.00,
  );

  CoffeeItem coffee2 = CoffeeItem(
    name: 'Spanish Latte',
    category: 'Espresso',
    price: 160.00,
  );

  CoffeeItem coffee3 = CoffeeItem(
    name: 'Matcha Cold Foam',
    category: 'Non-Coffee',
    price: 175.00,
  );

  // Store all original products in a list.
  List<CoffeeItem> menu = [coffee1, coffee2, coffee3];

  print('--- Current Menu ---');

  // Display every product using a loop.
  for (var item in menu) {
    item.displayInfo();
  }

  // Test encapsulation and product behaviors.
  print('\n--- Testing Behaviors & Encapsulation ---');

  coffee3.toggleAvailability();
  coffee1.price = 165.00;
  coffee2.price = -50.00;

  print('\n--- Updated Menu ---');

  for (var item in menu) {
    item.displayInfo();
  }

  // Create products using inheritance.
  print('\n--- INHERITANCE ---');

  CoffeeItem coffee4 = EspressoCoffee(name: 'Vanilla Latte', price: 145.00);

  CoffeeItem coffee5 = NonCoffee(name: 'Chocolate Frappe', price: 130.00);

  // Demonstrate polymorphism through overridden methods.
  coffee4.displayInfo();
  coffee5.displayInfo();

  // Demonstrate the abstract class interface.
  print('\n--- ABSTRACT CLASS ---');

  (coffee4 as CoffeeProduct).showType();
  (coffee5 as CoffeeProduct).showType();

  // Demonstrate the reusable mixin.
  print('\n--- MIXIN ---');

  CoffeePromotion promo = CoffeePromotion();
  promo.discount(150.00);

  // Demonstrate asynchronous programming.
  print('\n--- ASYNC / AWAIT ---');

  print('Preparing to save coffee...');

  String result = await coffee1.saveCoffee();
  print(result);
  print('Coffee saving completed!');
}
