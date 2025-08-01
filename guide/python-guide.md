# Clean Code Principles: Python Examples

This document provides practical Python examples for the core principles of writing clean, readable, and maintainable code. Each section demonstrates a "before" (a common but messy approach) and an "after" (a clean, refactored version).

---

### 1. Clarity Over Cleverness
**Principle:** Code should be simple and easy to understand, not a dense puzzle. Prioritize readability over conciseness.

**Scenario:** You have a list of dictionaries representing products. You want to get the names of all products that are in stock and cost more than 1000, converted to uppercase.

**Before:** A "clever" and complex list comprehension. This single line is doing filtering and transformation all at once, which can be hard to read and debug.

```py
in_stock_expensive_products = [
    p['name'].upper() for p in products if p.get('in_stock') and p.get('price', 0) > 1000
]
```

**After:** A standard `for` loop. This approach is more explicit, easier to read step-by-step, and much simpler to debug by printing values inside the loop.

```py
in_stock_expensive_products = []
for product in products:
    is_in_stock = product.get('in_stock', False)
    is_expensive = product.get('price', 0) > 1000

    if is_in_stock and is_expensive:
        product_name_upper = product['name'].upper()
        in_stock_expensive_products.append(product_name_upper)
```
<br>

## 2. Naming with Intent
**Principle:** Names for variables, functions, and classes should immediately reveal their purpose.

**Scenario:** A function that processes a dictionary of configuration settings.

**Before:** Using generic names like `data`, `k`, and `v`. It's not clear what kind of data is being processed.

```py
def process_data(data):
    for k, v in data.items():
        if k == 'port' and v > 1024:
            # ...
```

**After:**  Using specific, intention-revealing names. It's immediately clear that the function is configuring a database connection.

```py
def configure_database_connection(db_config):
    for setting_name, value in db_config.items():
        if setting_name == 'port' and value > 1024:
            # ...
```
<br>

## 3. Functions That Do One Thing
**Principle:** A function or method should have a single, well-defined responsibility.

**Scenario:** A script that fetches data from a URL, parses it, and saves it to a file.

**Before:** A single "fat" function that handles everything: fetching, parsing, and file I/O.

```py
import requests
import json

def process_url(url, output_file):
    # Responsibility 1: Fetching
    response = requests.get(url)

    # Responsibility 2: Parsing
    data = response.json()
    processed_data = [item['name'] for item in data]

    # Responsibility 3: File I/O
    with open(output_file, 'w') as f:
        json.dump(processed_data, f)
```

**After:** The logic is broken into smaller, reusable functions. The main function's only job is to coordinate the others.

```py
def fetch_data_from_url(url):
    return requests.get(url).json()

def parse_names_from_data(data):
    return [item['name'] for item in data]

def save_to_file(data, output_file):
    with open(output_file, 'w') as f:
        json.dump(data, f)

def process_url(url, output_file):
    raw_data = fetch_data_from_url(url)
    names = parse_names_from_data(raw_data)
    save_to_file(names, output_file)
```
<br>

## 4. Effective Comments (Explain the "Why")
**Principle:** Good comments explain why the code is the way it is, not what it does.

**Scenario:** A data cleaning function where a specific value is being removed.

**Before:** A useless comment that just repeats what the code is doing.

```py
# Remove -1 from the list
readings = [r for r in readings if r != -1]
```

**After:** The comment explains the why—the business context that the code cannot.

```py
# The sensor returns -1 for failed readings, which should be excluded from the dataset.
valid_readings = [r for r in readings if r != -1]
```
<br>

## 5. Formatting and Layout
**Principle:** A consistent, clean layout guides the reader and reduces mental friction.

**Scenario:** A typical Python class file.

**Before:** Methods are in a random order. It's hard to get a quick overview of the class.

```py
class DataProcessor:
    def process(self): # ...
    def _parse(self): # ...
    def __init__(self, data): self.data = data
```

**After:** A clean and organized class following PEP 8 conventions. The `__init__` method is first, followed by public methods, then private helper methods.

```py
class DataProcessor:
    def __init__(self, data):
        self.data = data

    def process(self):
        parsed_data = self._parse()
        # ...

    def _parse(self):
        # ...
```
<br>

## 6. Clean Error Handling
**Principle:** Use exceptions to handle errors, separating the error-handling logic from the main "happy path."

Scenario: A function that reads and parses a JSON configuration file.

Before: Returning `None` on failure. This forces the calling code to check for `None` and doesn't distinguish between a missing file and invalid JSON.

```py
def load_config(path):
    if not os.path.exists(path):
        return None
    with open(path, 'r') as f:
        try:
            return json.load(f)
        except json.JSONDecodeError:
            return None
```

**After:** Raising specific, custom exceptions. The calling code can use a clean `try/except` block to handle different errors differently.

```py
def load_config(path):
    try:
        with open(path, 'r') as f:
            return json.load(f)
    except FileNotFoundError:
        raise ConfigFileNotFoundError(f"Config file not found at: {path}")
    except json.JSONDecodeError:
        raise InvalidConfigError(f"Config file at {path} is not valid JSON.")
```
<br>

## 7. SOLID Principles
These five principles help create flexible and maintainable object-oriented designs.

### S - Single Responsibility Principle
A class should have only one reason to change.

**Before:** This `User` class has two responsibilities: managing user data and handling database persistence.

```py
class User:
    def __init__(self, name): self.name = name
    def get_name(self): return self.name
    def save(self): # ... saves user to database
```

**After:** Responsibilities are split. The `User` class holds data, and a `UserRepository` handles persistence.

```py
class User:
    def __init__(self, name): self.name = name

class UserRepository:
    def save(self, user): # ... saves user to database
```

### O - Open/Closed Principle
Open for extension, but closed for modification.

**Before:** To add a new event type, you must modify the `EventHandler` class.

```py
class EventHandler:
    def handle(self, event):
        if event['type'] == 'login': # ...
        elif event['type'] == 'logout': # ...
```

**After:** The exporter is closed. To add new behavior, you create new classes that implement an interface.

```py
class LoginEvent:
    def handle(self): # ...
class LogoutEvent:
    def handle(self): # ...

class EventHandler:
    def handle(self, event):
        event.handle()
```

### L - Liskov Substitution Principle
Subtypes must be substitutable for their base types.

**Before:** A `File` class can be written to, but a `ReadOnlyFile` subclass raises an error, breaking the contract.

```py
def write_to_all(files, data):
    for file_obj in files:
        file_obj.write(data) # Crashes if it gets a ReadOnlyFile
```

**After:** The hierarchy is honest. The function now only accepts files that are explicitly `Writable`.

```py
def write_to_all(writable_files, data):
    for file_obj in writable_files:
        file_obj.write(data) # This is now safe
```

### I - Interface Segregation Principle
Don't force classes to implement methods they don't use.

**Before:** A large `Machine` abstract class with `print_doc()` and `scan_doc()` is forced upon a `SimplePrinter` that cannot scan.

```py
from abc import ABC, abstractmethod

class Machine(ABC):
    @abstractmethod
    def print_doc(self): pass
    @abstractmethod
    def scan_doc(self): pass

class SimplePrinter(Machine):
    def scan_doc(self): raise NotImplementedError("Cannot scan")
```

**After:** Create smaller, specific abstract classes. The `SimplePrinter` only inherits from `Printer`.

```py
class Printer(ABC):
    @abstractmethod
    def print_doc(self): pass

class SimplePrinter(Printer): # ...
```

### D - Dependency Inversion Principle
High-level modules should depend on abstractions, not concrete details.

**Before:** The high-level `ReportGenerator` directly depends on the low-level `SqliteDatabase`.

```py
class SqliteDatabase:
    def get_data(self): # ...
class ReportGenerator:
    def __init__(self):
        self.db = SqliteDatabase() # Tightly coupled
    def generate(self):
        data = self.db.get_data()
```

**After:** The generator depends on an abstract `database` that is passed in (injected).

```py
class ReportGenerator:
    def __init__(self, database): # Dependency is injected
        self.database = database
    def generate(self):
        data = self.database.get_data()
```
<br>

## 8. The Art of Refactoring
**Principle:** Improve the design of existing code without changing its external behavior.

**Scenario:** A function that processes a list of raw data entries.

**Before:** A multi-step process inside a single loop. This is hard to read and mixes different levels of abstraction.

```py
def process_entries(entries):
    processed = []
    for e in entries:
        if e['value'] > 0: # filter
            # transform
            new_entry = {'id': e['id'], 'val': e['value'] * 1.1}
            processed.append(new_entry)
    return processed
```

**After:** Refactoring to use a generator expression and a dictionary comprehension. The code is more declarative and separates the filtering and transformation steps.

```py
def process_entries(entries):
    positive_entries = (e for e in entries if e['value'] > 0)
    return [
        {'id': e['id'], 'val': e['value'] * 1.1}
        for e in positive_entries
    ]
```
<br>

## 9. Tests as a Living Specification
**Principle:** Write clean, focused tests that describe the behavior of your code.

**Scenario:** Writing tests for a `calculate_average` function.

**Before:** A single, vague test that checks multiple, unrelated conditions at once.

```py
# (Using pytest syntax)
def test_average():
    assert calculate_average([1, 2, 3]) == 2
    assert calculate_average([]) == 0
    assert calculate_average([-1, 1]) == 0
```

**After:** Each requirement gets its own focused test with a descriptive name. The test suite now reads like a requirements document.

```py
# (Using pytest syntax)
def test_calculates_average_of_positive_numbers():
    assert calculate_average([1, 2, 3]) == 2

def test_returns_zero_for_an_empty_list():
    assert calculate_average([]) == 0

def test_handles_negative_numbers_correctly():
    assert calculate_average([-1, 1, 3]) == 1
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
- [ ] Is my code formatted automatically by a tool like Black or Ruff?
- [ ] Is there clear visual separation between logical blocks?

### Error Handling & Refactoring
- [ ] Is the main logic easy to read and not interrupted by error checks?
- [ ] Do I have passing tests that cover the code I'm about to change?
- [ ] Am I making small, incremental changes?

### Tests
- [ ] Is my test's name a clear sentence describing the scenario?
- [ ] Does the test focus on a single concept?
- [ ] Is it Fast, Independent, and Repeatable?