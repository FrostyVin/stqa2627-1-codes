### Part 1 solution

```py
from playwright.sync_api import Page

class PetShopPage:
    URL = "http://127.0.0.1:5000/"

    def __init__(self, page: Page):
        self.page = page

        # Headings & Feedback
        self.heading = page.get_by_role("heading", name="Welcome to the Pet Shop!")
        self.flash_message = page.locator("#flash_message")
        self.search_results = page.locator("#search_results")

        # Form Inputs
        self.pet_id_input = page.get_by_placeholder("Pet ID (for update/delete/search)")
        self.name_input = page.get_by_placeholder("Name")
        self.category_input = page.get_by_placeholder("Category")
        self.available_checkbox = page.get_by_label("Available:")
        self.gender_select = page.get_by_label("Gender:")
        self.birthday_input = page.get_by_label("Birthday:")

        # Action Buttons
        self.create_btn = page.get_by_role("button", name="Create")
        self.update_btn = page.get_by_role("button", name="Update")
        self.delete_btn = page.get_by_role("button", name="Delete")
        self.search_btn = page.get_by_role("button", name="Search")
        self.list_all_btn = page.get_by_role("button", name="List All Pets")

    def goto(self):
        self.page.goto(self.URL)

    def create_pet(
        self,
        name: str,
        category: str,
        available: bool = True,
        gender: str = "MALE",
        birthday: str = "2024-01-01",
    ):
        self.name_input.fill(name)
        self.category_input.fill(category)

        if available:
            self.available_checkbox.check()
        else:
            self.available_checkbox.uncheck()

        self.gender_select.select_option(gender)
        self.birthday_input.fill(birthday)
        self.create_btn.click()

    def list_all_pets(self):
        self.list_all_btn.click()
```

### Part 2 solution

```py
import pytest
import requests
from playwright.sync_api import Page
from pages.pet_shop_page import PetShopPage

@pytest.fixture
def pet_shop(page: Page) -> PetShopPage:
    """Resets the backend database and returns an initialized PetShopPage."""
    requests.post("http://127.0.0.1:5000/pets/reset")
    shop = PetShopPage(page)
    shop.goto()
    return shop
```

### Part 3 solution

```py
from playwright.sync_api import expect
from pages.pet_shop_page import PetShopPage

def test_homepage_loads(pet_shop: PetShopPage):
    expect(pet_shop.heading).to_be_visible()

def test_create_and_verify_pet(pet_shop: PetShopPage):
    pet_shop.create_pet(
        name="Buddy",
        category="Dog",
        available=True,
        gender="MALE",
        birthday="2024-01-01",
    )

    expect(pet_shop.flash_message).to_have_text("Success")

    # Soft assertions check all conditions and report every failure at once
    expect.soft(pet_shop.search_results).to_contain_text("Buddy")
    expect.soft(pet_shop.search_results).to_contain_text("Dog")
    expect.soft(pet_shop.search_results).to_contain_text("MALE")
    expect.soft(pet_shop.search_results).to_contain_text("Available: true")
```

### Part 4 solution

```py
import json
from playwright.sync_api import Page, Route, expect
from pages.pet_shop_page import PetShopPage

def test_mock_pet_list_response(page: Page, pet_shop: PetShopPage):
    """Intercepts GET /pets and returns fake data without touching the database."""
    mock_pets = [
        {
            "id": 99,
            "name": "Mocked Dragon",
            "category": "Mythical",
            "available": True,
            "gender": "FEMALE",
            "birthday": "2020-05-15",
        }
    ]

    def handle_get_pets(route: Route):
        if route.request.method == "GET":
            route.fulfill(
                status=200,
                content_type="application/json",
                body=json.dumps(mock_pets),
            )
        else:
            route.continue_()

    page.route("**/pets", handle_get_pets)

    pet_shop.list_all_pets()

    expect(pet_shop.search_results).to_contain_text("Mocked Dragon")
    expect(pet_shop.search_results).to_contain_text("Mythical")

def test_simulate_server_error_on_create(page: Page, pet_shop: PetShopPage):
    """Simulates a 500 Internal Server Error when clicking Create."""
    def handle_post_error(route: Route):
        if route.request.method == "POST":
            route.fulfill(
                status=500,
                content_type="application/json",
                body=json.dumps({"error": "Internal Server Error"}),
            )
        else:
            route.continue_()

    page.route("**/pets", handle_post_error)

    pet_shop.create_pet(name="Ghost", category="Cat")

    # Verify the UI does not falsely report Success
    expect(pet_shop.flash_message).not_to_have_text("Success")
```
