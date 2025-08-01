# Clean Code Principles: PHP Examples

This document provides practical PHP examples for the core principles of writing clean, readable, and maintainable code. Each section demonstrates a "before" (a common but messy approach) and an "after" (a clean, refactored version).

---

### 1. Clarity Over Cleverness

**Principle:** Code should be simple and easy to understand, not a dense puzzle. Prioritize readability over conciseness.

**Scenario:** You need to calculate the total price of items in a shopping cart, where each item has a price and a quantity.

**Before:** A "clever" approach using `array_reduce`. While this is a powerful functional tool, it can be difficult for many developers to read at a glance. Debugging a problem inside the callback is also less straightforward.

```php
$totalPrice = array_reduce(
    $items,
    fn($carry, $item) => $carry + ($item->price * $item->quantity),
    0
);
```

**After:** A simple `foreach` loop. This code is slightly longer, but its intent is absolutely clear to any PHP developer, regardless of their skill level. It's also much easier to debug by placing a breakpoint or print statement inside the loop.

```php
$totalPrice = 0;
foreach ($items as $item) {
    $totalPrice += $item->price * $item->quantity;
}
```
<br>

## 2. Naming with Intent
**Principle:** Names for variables, functions, and classes should immediately reveal their purpose.

**Scenario:** You receive an array of data from a POST request and need to process it.

**Before:** Using generic, single-letter, or abbreviated names. What is in `$d`? What does `proc_data` do?

```php
function proc_data($d) {
    $id = $d['id'];
    $n = $d['user_name'];
    // ... process data
}

proc_data($_POST);
```

**After:**  Using specific, intention-revealing names. It's immediately clear that you are processing user registration data from a request.

```php
function processUserRegistration(array $requestData) {
    $userId = $requestData['id'];
    $userName = $requestData['user_name'];
    // ... process data
}

processUserRegistration($_POST);
```
<br>

## 3. Functions That Do One Thing
**Principle:** A function or method should have a single, well-defined responsibility.

**Scenario:** A controller method in a web framework (like Laravel or Symfony) that creates a new blog post.

**Before:** A "fat" controller method that handles everything: validating the request, preparing the data, and saving it to the database.

```php
class PostController {
    public function store(Request $request) {
        // Responsibility 1: Validation
        if (empty($request->input('title'))) {
            // ... handle error
        }

        // Responsibility 2: Business Logic
        $post = new Post();
        $post->title = $request->input('title');
        $post->content = $request->input('content');
        $post->published_at = now();
        $post->author_id = auth()->id();

        // Responsibility 3: Database Interaction
        $post->save();

        return redirect('/posts');
    }
}

```

**After:** The controller's only job is to handle the HTTP request and response. Validation is moved to a dedicated `FormRequest` class, and the business logic is moved to a `Service` class.

```php
// The controller is now "thin" and easy to read.
class PostController {
    public function store(StorePostRequest $request, PostCreationService $postService) {
        $postService->createFromRequest($request);
        return redirect('/posts');
    }
}

// The service handles the business logic.
class PostCreationService {
    public function createFromRequest(StorePostRequest $request) {
        $post = new Post();
        $post->fill($request->validated());
        $post->published_at = now();
        $post->author_id = auth()->id();
        $post->save();
    }
}
```
<br>

## 4. Effective Comments (Explain the "Why")
**Principle:** Good comments explain why the code is the way it is, not what it does.

**Scenario:** A complex price calculation that has a non-obvious business rule.

**Before:** A useless comment that just repeats what the code is doing.

```php
// Subtract 10 from the price
$price = $product->price - 10;
```

**After:** A well-named variable makes the what clear. The comment explains the why—the business context that the code cannot.

```php
// Apply a 10 BDT discount for the "Boishakhi" holiday campaign.
$finalPrice = $product->price - 10;
```
<br>

## 5. Formatting and Layout
**Principle:** A consistent, clean layout guides the reader and reduces mental friction.

**Scenario:** A typical PHP class file.

**Before:** Properties, public methods, and private methods are mixed together randomly. It's hard to get a quick overview of the class.

```php
class ReportGenerator {
    public function generate() { /* ... */ }
    private $data;
    protected function formatData() { /* ... */ }
    public function __construct($data) { $this->data = $data; }
}
```

**After:** A clean and organized class following a standard convention (e.g., PSR-12).

```php
class ReportGenerator
{
    private $data;

    public function __construct($data)
    {
        $this->data = $data;
    }

    public function generate()
    {
        $formattedData = $this->formatData();
        // ...
    }

    protected function formatData()
    {
        // ...
    }
}
```
<br>

## 6. Clean Error Handling
**Principle:** Use exceptions to handle errors, separating the error-handling logic from the main "happy path."

**Scenario:** A function that finds a user by their ID, which might fail if the user doesn't exist.

**Before:** Returning `false` or `null` on failure. This forces the calling code to immediately check the return value, cluttering the logic.

```php
function findUser(int $id) {
    $user = // ... query the database
    if (!$user) {
        return false;
    }
    return $user;
}

$user = findUser(123);
if ($user === false) {
    // handle not found error
} else {
    // continue with happy path
}
```

**After:** Throwing a specific, custom exception on failure. The calling code can use a clean `try/catch` block.

```php
function findUser(int $id) {
    $user = // ... query the database
    if (!$user) {
        throw new UserNotFoundException("User with ID {$id} could not be found.");
    }
    return $user;
}

try {
    $user = findUser(123);
    // continue with happy path
} catch (UserNotFoundException $e) {
    // handle not found error
}
```
<br>

## 7. SOLID Principles
These five principles help create flexible and maintainable object-oriented designs.

### S - Single Responsibility Principle
A class should have only one reason to change.

**Before:** This `Invoice` class has two responsibilities: calculating the total and printing the invoice.

```php
class Invoice {
    public function calculateTotal() { /* ... */ }
    public function print() { /* generates HTML/PDF */ }
}
```

**After:** Responsibilities are split. One class calculates, another prints.

```php
class Invoice {
    public function calculateTotal() { /* ... */ }
}
class InvoicePrinter {
    public function print(Invoice $invoice) { /* ... */ }
}
```

### O - Open/Closed Principle
Open for extension, but closed for modification.


**Before:** To add a new export format, you must modify the `ReportExporter` class.

```php
class ReportExporter {
    public function export(array $data, string $format) {
        if ($format === 'csv') { /* ... */ }
        elseif ($format === 'json') { /* ... */ }
    }
}
```

**After:** The exporter is closed. To add new behavior, you create new classes that implement an interface.

```php
interface ReportFormat { public function export(array $data): string; }
class CsvFormat implements ReportFormat { /* ... */ }
class JsonFormat implements ReportFormat { /* ... */ }

class ReportExporter {
    public function export(array $data, ReportFormat $format) {
        return $format->export($data);
    }
}
```

### L - Liskov Substitution Principle
Subtypes must be substitutable for their base types.

**Before:** A `PremiumUser` subclass overrides `getDiscount()` to return a percentage, while the base `User` class returns a fixed amount. Code expecting a fixed amount will break.

```php
function applyDiscount(User $user, float $price) {
    $discountAmount = $user->getDiscount(); // Expects a number like 10
    return $price - $discountAmount;
}
```

**After:** The contract is honored. Both classes return a calculated discount amount, not a percentage.

```php
// In PremiumUser class
public function getDiscount(float $price): float {
    return $price * 0.15; // Returns the calculated amount
}
```

### I - Interface Segregation Principle
Don't force classes to implement methods they don't use.

**Before:** A large `Storable` interface with `save()`, `delete()`, and `share()` is forced upon a `TemporaryCache` class that cannot be shared.

```php
interface Storable { /* save, delete, share */ }
class TemporaryCache implements Storable {
    public function share() { throw new Exception('Cannot share cache'); }
}
```

**After:** Create smaller interfaces (`Savable`, `Shareable`). The `TemporaryCache` only implements what it can do.

```php
interface Savable { /* save, delete */ }
class TemporaryCache implements Savable { /* ... */ }
```

### D - Dependency Inversion Principle
High-level modules should depend on abstractions, not concrete details.

**Before:** The high-level `PaymentController` directly depends on the low-level `StripeService`.

```php
class PaymentController {
    public function pay() {
        $stripe = new StripeService(); // Tightly coupled
        $stripe->charge(100);
    }
}
```

**After:** The controller depends on an abstract `PaymentGatewayInterface` that is passed in (injected).

```php
class PaymentController {
    public function __construct(private PaymentGatewayInterface $gateway) {}
    public function pay() {
        $this->gateway->charge(100);
    }
}
```
<br>

## 8. The Art of Refactoring
**Principle:** Improve the design of existing code without changing its external behavior.

**Scenario:** Building a complex database query string with multiple optional conditions.

**Before:** A series of `if` statements that manually concatenate strings to a `$sql` variable. This is error-prone and hard to read.

```php
$sql = "SELECT * FROM users WHERE active = 1";
if ($request->has('email')) {
    $sql .= " AND email = '" . $request->input('email') . "'";
}
if ($request->has('min_age')) {
    $sql .= " AND age >= " . $request->input('min_age');
}
```

**After:** Refactoring to use a Query Builder (like Laravel's Eloquent or Doctrine's). The code is declarative and safe from SQL injection.

```php
$query = User::query()->where('active', 1);

if ($request->has('email')) {
    $query->where('email', $request->input('email'));
}

if ($request->has('min_age')) {
    $query->where('age', '>=', $request->input('min_age'));
}

$users = $query->get();
```
<br>

## 9. Tests as a Living Specification
**Principle:** Write clean, focused tests that describe the behavior of your code.

**Scenario:** Writing tests for a `Cart` class.

**Before:** A single, vague test that checks multiple, unrelated conditions at once.

```php
// (Using PHPUnit syntax)
public function testCartFunctionality() {
    $cart = new Cart();
    $this->assertEquals(0, $cart->getTotal());

    $cart->add(new Product(['price' => 10]));
    $this->assertEquals(10, $cart->getTotal());
}
```

**After:** Each requirement gets its own focused test with a descriptive name. The test suite now reads like a requirements document.

```php
// (Using PHPUnit syntax)
/** @test */
public function it_has_a_total_of_zero_by_default() {
    $this->assertEquals(0, (new Cart())->getTotal());
}

/** @test */
public function it_can_add_an_item() {
    $cart = new Cart();
    $cart->add(new Product(['price' => 10]));
    $this->assertEquals(10, $cart->getTotal());
}
```
<br>

## Master Checklist
Use this as a quick reference during your daily work or for code reviews.

### Mindset
- [ ] Does my code prioritize readability for a future developer?
- [ ] Have I chosen clarity over conciseness?

### Naming
- [ ] Is the name specific, unambiguous, and descriptive?
- [ ] Does it avoid generic terms like `data`, `info`, `temp`?
- [ ] Is it easy to pronounce and search for?

### Functions
- [ ] Can I describe the function's purpose in one sentence without using "and"?
- [ ] Is the function small (ideally < 15 lines)?
- [ ] Does it have two or fewer arguments?
- [ ] Does it avoid side effects?

### Comments & Formatting
- [ ] Does my comment explain why, not what?
- [ ] Is my code formatted automatically by a tool like PHP-CS-Fixer?
- [ ] Is there clear visual separation between logical blocks?

### Error Handling & Refactoring
- [ ] Is the main logic easy to read and not interrupted by error checks?
- [ ] Do I have passing tests that cover the code I'm about to change?
- [ ] Am I making small, incremental changes?

### Tests
- [ ] Is my test's name a clear sentence describing the scenario?
- [ ] Does the test focus on a single concept?
- [ ] Is it Fast, Independent, and Repeatable?