\# Selenium Framework Design



An end-to-end UI test automation framework built in Java for a demo e-commerce web application. It combines the Page Object Model, TestNG, Cucumber BDD, data-driven testing and detailed HTML reporting.



Application under test: https://rahulshettyacademy.com/client (a public practice site used for automation training).



\## Tech Stack

\- Java

\- Selenium WebDriver 4

\- TestNG

\- Cucumber (BDD / Gherkin)

\- Maven

\- ExtentReports

\- Jackson (JSON data handling)

\- WebDriverManager



\## Key Features

\- Page Object Model with an abstract component class for shared waits and utilities

\- A base test class that handles driver setup and teardown

\- End-to-end scenarios: login, product search, add to cart, checkout, order confirmation and order history

\- Negative scenarios: invalid login and wrong cart item validation

\- Cucumber feature files with step definitions and tags (@Regression, @ErrorValidation), run through a TestNG runner

\- Data-driven tests using JSON test data and TestNG DataProvider

\- TestNG listeners with thread-safe ExtentReports and automatic screenshot capture on failure

\- Retry analyzer to re-run failed tests

\- Parallel execution configured in testng.xml

\- Maven profiles to run specific suites (Regression, Purchase, ErrorValidation, CucumberTests)

\- Browser and headless mode selected from the command line with -Dbrowser



\## Project Structure

&#x20;   SeleniumFrameworkDesign

&#x20;   |-- src/main/java    Page objects, abstract component, ExtentReports configuration

&#x20;   |-- src/test/java    Base test, listeners, retry analyzer, tests, step definitions, Cucumber runner, test data

&#x20;   |-- testSuites       TestNG suite files

&#x20;   |-- reports          Sample HTML report and failure screenshots

&#x20;   |-- pom.xml          Maven dependencies and profiles



\## Prerequisites

\- JDK 11 or higher

\- Apache Maven

\- Google Chrome



\## How to Run

Run the purchase tests:



&#x20;   mvn test -PPurchase



Run the error validation tests:



&#x20;   mvn test -PErrorValidation



Run the Cucumber BDD tests:



&#x20;   mvn test -PCucumberTests



Run the full regression suite:



&#x20;   mvn test -PRegression



Run in headless Chrome:



&#x20;   mvn test -PPurchase -Dbrowser=chromeheadless



\## Reports

After a run, the ExtentReports HTML report and any failure screenshots are saved in the reports folder.



\## What I Learned

\- Designing a maintainable automation framework with reusable page objects

\- Combining TestNG and Cucumber in one project

\- Data-driven testing, parallel execution and reporting

\- Using Maven profiles to run targeted test suites



\## Author

Manisai Godishala

GitHub: https://github.com/Manisai17

LinkedIn: https://linkedin.com/in/godishala-manisai

