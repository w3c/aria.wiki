# Kinds of ARIA tests

## Validator Tests

Validator tests are written for "author MUST" statements. An "author MUST" statement is testable if an HTML validator (such as [AXE](https://www.deque.com/axe/) or [validator.nu](https://validator.nu/) can test whether a given piece of HTML conforms to the specification. Not all "author must" statements are testable. For example, the following statement is testable:

> In order for elements with a role of img to be perceivable, authors MUST provide a label using the aria-label or aria-labelledby attribute.

But the following statement is not testable, because managing focus is dynamic and cannot be done by an html validator:

> Authors MUST manage focus on the following container roles...

The validator tests belong in the [validator-test directory](https://github.com/w3c/aria/tree/main/validator-tests). When adding or updating a test, also supply the test results required in the [README](https://github.com/w3c/aria/tree/main/validator-tests/README.md).

## WPT Tests

WPT tests are written for "user agent MUST" statements. At the moment, WPT tests can only test the [Accessibility API](https://w3c.github.io/core-aam/#intro_aapi) exposed by the user agent (aka, the browser). Therefore, any test of a "user agent MUST" statement is also a test of the mappings in CORE-AAM.

The tests are located in [WPT's core-aam folder](https://github.com/web-platform-tests/wpt/tree/master/core-aam). They are "manual" tests in that you have to use a tool outside of the web browser and WPT test suite to inspect the accessibility API.

There are some "user agent MUST" statements we do not have the tooling to test, just like the "author MUST" statements that do not apply simply to a plain HTML document.

## CORE-AAM Tests

The tests are located in [WPT's core-aam folder](https://github.com/web-platform-tests/wpt/tree/master/core-aam). They are "manual" tests in that you have to use a tool outside of the web browser and WPT test suite to inspect the accessibility API.

## HTML-AAM Tests

We do not yet have tests for HTML-AAM.

## AccName Tests

Better AccName tests are being investigated in this issue: https://github.com/w3c/accname/issues/174