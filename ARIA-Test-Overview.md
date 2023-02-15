# Kinds of ARIA tests

## Validator Tests

Validator tests are written for "author must" statements. An "author" must statement is testable if an HTML validator (such as [AXE](https://www.deque.com/axe/) or [validator.nu](https://validator.nu/) can test whether a given piece of HTML is conforming to the specification. Not all "author must" statements are testable. For example, the following statement is testable:

  | In order for elements with a role of img to be perceivable, authors MUST provide a label using the aria-label or aria-labelledby attribute.

But the following statement is not testable, because managing focus is dynamic and cannot be done by an html validator:

  | Authors MUST manage focus on the following container roles...

The validator tests belong in the [validator-test directory](https://github.com/w3c/aria/tree/main/validator-tests). When adding or updating a test, also supply the test results required in the [README](https://github.com/w3c/aria/tree/main/validator-tests/README.md).

## WPT Tests

WPT tests are written for "User Agent Must" statements. At the moment, WPT tests can only test the [Accessibility API](https://w3c.github.io/core-aam/#intro_aapi) exposed by the user agent (aka, the browser).

## CORE-AAM Tests

## HTML-AAM Tests

## AccName Tests

