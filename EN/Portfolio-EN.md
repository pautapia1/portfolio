# QA Automation Practical Case
## Coupon Management and Regression Testing Strategy

**Paula Tapia | Senior QA Automation**

Java · Maven · Karate · Jenkins · REST API · Git · Jira/Xray · CI/CD · Claude AI

---

## 1. Project Overview

This practical case presents a QA strategy for validating coupon management and promotional code functionality in an e-commerce application.

The objective is to demonstrate an end-to-end software quality approach, covering functional analysis, test design, test automation, regression testing, impact analysis, continuous integration, and test result management.

The approach combines functional testing, API testing, regression testing, risk analysis, and AI-assisted test automation.

### Objectives

- Validate business rules related to promotional coupons.
- Identify positive, negative, and boundary test scenarios.
- Design and automate API tests using Karate.
- Define a risk-based regression testing strategy.
- Integrate automated test execution into Jenkins.
- Manage test results and defects through Jira/Xray.
- Use Claude AI to support test design and automated test generation.

---

## 2. Functional Analysis

### Feature: Apply a promotional coupon

The application allows customers to apply promotional codes to their shopping carts, provided that specific business conditions are met.

**Business rules:**

| Rule | Description |
|---|---|
| Valid code | The coupon must exist and be active. |
| Validity period | The current date must be within the coupon's validity period. |
| Minimum purchase | The cart total must meet the required minimum amount. |
| Usage limit | The coupon must not have exceeded its maximum usage limit. |
| Compatibility | The coupon must be compatible with the products in the cart. |
| User eligibility | The customer must meet the coupon eligibility requirements. |
| Discount application | The discount must be calculated correctly. |

### Identified risks

- Expired coupons being accepted.
- Incorrect discount calculations.
- Simultaneous application of incompatible promotions.
- Concurrency issues when multiple customers use the same coupon.
- Date, time zone, or usage limit inconsistencies.
- Differences between the cart total and the final order amount.

---

## 3. Test Design

Test design is based on functional testing techniques, risk analysis, and acceptance criteria.

### Testing techniques

- Equivalence Partitioning.
- Boundary Value Analysis.
- Decision Tables.
- Business Rule Testing.
- Pairwise Testing.
- Positive and Negative Testing.

### Test scenario examples

| ID | Scenario | Expected Result |
|---|---|---|
| TC-001 | Apply a valid coupon | Coupon successfully applied. |
| TC-002 | Apply a non-existing coupon | Error message returned. |
| TC-003 | Apply an expired coupon | Application rejected. |
| TC-004 | Cart total below minimum amount | Application rejected. |
| TC-005 | Coupon has reached its usage limit | Application rejected. |
| TC-006 | Apply an incompatible coupon | Application rejected. |
| TC-007 | Apply a valid coupon at the purchase threshold | Discount calculated correctly. |
| TC-008 | Reuse a single-use coupon | Second application rejected. |

### Acceptance criteria example

**User Story**

As a customer, I want to apply a promotional code to my shopping cart so that I can receive a discount on my purchase.

**Acceptance criteria:**

1. The system must verify that the coupon exists.
2. The coupon must be within its validity period.
3. The cart total must meet the minimum purchase requirement.
4. The discount must be calculated according to the configured business rules.
5. The system must clearly explain why a coupon cannot be applied.

---

## 4. Test Automation with Karate

### Objective

Automate functional validations of the coupon API using Karate, Java, and Maven.

Test automation makes it possible to execute scenarios independently, reuse test data, and validate both HTTP responses and business rules.

### Automated test scenario example

```gherkin
Feature: Coupon API - Apply coupon

  Background:
    * url baseUrl
    * def couponCode = 'SUMMER2026'

  @coupon @smoke
  Scenario: Apply a valid coupon
    Given path 'coupons', couponCode, 'apply'
    And request
      """
      {
        "cartId": "CART-001",
        "userId": "USER-001"
      }
      """
    When method post
    Then status 200
    And match response.applied == true
    And match response.discount == '#number'
    And match response.finalAmount == '#number'
```

*Illustrative example: endpoint, data, and response contract must be adapted to the actual API implementation.*

### Best practices

- Separate configuration, test data, and scenarios.
- Reuse common functions and components.
- Validate HTTP status codes and JSON structures.
- Use tags to organize test execution.
- Keep scenarios independent.
- Manage test data and environments.
- Maintain execution evidence and reports.

### Suggested project structure

```text
src
 └── test
     ├── java
     │   └── examples
     │       └── CouponRunner.java
     └── resources
         ├── features
         │   └── coupons
         │       ├── apply-coupon.feature
         │       ├── invalid-coupon.feature
         │       └── coupon-expiration.feature
         ├── data
         │   └── coupons.json
         └── karate-config.js

pom.xml
Jenkinsfile
```

---

## 5. AI-Assisted Test Generation with Claude AI

Artificial intelligence can be incorporated into the QA process as a supporting tool for requirements analysis, test scenario design, and automated script generation.

In this approach, Claude and Claude Code are used to transform functional requirements into concrete test proposals, while technical review and validation remain the responsibility of the QA professional.

### Workflow

```mermaid
flowchart TD
    A[User Story and Acceptance Criteria] --> B[Analysis with Claude]
    B --> C[Test Scenario Identification]
    C --> D[Test Case Generation]
    D --> E[Karate Script Generation]
    E --> F[QA Technical Review]
    F --> G[Automated Execution]
    G --> H[Results Analysis]
    H --> I[Coverage and Documentation Update]
```

### Practical example: generating a specific test

**Input provided to Claude**

User Story:

As a customer, I want to apply a promotional coupon to my shopping cart to receive a discount.

Acceptance criteria:

- The coupon must exist and be active.
- The cart must meet the minimum purchase amount.
- The discount must be calculated correctly.
- If the coupon has expired, the API must reject the request.

**Test generation prompt**

```text
Act as a Senior QA Automation Specialist.

Analyze the user story and acceptance criteria.

I need you to generate one specific test case:

Test: Reject the application of an expired coupon.

Generate the following:

1. Test ID and title.
2. Test objective.
3. Preconditions.
4. Test data.
5. Execution steps.
6. Expected result.
7. API validations.
8. Automated test script using Karate.

Technical requirements:
- Use native Karate syntax.
- Do not use Selenium.
- Validate HTTP status and JSON response.
- Keep the scenario independent.
- Do not invent fields or API contracts that have not been defined.
- If information is missing, specify what needs to be confirmed.

The output must be clear, reusable, and suitable for test automation.
```

### Expected output: generated test case

| Field | Definition |
|---|---|
| ID | TC-003 |
| Title | Reject the application of an expired coupon |
| Objective | Validate coupon expiration rules. |
| Precondition | A coupon exists with an expiration date in the past. |
| Test data | Code: EXPIRED2026 |
| Action | Send a request to apply the coupon. |
| Expected result | The API rejects the application and reports that the coupon has expired. |

### Example of a generated Karate script

```gherkin
Feature: Coupon API - Expired coupon

  Background:
    * url baseUrl

  @coupon @negative @regression
  Scenario: Reject an expired coupon
    Given path 'coupons', 'EXPIRED2026', 'apply'
    And request
      """
      {
        "cartId": "CART-001",
        "userId": "USER-001"
      }
      """
    When method post
    Then status 400
    And match response.applied == false
    And match response.message contains 'expired'
```

*Illustrative generated code. HTTP status codes and field names must be adapted to the actual API contract.*

### Human review and validation

AI-generated tests must not be added to the test repository without technical review.

Before integrating a test, the QA professional should:

- Verify that the scenario matches the acceptance criteria.
- Confirm that test data and API contracts are correct.
- Review assertions and expected results.
- Ensure that the scenario has no dependencies on other tests.
- Execute the test and validate its behavior.
- Check that it adds meaningful coverage without duplicating existing scenarios.

### Potential Claude Code applications

- Analyze user stories and acceptance criteria.
- Suggest positive, negative, and boundary scenarios.
- Generate Karate scripts from approved test cases.
- Review existing scripts and identify potential gaps.
- Detect duplicate test scenarios.
- Suggest test coverage improvements.
- Analyze execution errors and application logs.
- Support automated test documentation.

---

## 6. Regression Testing Strategy

The regression strategy is defined according to the scope of the change, affected components, and functional risk.

### Execution types

| Type | Objective | Scope |
|---|---|---|
| Smoke | Validate critical functionality. | Essential tests. |
| Targeted | Validate affected components. | Tests selected through impact analysis. |
| Full Regression | Validate overall application behavior. | Complete regression suite. |

### Retesting vs. Regression Testing

**Retesting**

Verifies that a specific defect has been successfully fixed.

**Regression Testing**

Verifies that code changes have not negatively affected existing functionality.

### Regression test selection example

| Change | Recommended tests |
|---|---|
| Discount calculation update | Discount calculation, boundaries, and cart validation. |
| Coupon validity update | Active and expired coupons. |
| Usage limit update | Maximum usage and concurrency. |
| API modification | Contract validation, business rules, and integration regression. |

Test selection should be based on impact analysis and the relationship between modified components and existing test scenarios.

---

## 7. Code Change Impact Analysis

Impact analysis helps identify which tests should be executed when a specific part of the application changes.

### Example

Modified component:

```text
CouponValidationService.java
```

Potentially affected components:

```text
Coupon API
    |
    ├── CouponValidationService
    ├── Cart Service
    ├── Promotion Service
    └── Order Service
```

### Related test scenarios

- Active coupon validation.
- Expired coupon validation.
- Minimum purchase requirement.
- Maximum usage limits.
- Promotion compatibility.
- Discount calculation.
- Cart total update.
- Order persistence.

### Objective

Avoid unnecessary test executions without compromising coverage of affected functionality.

Impact analysis can be supported by:

- Pull Requests and code differences.
- Component dependencies.
- Karate tags.
- Traceability between requirements and test cases.
- Defect history.
- Previous execution results.

---

## 8. CI/CD Integration with Jenkins

Automated testing is integrated into Jenkins to enable controlled and repeatable test execution.

### Execution workflow

```mermaid
flowchart TD
    A[Git / Bitbucket] --> B[Jenkins]
    B --> C[Checkout]
    C --> D[Maven]
    D --> E[Karate Tests]
    E --> F[Generate Reports]
    F --> G[Analyze Results]
    G --> H[Jira / Xray]
```

### Jenkinsfile example

```groovy
pipeline {
    agent any

    parameters {
        choice(
            name: 'TEST_SCOPE',
            choices: ['SMOKE', 'TARGETED', 'FULL'],
            description: 'Test execution scope'
        )
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Compile') {
            steps {
                sh 'mvn clean compile'
            }
        }

        stage('Execute Tests') {
            steps {
                script {
                    def testTag = ''

                    if (params.TEST_SCOPE == 'SMOKE') {
                        testTag = '@smoke'
                    } else if (params.TEST_SCOPE == 'TARGETED') {
                        testTag = '@coupon'
                    } else {
                        testTag = '@regression'
                    }

                    sh """
                        mvn test \
                        -Dkarate.options="--tags ${testTag}"
                    """
                }
            }
        }
    }

    post {
        always {
            archiveArtifacts(
                artifacts: 'target/karate-reports/**',
                allowEmptyArchive: true
            )

            junit(
                testResults: '**/surefire-reports/*.xml',
                allowEmptyResults: true
            )
        }
    }
}
```

*Illustrative example for a Linux Jenkins agent. Windows agents require adapting `sh` commands to `bat` or PowerShell. Tags and report paths must match the actual project configuration.*

### Quality Gates

- Successful execution of critical scenarios.
- No blocking errors.
- Test report availability.
- Identification of failed scenarios.
- Defect tracking.
- Result verification before promoting a release.

---

## 9. Jira/Xray Integration and Test Result Management

Jira/Xray integration provides traceability between requirements, test cases, and automated test executions.

### Integration workflow

```mermaid
flowchart TD
    A[Jenkins] --> B[Karate Execution]
    B --> C[cucumber.json]
    C --> D[info.json]
    D --> E[Xray API]
    E --> F[Test Execution]
    F --> G[Test Plan / Test Cases]
    G --> H[Results and Traceability]
```

### Managed information

| Element | Purpose |
|---|---|
| Test Plan | Group and organize planned tests. |
| Test Case | Identify individual test cases. |
| Test Execution | Record an automated test execution. |
| Cucumber Report | Provide scenario execution results. |
| info.json | Include additional execution information. |
| Defect | Record and track identified issues. |

### Integration information example

`info.json`

```json
{
  "fields": {
    "project": {
      "key": "QA"
    },
    "summary": "Automated Coupon Regression",
    "description": "Execution triggered by Jenkins",
    "labels": [
      "automation",
      "karate",
      "regression"
    ]
  },
  "xrayFields": {
    "testPlanKey": "QA-100",
    "testEnvironments": [
      "QA"
    ]
  }
}
```

Automated test cases can be associated through Test Case identifiers included in tags or integration configuration, depending on the mechanism used by the project.

### Test report analysis

After each execution, the following information is reviewed:

- Passed and failed scenarios.
- Assertion errors.
- Infrastructure or availability errors.
- Test data failures.
- Differences compared with previous executions.
- Impact on functional coverage.

### Defect reporting and tracking

When a failure is detected, the QA professional should analyze the available evidence before creating a defect.

Recommended information:

| Field | Description |
|---|---|
| Summary | Brief description of the issue. |
| Environment | Environment where the issue occurred. |
| Test Case | Related test case. |
| Steps | Steps to reproduce the issue. |
| Expected Result | Expected behavior. |
| Actual Result | Observed behavior. |
| Evidence | Logs, API response, and reports. |
| Severity / Priority | Classification of the impact. |

The objective is to facilitate issue reproduction, root cause analysis, and traceability between defects and automated tests.

---

## 10. Additional Quality Considerations

Beyond functional validation, other important quality aspects are considered.

### Concurrency

Validate system behavior when multiple users attempt to use a coupon with a limited number of available uses.

### Security

Verify that users cannot apply coupons for which they are not authorized.

### Dates and Time Zones

Validate start and expiration dates, including time boundaries and time zone differences.

### Performance

Use Gatling to evaluate response times and application behavior under load.

### Maintainability

Keep test scenarios independent, reusable, and well organized to facilitate future maintenance.

---

## 11. Conclusion

This practical case demonstrates an end-to-end QA Automation approach combining functional analysis, test design, API automation, regression testing, impact analysis, and continuous integration.

Integrating Claude AI into the QA workflow helps accelerate test design and generation, improve coverage analysis, and support automated script reviews.

Software quality is not only about automating test scenarios. It also requires designing meaningful tests, validating results, analyzing risks, and maintaining effective traceability throughout the software development lifecycle.

**Technologies and tools:** Java · Maven · Karate · Jenkins · REST API · Git · Bitbucket · Jira/Xray · Gatling · Claude AI · CI/CD.