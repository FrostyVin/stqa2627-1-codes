# Advanced Browser Automation

## Objective
In the previous exercise, we wrote flat Playwright test scripts where UI locators, user actions, and test assertions lived in the same file. As an application grows, flat scripts become difficult to maintain. For example, if a single button label or input field changes, we have to fix it across dozens of tests.

In this lab, we will refactor our Pet Shop test suite into a scalable, industry-standard architecture using:
1. **The Page Object Model (POM):** Separating UI locators and page actions from test logic.
2. **Pytest Fixtures (`conftest.py`):** Centralizing database resets and Page Object initialization.
3. **Network Interception (`page.route()`):** Mocking API responses and simulating server errors without modifying the Flask backend.
4. **Automated Tracing & Codegen:** Configuring `pytest.ini` for automatic failure traces and visually finding locators with `playwright codegen`.

## Part 0: Start the Pet Shop App

Your Tasks:
1. Start the local Flask Pet Shop server in a separate terminal:
   ```bash
   python app.py
   ```
2. Verify the app is running at `http://127.0.0.1:5000/`.

## Part 1: Implementing the Page Object Model (POM)

Encapsulate all Pet Shop locators and reusable user workflows inside a `PetShopPage` class. Notice that **no assertions (`expect`)** belong inside the Page Object—the Page Object only describes *how* to interact with the page.

Your Tasks:
1. Create a new folder named `pages/` in your project root and add an empty `pages/__init__.py` file.
2. Create `pages/pet_shop_page.py` and import `Page` from `playwright.sync_api`.
3. Define a `PetShopPage` class with a class attribute `URL = "http://127.0.0.1:5000/"`.
4. Implement `__init__(self, page: Page)` to store `self.page` and define reusable locator attributes for:
   - **Headings & Feedback:** `heading` (`"Welcome to the Pet Shop!"`), `flash_message` (`#flash_message`), and `search_results` (`#search_results`).
   - **Form Inputs:** `pet_id_input`, `name_input`, `category_input` (using placeholders), and `available_checkbox`, `gender_select`, `birthday_input` (using labels).
   - **Action Buttons:** `create_btn`, `update_btn`, `delete_btn`, `search_btn`, and `list_all_btn` (using `get_by_role("button", ...)`).
5. Implement a `goto(self)` method that navigates to `self.URL`.
6. Implement a `create_pet(self, name: str, category: str, available: bool = True, gender: str = "MALE", birthday: str = "2024-01-01")` method that fills out the form, checks/unchecks the availability checkbox based on `available`, selects the gender, fills the birthday, and clicks the Create button.
7. Implement a `list_all_pets(self)` method that clicks the **List All Pets** button.

## Part 2: Centralizing Setup with Pytest Fixtures

Instead of repeating `requests.post(...)` and `PetShopPage(page)` in every test function, define a shared Pytest fixture in `tests/conftest.py`.

Your Tasks:
1. Create `tests/conftest.py`.
2. Import `pytest`, `requests`, `Page` (from `playwright.sync_api`), and `PetShopPage` (from `pages.pet_shop_page`).
3. Define a fixture `pet_shop(page: Page) -> PetShopPage` decorated with `@pytest.fixture` that:
   - Resets the backend database by sending a POST request to `"http://127.0.0.1:5000/pets/reset"`.
   - Instantiates `PetShopPage(page)`.
   - Calls `shop.goto()` and returns `shop`.

## Part 3: Writing Clean POM Tests & Soft Assertions

Now that UI details are abstracted away, write clean, readable tests using your `pet_shop` fixture and `expect.soft()` to verify multiple independent fields in a single run without stopping on the first failure.

Your Tasks:
1. Create `tests/test_pet_shop_pom.py` and import `expect` (from `playwright.sync_api`) and `PetShopPage` (from `pages.pet_shop_page`).
2. Implement `test_homepage_loads(pet_shop: PetShopPage)` to verify that `pet_shop.heading` is visible.
3. Implement `test_create_and_verify_pet(pet_shop: PetShopPage)` that:
   - Calls `pet_shop.create_pet(...)` with `name="Buddy"`, `category="Dog"`, `available=True`, `gender="MALE"`, and `birthday="2024-01-01"`.
   - Asserts `pet_shop.flash_message` has text `"Success"`.
   - Uses `expect.soft()` to verify `pet_shop.search_results` contains `"Buddy"`, `"Dog"`, `"MALE"`, and `"Available: true"`.
4. Run your refactored test suite:
   ```bash
   pytest
   ```

## Part 4: Network Interception & API Mocking

Sometimes you need to test how your UI behaves under edge cases—such as a server crash (`500 Internal Server Error`) or specific backend data—without altering the database or breaking the Flask server. Playwright's `page.route()` lets you intercept and mock HTTP requests directly in the browser.

Your Tasks:
1. Create `tests/test_pet_shop_network.py` and import `json`, `Page`, `Route`, `expect` (from `playwright.sync_api`), and `PetShopPage` (from `pages.pet_shop_page`).
2. Implement `test_mock_pet_list_response(page: Page, pet_shop: PetShopPage)`:
   - Define a `mock_pets` list containing one pet dictionary (e.g., `id: 99`, `name: "Mocked Dragon"`, `category: "Mythical"`, `available: True`, `gender: "FEMALE"`, `birthday: "2020-05-15"`).
   - Write a `handle_get_pets(route: Route)` handler that checks `if route.request.method == "GET":` and fulfills the request with `status=200`, `content_type="application/json"`, and `body=json.dumps(mock_pets)`; otherwise calls `route.continue_()`.
   - Register the route on `"**/pets"` using `page.route()`, then call `pet_shop.list_all_pets()`.
   - Assert that `pet_shop.search_results` contains `"Mocked Dragon"` and `"Mythical"`.
3. Implement `test_simulate_server_error_on_create(page: Page, pet_shop: PetShopPage)`:
   - Write a `handle_post_error(route: Route)` handler that intercepts `"POST"` requests and fulfills them with `status=500`, `content_type="application/json"`, and `body=json.dumps({"error": "Internal Server Error"})`; otherwise calls `route.continue_()`.
   - Register the route on `"**/pets"` using `page.route()`, then call `pet_shop.create_pet(name="Ghost", category="Cat")`.
   - Assert that `pet_shop.flash_message` does **not** have text `"Success"` using `.not_to_have_text("Success")`.
4. Run the network tests (or just run everything with `pytest`):
   ```bash
   pytest tests/test_pet_shop_network.py
   ```

## Part 5: Automating Error Tracing with `pytest.ini`

Instead of typing `--tracing=retain-on-failure` every time you run Pytest, configure `pytest.ini` so failed tests always generate a Trace Viewer archive automatically.

Your Tasks:
1. Create a `pytest.ini` file in your project root.
2. Add a `[pytest]` section with:
   - `pythonpath = .`
   - `addopts = --tracing=retain-on-failure --output=test-results`
   - `testpaths = tests`
3. Run the full test suite with a single command:
   ```bash
   pytest
   ```
4. If any test fails, inspect its trace using:
   ```bash
   playwright show-trace test-results/[failing-test-folder]/trace.zip
   ```
   *(Adjust the directory or file path if necessary for your OS/test name.)*

## Part 6: Exploring Playwright Codegen

Playwright can record your clicks and automatically generate Python locator code.

Your Tasks:
1. Launch Playwright Codegen pointed at your local Pet Shop app:
   ```bash
   playwright codegen http://127.0.0.1:5000/
   ```
2. Interact with the Pet Shop form in the browser window that opens.
3. Watch the **Playwright Inspector** window generate `get_by_role()`, `get_by_placeholder()`, and `get_by_label()` calls in real time.
4. Click the **Pick Locator** icon in the Inspector to hover over elements and inspect Playwright's recommended locators.

## Part 7: Additional Independent Challenges

Complete the following tasks for further exercises:

1. **Extend the Page Object:** Add `update_pet(pet_id, ...)` and `delete_pet(pet_id)` methods to `pages/pet_shop_page.py`, then write corresponding tests in `tests/test_pet_shop_pom.py`.
2. **Mock an Empty State:** In `tests/test_pet_shop_network.py`, write a test that intercepts `GET /pets` and returns an empty JSON array `[]`. Click **List All Pets** and assert how the UI handles having zero pets.
3. **Cross-Browser Verification:** Run your entire test suite against Firefox or WebKit using the `--browser` flag:
   ```bash
   pytest --browser firefox
   ```
