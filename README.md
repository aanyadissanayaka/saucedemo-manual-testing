# SauceDemo – Manual Testing Project

## Project Overview

This project demonstrates manual software testing of [SauceDemo](https://www.saucedemo.com/), a practice e-commerce web application. The objective is to verify application behavior through positive and negative test scenarios, identify functional and visual defects, and document test results and supporting evidence.

## Test Scope

- Login and input validation
- Product inventory, sorting and product details
- Shopping cart operations
- Navigation
- Checkout validation and order completion
- Visual consistency and product pricing

## Test Environment

| Item | Details |
| --- | --- |
| Operating system | Windows 11 |
| Browser | Google Chrome |
| Testing approach | Manual functional, negative and visual testing |
| Test accounts | `standard_user`, `problem_user`, `error_user`, `visual_user` |
| Documentation tools | Microsoft Word and Excel |

## Test Execution Results

| Metric | Result |
| --- | ---: |
| Total test cases | 28 |
| Executed | 28 |
| Passed | 14 |
| Failed | 14 |
| Execution rate | 100% |
| Pass rate | 50% |
| Fail rate | 50% |

## Defect Summary

| Severity | New | Needs Review | Total |
| --- | ---: | ---: | ---: |
| High | 4 | 1 | 5 |
| Medium | 5 | 1 | 6 |
| Low | 1 | 0 | 1 |
| Total | 10 | 2 | 12 |

Key findings include sorting failures, incorrect product information, cart and checkout issues, order completion failures and inconsistent pricing. Two observations require clarification of expected validation requirements.

## Project Structure

```text
SauceDemo-Manual-Testing/
├── 01-Test-Documentation/
├── 02-Bug-Reports/
├── 03-Test-Results/
├── 04-Screenshots/
└── README.md
```

- [Test Documentation](./01-Test-Documentation/): Test plan and test cases.
- [Bug Reports](./02-Bug-Reports/): Defect descriptions, reproduction steps, expected and actual results, severity, priority and evidence.
- [Test Results](./03-Test-Results/): Test summary report and execution results.
- [Screenshots](./04-Screenshots/): Supporting test evidence.

## Conclusion

All 28 recorded test cases were executed. The findings highlight issues across inventory, navigation, cart and checkout workflows. SauceDemo includes intentionally problematic test accounts, so these results should be interpreted in the context of a practice application. Testing was limited to the documented manual scenarios and environment; cross-browser, performance, security and accessibility testing were not established by this project.

Recommended next steps include clarifying outstanding requirements, completing defect traceability, and performing retesting and regression testing after fixes.

## Evidence and traceability notes

BUG-008 was reproduced during a subsequent manual check. The after-click screenshot and separate Last Name observation are included in `04-Screenshots`; no before-click screenshot is available. TC-011 remains unlinked pending confirmation. Recorded execution totals are unchanged.
