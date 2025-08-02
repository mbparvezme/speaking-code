# Clean Code Principles: JavaScript Examples

This document provides practical JavaScript examples for the core principles of writing clean, readable, and maintainable code. Each section demonstrates a "before" (a common but messy approach) and an "after" (a clean, refactored version).

## 1. Clarity Over Cleverness

**Principle:** Code should be simple and easy to understand, not a dense puzzle. Prioritize readability over conciseness.

**Scenario:** You need to fetch user data from an API and then get their posts. This involves multiple asynchronous calls.

**Before:** A "clever" chain of `.then()` calls. While it works, it creates a nested "pyramid" structure that can be hard to follow, especially if more steps are added.

```js
function getUserPosts(userId) {
    return fetch(`https://api.example.com/users/${userId}`)
        .then(response => response.json())
        .then(user => {
            return fetch(`https://api.example.com/posts?userId=${user.id}`)
                .then(response => response.json());
        })
        .catch(err => console.error("API request failed:", err));
}
```

**After:** Using `async/await` with a `try/catch` block. The code now reads like a simple, synchronous story, which is much more intuitive.

```js
async function getUserPosts(userId) {
    try {
        const userResponse = await fetch(`https://api.example.com/users/${userId}`);
        const user = await userResponse.json();

        const postsResponse = await fetch(`https://api.example.com/posts?userId=${user.id}`);
        const posts = await postsResponse.json();

        return posts;
    } catch (error) {
        console.error("API request failed:", error);
    }
}
```
<br>

## 2. Naming with Intent
**Principle:** Names for variables, functions, and classes should immediately reveal their purpose.

**Scenario:** You need to update a user's profile information on a web page. You select a few DOM elements and update their content.

**Before:** Using short, generic variable names like `el`, `ctr`, and `txt`. It's impossible to know what these refer to without carefully reading the selectors every time.

```js
// What is 'ctr'? What does 'el' contain?
const ctr = document.querySelector('.user-profile');
const el = ctr.querySelector('.status-text');
const btn = ctr.querySelector('.action-button');

el.textContent = 'Active';
btn.disabled = true;
```

**After:** With intention-revealing names, the function's purpose is perfectly clear.

```js
const userProfileContainer = document.querySelector('.user-profile');
const userStatusText = userProfileContainer.querySelector('.status-text');
const deactivateProfileButton = userProfileContainer.querySelector('.action-button');

userStatusText.textContent = 'Active';
deactivateProfileButton.disabled = true;
```
<br>

## 3. Functions That Do One Thing
**Principle:** A function should have a single, well-defined responsibility.

**Scenario:** Handling a form submission in a web application.

**Before:** A single function that does everything: reads form values, validates them, and sends them to a server.

```js
function handleProfileUpdate(event) {
    event.preventDefault();

    // Responsibility 1: Reading form data
    const username = event.target.elements.username.value;
    const email = event.target.elements.email.value;

    // Responsibility 2: Validation
    if (username.length < 3 || !email.includes('@')) {
        showError("Invalid input!");
        return;
    }

    // Responsibility 3: API call
    api.updateUser({ username, email });
}
```

**After:** The logic is broken into smaller, reusable functions. The main handler's only job is to coordinate the others.

```js
function getFormData(form) {
    const username = form.elements.username.value;
    const email = form.elements.email.value;
    return { username, email };
}

function validateProfileData({ username, email }) {
    if (username.length < 3 || !email.includes('@')) {
        throw new Error("Invalid input!");
    }
}

function handleProfileUpdate(event) {
    event.preventDefault();
    try {
        const profileData = getFormData(event.target);
        validateProfileData(profileData);
        api.updateUser(profileData);
    } catch (error) {
        showError(error.message);
    }
}

```
<br>

## 4. Effective Comments (Explain the "Why")
**Principle:** Good comments explain why the code is the way it is, not what it does. The code itself should be clear enough to explain the "what".

**Scenario:** Using a regular expression to validate a specific ID format required by a legacy system.

**Before:** A useless comment that tries to explain the complex regex pattern, which is just as confusing as the pattern itself.

```js
// Checks for a letter, then 3 digits, a hyphen, and a final letter.
const pattern = /^[A-Z]\d{3}-[A-Z]$/;
if (pattern.test(inputId)) {
    // ...
}
```

**After:** A well-named constant makes the what clear. The comment explains the why—the business context that the code cannot.

```js
// This specific format is required to support legacy invoice numbers (e.g., "A123-X").
const LEGACY_INVOICE_ID_REGEX = /^[A-Z]\d{3}-[A-Z]$/;
if (LEGACY_INVOICE_ID_REGEX.test(inputId)) {
    // ...
}
```
<br>

## 5. Formatting and Layout
**Principle:** A consistent, clean layout guides the reader and reduces mental friction. High-level concepts should come before low-level details.

**Scenario:** A JavaScript module for a shopping cart that handles adding items and calculating totals.

**Before:** A messy file with functions and variables in a random order. It's hard to quickly understand the module's public interface.

```js
let items = [];
function addToCart(item) { /* ... */ }
const TAX_RATE = 0.07;
function calculateTotal() { /* ... */ }
function applyTax(total) { /* ... */ }
export { addToCart, calculateTotal };
```

**After:** A clean and organized file. State, public functions, and private helper functions are grouped into logical sections.

```js
// =================================
// Module State
// =================================
const TAX_RATE = 0.07;
let items = [];

// =================================
// Public API
// =================================
export function addToCart(item) {
    items.push(item);
}

export function calculateTotal() {
    const subtotal = items.reduce((sum, item) => sum + item.price, 0);
    const totalWithTax = _applyTax(subtotal);
    return totalWithTax;
}

// =================================
// Private Helper Functions
// =================================
function _applyTax(total) {
    return total * (1 + TAX_RATE);
}
```
<br>

## 6. Clean Error Handling
**Principle:** Use exceptions to handle errors, separating the error-handling logic from the main "happy path" of your code.

**Scenario:** Parsing a configuration string from `localStorage`, which might be missing or contain invalid JSON.

**Before:** The main logic is interrupted and cluttered with `if` checks to see if the data exists and is valid.

```js
function loadUserConfig() {
    const configJson = localStorage.getItem('userConfig');
    if (!configJson) {
        return getDefaultConfig();
    }
    // What if configJson is not valid JSON? This will crash.
    const config = JSON.parse(configJson);
    return config;
}
```

**After:** The main story is clean and lives in a `try` block. The error-handling is cleanly separated in a `catch` block, handling both missing data and parsing errors gracefully.

```js
function loadUserConfig() {
    try {
        const configJson = localStorage.getItem('userConfig');
        // The 'happy path' assumes everything works.
        return JSON.parse(configJson);
    } catch (error) {
        // Any failure (missing item, invalid JSON) is handled here.
        console.warn("Could not load user config, using defaults.", error);
        return getDefaultConfig();
    }
}
```
<br>

## 7. SOLID Principles
These five principles help create flexible and maintainable object-oriented designs.

### S - Single Responsibility Principle
A class should have only one reason to change.

**Scenario:** A class that both fetches data from an API and then manipulates the DOM to display it.

**Before:** This `DisplayUser` class has two responsibilities: API calls and DOM updates. If the API endpoint changes, you change this class. If the HTML structure changes, you also change this class.

```js
class DisplayUser {
    constructor(userId) {
        this.userId = userId;
    }

    async show() {
        // Responsibility 1: Fetching data
        const response = await fetch(`/api/users/${this.userId}`);
        const user = await response.json();

        // Responsibility 2: DOM manipulation
        const nameElement = document.querySelector('.username');
        nameElement.textContent = user.name;
    }
}
```
**After:** We split the responsibilities into two separate classes.

```js
class ApiService {
    async fetchUser(userId) {
        const response = await fetch(`/api/users/${userId}`);
        return response.json();
    }
}

class UserInterface {
    displayUser(user) {
        const nameElement = document.querySelector('.username');
        nameElement.textContent = user.name;
    }
}
```

### O - Open/Closed Principle
Software should be open for extension, but closed for modification.

**Scenario:** A system that needs to filter a list of products based on different criteria.

**Before:** To add a new filter (e.g., by size), you must modify the `ProductFilter` class, adding another `if` condition. This is risky.

```js
class ProductFilter {
    filter(products, spec) {
        if (spec.type === 'color') {
            return products.filter(p => p.color === spec.value);
        } else if (spec.type === 'price') {
            return products.filter(p => p.price < spec.value);
        }
    }
}
```

**After:** The filter is closed. To add new behavior, you create new specification classes. The original code doesn't change.

```js
class ColorSpecification {
    constructor(color) { this.color = color; }
    isSatisfied(item) { return item.color === this.color; }
}

class PriceSpecification {
    constructor(price) { this.price = price; }
    isSatisfied(item) { return item.price < this.price; }
}

class ProductFilter {
    filter(products, spec) {
        return products.filter(p => spec.isSatisfied(p));
    }
}
```

### L - Liskov Substitution Principle
Subtypes must be substitutable for their base types without altering the program's correctness.

**Scenario:** You have a base `Notification` component and a specialized `PopupNotification` that adds a sound effect.

**Before:** A function expects any notification to simply show a message. The `PopupNotification` subclass adds a `playSound()` side effect, which might be an unexpected behavior for the caller.

```js
class Notification {
    show(message) { /* displays message in a toast */ }
}

class PopupNotification extends Notification {
    show(message) {
        super.show(message);
        this.playSound(); // Unexpected side effect
    }
    playSound() { /* ... */ }
}
```

**After:** The subclass should not introduce surprising side effects. If a sound is needed, it should be an explicit part of the design, not hidden in an override. A better approach is often composition over inheritance.

```js
class Notifier {
    show(message) { /* displays message */ }
}
class SoundPlayer {
    play() { /* ... */ }
}

// Compose behaviors instead of inheriting them
class Popup {
    constructor() {
        this.notifier = new Notifier();
        this.sound = new SoundPlayer();
    }
    showWithSound(message) {
        this.notifier.show(message);
        this.sound.play();
    }
}
```

### I - Interface Segregation Principle
Clients should not be forced to depend on methods they do not use.

**Scenario:** A large `SettingsManager` class that handles user preferences, application state, and theme settings.

**Before:** A component that only needs to change the theme is forced to have a dependency on the entire `SettingsManager`, including methods for user preferences it doesn't need.

```js
class SettingsManager {
    getUserPrefs() { /* ... */ }
    setUserPrefs() { /* ... */ }
    getTheme() { /* ... */ }
    setTheme() { /* ... */ }
}

class ThemeSwitcher {
    constructor(settings) {
        this.settings = settings; // Depends on the whole manager
    }
    changeTheme(theme) {
        this.settings.setTheme(theme);
    }
}
```
**After:**  We break the large class into smaller, more focused modules. The `ThemeSwitcher` now only depends on what it actually uses.

```js
class ThemeManager {
    getTheme() { /* ... */ }
    setTheme() { /* ... */ }
}
class UserPreferenceManager {
    getPrefs() { /* ... */ }
    setPrefs() { /* ... */ }
}

class ThemeSwitcher {
    constructor(themeManager) { // Only depends on the theme manager
        this.themeManager = themeManager;
    }
    changeTheme(theme) {
        this.themeManager.setTheme(theme);
    }
}
```

### D - Dependency Inversion Principle
High-level modules should depend on abstractions, not concrete details.

**Scenario:** A high-level `DataChart` component that needs data.

**Before:** The `DataChart` component directly depends on a concrete `MySqlDatabase` class. It's impossible to test this chart without a real database or to switch to a different data source.

```js
class MySqlDatabase {
    getChartData() { /* connects to MySQL and fetches data */ }
}

class DataChart {
    constructor() {
        this.db = new MySqlDatabase(); // Tightly coupled to a specific database
    }
    draw() {
        const data = this.db.getChartData();
        // ... logic to draw the chart
    }
}
```
**After:** The `DataChart` depends on an abstract `dataSource` that is passed in (injected). It can now work with any data source.

```js
class MySqlDatabase {
    getChartData() { /* ... */ }
}
class MockDataSource { // For testing
    getChartData() { return [10, 20, 30]; }
}

class DataChart {
    constructor(dataSource) { // Dependency is injected
        this.dataSource = dataSource;
    }
    draw() {
        const data = this.dataSource.getChartData();
        // ... logic to draw the chart
    }
}
```
<br>

## 8. The Art of Refactoring
**Principle:** Improve the design of existing code without changing its external behavior.

**Scenario:** A function that builds an HTML string for a list of users.

**Before:** A loop using manual string concatenation (`+=`). This is hard to read and easy to make mistakes with (e.g., forgetting a closing tag).

```js
function createUserList(users) {
    let html = '<ul>';
    for (const user of users) {
        html += '<li>' + user.name + '</li>';
    }
    html += '</ul>';
    return html;
}
```

**After:** Refactoring to use `map` and `join` with template literals. The code is more declarative, readable, and less prone to syntax errors.

```js
function createUserList(users) {
    const listItems = users.map(user => `  <li>${user.name}</li>`);
    return `<ul>\n${listItems.join('\n')}\n</ul>`;
}
```
<br>

## 9. Tests as a Living Specification
**Principle:** Write clean, focused tests that describe the behavior of your code.

**Scenario:** Writing tests for a function that calculates a shopping cart total.

**Before:** A single, vague test that checks multiple, unrelated conditions at once.

```js
test('cart total calculation', () => {
    expect(calculateTotal([])).toBe(0); // empty cart
    expect(calculateTotal([{ price: 10 }, { price: 20 }])).toBe(30); // simple sum
    expect(calculateTotal([{ price: 10, qty: 2 }])).toBe(20); // with quantity
});
```

**After:** Each requirement gets its own focused test with a descriptive name. The test suite now reads like a requirements document.

```js
describe('calculateTotal', () => {
    test('should return 0 for an empty cart', () => {
        expect(calculateTotal([])).toBe(0);
    });

    test('should sum the prices of all items', () => {
        const items = [{ price: 10 }, { price: 20 }, { price: 5 }];
        expect(calculateTotal(items)).toBe(35);
    });

    test('should handle items with quantities', () => {
        const items = [{ price: 10, qty: 3 }, { price: 5, qty: 1 }];
        expect(calculateTotal(items)).toBe(35);
    });
});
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
- [ ] Is my code formatted automatically by a tool like Prettier?
- [ ] Is there clear visual separation between logical blocks?

### Error Handling & Refactoring
- [ ] Is the main logic easy to read and not interrupted by error checks?
- [ ] Do I have passing tests that cover the code I'm about to change?
- [ ] Am I making small, incremental changes?

### Tests
- [ ] Is my test's name a clear sentence describing the scenario?
- [ ] Does the test focus on a single concept?
- [ ] Is it Fast, Independent, and Repeatable?