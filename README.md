# E-Commerce Playwright Automation

A Python-based UI test automation framework for testing e-commerce workflows on [SauceDemo](https://www.saucedemo.com/).

## Tech Stack
- Python
- Playwright 
- Pytest
- Page Object Model (POM)
- GitHub Actions
- HTML Reporting

## Test Coverage
- Login validation (positive and negative scenarios)
- Product listing and sorting
- Product details verification
- Shopping cart operations
- Checkout information validation
- Order summary and completion details

## Project Structure
```text
ecommerce-playwright-automation/
├── .github/workflows/
├── pages/
├── tests/
├── config.py
├── pytest.ini
└── requirements.txt
```

## Setup & Execution

**1. Install dependencies**
```bash
pip install -r requirements.txt
```

**2. Install browser**
```bash
python -m playwright install chromium
```

**3. Run all tests**
```bash
python -m pytest
```

**4. Run tests with browser visible**
```bash
python -m pytest --headed
```

**5. Generate HTML report**
```bash
python -m pytest --html=reports/report.html --self-contained-html
```

## GitHub Repository
[View Project Repository](https://github.com/sanjana8031/ecommerce-playwright-automation-customised/tree/main/ecommerce-playwright-automation)

## Author
Sanjana
