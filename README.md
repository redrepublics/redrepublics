# Vladislav Zherebyov
### Senior QA Engineer | Python Test Automation | API & Backend Testing

<p align="center">
  <img src="https://img.shields.io/badge/QA-Quality%20Engineering-1565C0?style=for-the-badge" alt="Quality Engineering">
  <img src="https://img.shields.io/badge/Python-Automation-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python Automation">
  <img src="https://img.shields.io/badge/API-Backend%20Testing-00897B?style=for-the-badge" alt="API Backend Testing">
</p>

<p align="center">
  <a href="https://github.com/redrepublics">
    <img src="https://img.shields.io/badge/GitHub-redrepublics-181717?style=flat&logo=github" alt="GitHub">
  </a>
  <a href="https://career.habr.com/vjerebiov">
    <img src="https://img.shields.io/badge/Habr%20Career-Profile-65A3BE?style=flat" alt="Habr Career">
  </a>
</p>

---

## 👨‍💻 About Me

Senior QA Engineer with **8+ years of commercial experience in software testing and 19+ years in IT**.

My professional background includes backend, REST API, integration, and microservices testing, as well as test automation and complex system diagnostics.

I have experience working with distributed systems, databases, asynchronous integrations, and enterprise infrastructure.

Currently expanding my Python test automation expertise, focusing on building maintainable UI and API automation solutions using Python, Selenium WebDriver, Pytest, and Allure Report.

My approach combines strong QA fundamentals, analytical thinking, test design, and practical automation skills.

## 🎯 Core Expertise

```mermaid
flowchart TD
    QA["QUALITY ENGINEERING"]
    QA --> MANUAL["Manual Testing"]
    QA --> AUTO["Test Automation"]
    QA --> BACK["Backend & API"]
    QA --> INFRA["Infrastructure & Integration"]

    MANUAL --> M1["Functional Testing"]
    MANUAL --> M2["Regression Testing"]
    MANUAL --> M3["Test Design"]

    AUTO --> A1["Python"]
    AUTO --> A2["Selenium"]
    AUTO --> A3["Pytest"]
    AUTO --> A4["Allure"]

    BACK --> B1["REST API"]
    BACK --> B2["Microservices"]
    BACK --> B3["SQL & Databases"]

    INFRA --> I1["Logs & Diagnostics"]
    INFRA --> I2["Message Brokers"]
    INFRA --> I3["Distributed Systems"]
```

## 🛠 Technology Stack

### Python Test Automation

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Selenium-43B02A?style=for-the-badge&logo=selenium&logoColor=white" alt="Selenium">
  <img src="https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" alt="Pytest">
  <img src="https://img.shields.io/badge/Allure-8A2BE2?style=for-the-badge" alt="Allure">
  <img src="https://img.shields.io/badge/Faker-FF9800?style=for-the-badge" alt="Faker">
</p>

- Python test development
- Selenium WebDriver
- Pytest fixtures and parametrization
- Page Object Model (POM)
- Explicit Waits and Expected Conditions
- XPath and CSS selectors
- Faker for dynamic test data
- Assertions and UI validation
- Test environment configuration

### API & Backend Testing

<p>
  <img src="https://img.shields.io/badge/REST_API-Testing-009688?style=for-the-badge" alt="REST API">
  <img src="https://img.shields.io/badge/JSON-Data-555555?style=for-the-badge&logo=json&logoColor=white" alt="JSON">
  <img src="https://img.shields.io/badge/SQL-Database-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="SQL">
</p>

- REST API testing
- HTTP methods and status codes
- Request and response validation
- JSON data validation
- Backend and microservices testing
- Integration and end-to-end testing
- Database validation and SQL
- Asynchronous integrations

### Test Reporting & Development Tools

<p>
  <img src="https://img.shields.io/badge/Allure-Report-8A2BE2?style=for-the-badge" alt="Allure Report">
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git">
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub">
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java">
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux">
</p>

- Allure Report and `allure-pytest`
- Git version control
- GitHub repository management
- Java-based test automation experience
- Linux fundamentals
- Docker fundamentals

---

## 🐍 Python Test Automation

My current development focus is building maintainable automated tests using Python and modern testing tools.

### Automation Workflow

```mermaid
flowchart LR
    A["Test Design"] --> B["Pytest"]
    B --> C["Fixtures"]
    C --> D["Selenium WebDriver"]
    D --> E["Browser"]
    E --> F["Assertions"]
    F --> G["Allure Results"]
    G --> H["HTML Report"]
```

### Practical Automation Skills

| Area | Tools and Techniques |
|---|---|
| Language | Python |
| Browser automation | Selenium WebDriver |
| Test framework | Pytest |
| Architecture | Page Object Model |
| Test setup | Fixtures, conftest.py |
| Test coverage | Parametrization, positive and negative scenarios |
| Element interaction | XPath, CSS, By.ID |
| Synchronization | Explicit Waits, Expected Conditions |
| Test data | Faker |
| Reporting | Allure Report |

---

## 🏗 Test Automation Architecture

I use Page Object Model principles to separate test scenarios from browser interaction logic.

```mermaid
flowchart TD
    T["Test Cases"] --> P["Page Object"]
    T --> D["Test Data"]
    P --> B["BasePage"]
    P --> L["Locators"]
    B --> S["Selenium WebDriver"]
    S --> C["Chrome Browser"]
    T --> A["Assertions"]
    A --> R["Allure Report"]
```

### Main Architecture Components

- **BasePage** — reusable browser interaction methods.
- **Page Locators** — centralized element identification.
- **Test Data** — separate storage for test values and expected results.
- **conftest.py** — Pytest fixtures and browser lifecycle management.
- **Test Cases** — positive, negative, and boundary scenarios.
- **Allure** — structured test execution reporting.

---

## 🚀 Featured Project

### Selenium UI Form Automation

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Selenium-43B02A?style=flat&logo=selenium&logoColor=white" alt="Selenium">
  <img src="https://img.shields.io/badge/Pytest-0A9EDC?style=flat&logo=pytest&logoColor=white" alt="Pytest">
  <img src="https://img.shields.io/badge/Allure-8A2BE2?style=flat" alt="Allure">
</p>

**Python-based UI test automation project using Selenium WebDriver and Pytest.**

The project demonstrates practical implementation of UI automation for web forms, covering authentication workflows, input validation, and form submission scenarios.

<details>
<summary><b>🔐 Authentication Testing</b></summary>

- Successful authentication with valid credentials
- Negative authentication scenarios
- Invalid login and password combinations
- Empty field validation
- Input containing whitespace
- Error message verification
- Logout functionality
- Repeated authentication after logout

[View Authentication Tests](https://github.com/redrepublics/selenuim_from_ui_form/tree/main/authentication_tests)

</details>

<details>
<summary><b>📝 Text Box Testing</b></summary>

- Form field interaction and submission
- Validation of displayed values
- Cyrillic input testing
- Special character handling
- Empty field scenarios
- Long text input validation
- Dynamic test data generation with Faker

[View Text Box Tests](https://github.com/redrepublics/selenuim_from_ui_form/tree/main/textbox_tests)

</details>

### Implemented Engineering Practices

- Page Object Model
- Reusable BasePage class
- Centralized page locators
- Separate test data management
- Pytest fixtures and parametrization
- Selenium explicit waits
- Positive and negative test coverage
- Allure annotations and step reporting
- HTML test report generation

**[View Full Project on GitHub →](https://github.com/redrepublics/selenuim_from_ui_form)**

---

## 🔬 API & Backend Testing

My commercial QA background includes testing backend services, APIs, integrations, and distributed applications.

Key areas of expertise:

- REST API functionality and validation
- Integration between backend services
- Database consistency and SQL checks
- Microservices communication
- Asynchronous processing
- Log analysis and troubleshooting
- Functional and regression testing
- Test documentation and defect analysis

## 📚 Education & Professional Development

- **2026** — Stepik: AI Application Testing; QA for LLM; Neural Network and AI Agent Testing; 1C Testing with Vanessa Automation
- **2023** — SkillFactory: Python QA Automation Engineer
- **2022** — Be-tester: Manual Software Testing
- **2022** — OTUS: Load Testing
- **2022** — GeekBrains: Introduction to Web Security
- **2021** — GeekBrains: Linux Fundamentals

## 👨‍💻 Connect With Me

<p>
  <a href="https://github.com/redrepublics">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub">
  </a>
  <a href="https://career.habr.com/vjerebiov">
    <img src="https://img.shields.io/badge/Habr_Career-65A3BE?style=for-the-badge" alt="Habr Career">
  </a>
  <a href="https://www.linkedin.com/in/vjerebiov/">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn">
  </a>
</p>

---

<p align="center">
  <b>QUALITY ENGINEERING · TEST AUTOMATION · BACKEND & API</b>
  <br>
  **[🇬🇧 Russian version](https://redrepublics.github.io/)**  
  <br>
  <i>Building reliable software through quality, engineering, and continuous improvement.</i>
</p>
