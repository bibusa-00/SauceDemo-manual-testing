# SauceDemo-manual-testing
SkillMe QA Internship Week 1 - Test planning and manual testing of SauceDemo
# SauceDemo Manual Testing – SkillMe QA Internship

## Project Overview

This project was completed as part of Week 1 of the SkillMe Remote QA Internship. The purpose of the project was to practice test planning, manual test case execution, result documentation, and defect reporting using the SauceDemo demo e-commerce application.

**Application Under Test:** [SauceDemo](https://www.saucedemo.com/)

**Testing Type:** Manual Testing

**Project Focus:** Test Planning and Manual Test Execution

## Objectives

- Prepare a test plan defining the testing scope, objectives, approach, and environment.
- Design and execute test cases for the main application workflows.
- Verify positive, negative, and edge-case scenarios.
- Record actual results and compare them with expected results.
- Identify and document reproducible defects.
- Maintain clear test documentation and execution evidence.

## Testing Scope

The testing covered the following application areas:

- Login and authentication
- Product inventory and product display
- Shopping cart functionality
- Checkout process
- Form validation and error handling
- Selected interface and browser compatibility checks

Testing was performed manually using the SauceDemo demo application.

## Test Cases and Execution Results

The detailed test cases and execution results are maintained in Google Sheets for easier viewing and review.

**View Detailed Test Cases and Execution Results – Google Sheets**  
https://docs.google.com/spreadsheets/d/1kdcHUs46VDEOhwJH-dibvALo4BR3QTHuvAeTv6lknF0/edit?usp=sharing

The spreadsheet contains the documented test scenarios, execution steps, expected results, actual results, and test statuses.

## Test Execution Summary

The recorded execution results are summarized below.

| Metric             | Result |
| ------------------ | -----: |
| Total Test Cases   |     50 |
| Passed             |     49 |
| Failed             |      1 |
| Recorded Pass Rate |    98% |

The results cover login, inventory, shopping cart, and checkout functionality.

*Note: These figures reflect the currently documented results and should match the final test execution spreadsheet.*

## Defect Report

One defect was documented during testing.

**Defect ID:** BUG_001

**Title:** Incorrect Product Image Displayed

**Module:** Inventory / Product Display

**Test Account:** `problem_user`

**Severity:** Medium

**Priority:** Medium

**Status:** Open

**Description:** An incorrect product image was displayed in the inventory section when testing with the `problem_user` account.

**Expected Result:** Each product should display its corresponding image.

**Actual Result:** An incorrect image was displayed for a product.

**Reproduction:** Log in to SauceDemo using the `problem_user` account and inspect the product images on the inventory page.

The detailed reproduction steps and supporting evidence are documented in the bug report.

## Project Deliverables

The repository contains the following project documents:

- **Test Plan:** Defines the testing objectives, scope, strategy, environment, entry and exit criteria, risks, and deliverables.
- **Test Cases and Execution Results:** Detailed test cases and their execution statuses, available through the Google Sheets link above.
- **Test Case PDF:** Supplementary documentation of the test scenarios and recorded results.
- **Bug Report:** Documents the identified defect, reproduction steps, expected and actual results, and defect status.

## Skills Practiced

- Manual software testing
- Test planning
- Test case design
- Positive, negative, and edge-case testing
- Expected versus actual result verification
- Defect identification and reporting
- Test execution documentation
- Basic GitHub project documentation

## Conclusion

This project provided practical experience in planning and performing manual tests on a demo e-commerce application. It also involved documenting execution results, identifying a reproducible defect, and organizing testing deliverables for review.

---

**Project:** SauceDemo Manual Testing
**Program:** SkillMe Remote QA Internship – Week 1
**Testing Approach:** Manual Testing
