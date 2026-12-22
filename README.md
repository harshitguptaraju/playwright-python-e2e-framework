# playwright-python-e2e-framework
Production-grade End-to-End (E2E) test automation framework built with Python, Playwright, and Pytest using Page Object Model (POM), Allure Reports, parallel execution, and GitHub Actions CI/CD.

# 🎭 Playwright Python E2E Test Automation Framework

[![Playwright E2E Tests](https://github.com<your-username>/playwright-python-e2e-framework/actions/workflows/playwright.yml/badge.svg)](https://github.com<your-username>/playwright-python-e2e-framework/actions/workflows/playwright.yml)
![Python](https://shields.io)
![Playwright](https://shields.io)
![Pytest](https://shields.io)

A scalable, production-grade End-to-End (E2E) test automation framework built using **Python**, **Playwright**, and **Pytest**. Designed around the **Page Object Model (POM)** architecture, this framework features parallel execution, rich Allure reporting, automatic failure diagnostics, environment-based configuration, and CI/CD integration via GitHub Actions.

---

## 🚀 Key Features & Design Decisions

* **Page Object Model (POM) & BasePage Wrapper:** Centralizes common browser interactions, explicit waits, and assertions inside `BasePage` to eliminate code duplication and simplify maintenance.
* **Resilient Locator Strategy:** Prioritizes Playwright's user-facing locators (`get_by_role`, `get_by_placeholder`) over fragile XPath selectors to minimize test flakiness.
* **Parallel Execution:** Powered by `pytest-xdist` (`-n auto`) to execute test suites concurrently across multiple CPU workers.
* **Automated Failure Diagnostics:** Custom Pytest hooks in `conftest.py` automatically capture and attach full-page screenshots and **Playwright Trace Viewer** ZIP archives whenever a test fails.
* **Data-Driven & Parameterized Testing:** Supports external JSON test payloads and Pytest parametrization (`@pytest.mark.parametrize`) for negative and boundary testing.
* **CI/CD Ready:** Pre-configured **GitHub Actions** workflow for automated headless execution on every push and pull request.

---

## 🛠️ Tech Stack

| Component | Technology |
| :--- | :--- |
| **Language** | Python 3.11+ |
| **Automation Engine** | Playwright (Sync API) |
| **Test Runner** | Pytest |
| **Parallelism** | `pytest-xdist` |
| **Reporting** | Allure Framework |
| **Configuration** | `python-dotenv` |
| **CI/CD** | GitHub Actions |

---

## 📁 Project Architecture

```text
playwright-python-e2e-framework/
├── .github/
│   └── workflows/
│       └── playwright.yml      # GitHub Actions CI/CD pipeline
├── assets/
│   └── allure-report.png       # Sample report screenshot (add yours here)
├── config/
│   └── config.py               # Environment variables & base URLs
├── pages/
│   ├── base_page.py            # Reusable wrapper methods & assertions
│   ├── login_page.py           # Login page objects & interactions
│   └── inventory_page.py       # Product catalog & cart page objects
├── tests/
│   ├── test_login.py           # Authentication & negative test cases
│   └── test_e2e_checkout.py    # End-to-End user journey tests
├── utils/
│   └── test_data.json          # External test data payloads
├── .env.example                # Sample environment variables template
├── conftest.py                 # Pytest fixtures, hooks & failure capture
├── pytest.ini                  # Pytest CLI flags & custom markers
└── requirements.txt            # Project dependencies
```

---

## 🧪 Covered Test Scenarios

| Module | Test Case ID | Scenario Description | Suite Type |
| :--- | :--- | :--- | :--- |
| **Authentication** | `TC_01` | Verify successful login with valid standard user credentials | Smoke |
| **Authentication** | `TC_02` | Validate error messages for locked-out and invalid user credentials | Regression |
| **Inventory & Cart** | `TC_03` | Add products to cart and verify dynamic cart badge count updates | Smoke |
| **Checkout Flow** | `TC_04` | Complete End-to-End product selection, checkout form, and order confirmation | E2E / Smoke |

---

## ⚙️ Prerequisites & Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com<your-username>/playwright-python-e2e-framework.git
   cd playwright-python-e2e-framework
   ```

2. **Create and activate a virtual environment:**
   ```bash
   python -m venv venv
   # Windows:
   venv\Scripts\activate
   # macOS/Linux:
   source venv/bin/activate
   ```

3. **Install dependencies and Playwright browsers:**
   ```bash
   pip install -r requirements.txt
   playwright install
   ```

4. **Configure Environment Variables:**
   Create a `.env` file in the root directory (or copy `.env.example`):
   ```env
   BASE_URL=https://saucedemo.com
   STANDARD_USER=standard_user
   PASSWORD=secret_sauce
   ```

---

## ▶️ Running Tests

* **Run all tests in parallel (Headless mode):**
  ```bash
  pytest -n auto --headed=false
  ```

* **Run specific test suites using custom markers:**
  ```bash
  pytest -m smoke
  pytest -m regression
  ```

* **Run tests across different browsers (`chromium`, `firefox`, `webkit`):**
  ```bash
  pytest --browser firefox
  ```

---

## 📊 Reports & Failure Debugging

* **Generate and view the interactive Allure Report:**
  ```bash
  allure serve allure-results
  ```

  *(Tip: Add a screenshot of your Allure dashboard inside `assets/allure-report.png` and uncomment the line below to showcase it here)*
  <!-- ![Allure Report Dashboard](assets/allure-report.png) -->

* **Inspect Playwright Trace on test failure:**
  ```bash
  playwright show-trace test-results/<trace-folder>/trace.zip
  ```

---

## 🗺️ Future Roadmap

* [ ] Add an API testing layer using Playwright's `APIRequestContext` for fast backend test data setup.
* [ ] Implement `storage_state` authentication caching to bypass repetitive UI login steps.
* [ ] Add `Dockerfile` and `docker-compose.yml` for containerized test execution.

---

## 🤝 Author

* **Harshit Gupta** – [LinkedIn]([(https://www.linkedin.com/in/harshit-gupta-a01734423/)]) | [GitHub]([(https://github.com/harshitguptaraju)])
