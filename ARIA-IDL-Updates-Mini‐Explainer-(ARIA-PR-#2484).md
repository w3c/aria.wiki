This is a mini-explainer for: https://github.com/w3c/aria/pull/2484.

# Purpose of Web IDL

Web Interface Definition Language (IDL), its purpose and ARIA's Web IDL is thoroughly documented here: https://github.com/w3c/aria/blob/main/documentation/aria-idl.md.

Essentially, WebIDL (IDL for short) defines the interfaces and APIs implemented in browsers including attributes. Attributes have two aspects that represent the same thing:
- The **content attribute** which is found in HTML markup, e.g., `<button aria-current>`
- The **IDL attribute** which is manipulated via JavaScript and offers type coercion/validation, e.g., `buttonElement.ariaCurrent`

To keep both facets of an attribute in sync, IDL attributes can mirror their content attribute which is called [reflection](https://html.spec.whatwg.org/#using-reflect-in-specifications):

> [Reflection](https://html.spec.whatwg.org/#reflect) is primarily about improving web developer ergonomics by giving them typed access to content attributes through [reflected IDL attributes](https://html.spec.whatwg.org/#reflected-idl-attribute). The ultimate source of truth, which the web platform builds upon, is the content attributes themselves.

Content attributes are simply strings set in the HTML markup, or using the `setAttribute()` DOM API; on the other hand, IDL attributes use JavaScript dot notation because they are properties of JavaScript DOM objects. Also, the value of a content attribute can differ from its IDL attribute, e.g.,:

```html
// example HTML file

<input id="my-input" type="foo">
...
<script>
var input = document.getElementById("my-input");

console.log(input.getAttribute("type"))  // "foo", content attribute value
console.log(input.type)                  // "text", IDL attribute value (and invalid value default)
</script>
```

This example demonstrates one of the primary advantages of IDL attributes, which is attribute validation. In this case, when the `type` attribute is invalid, the browser falls back to a value of `text`; the value `text` is also used when the `type` attribute is missing.

# Improving ARIA IDL

Each ARIA IDL attribute reflects as one of the following three types:
- **Nullable `FrozenArray<Element>?`** - E.g., `ariaActiveDescendantElement`
- **Nullable `Element?`** - E.g., `ariaLabelledByElements`, `ariaDescribedByElements`
- **Nullable `DOMString?`** - E.g., `ariaCurrent`, `ariaChecked`, `ariaHidden`, `ariaLabel`, `ariaPressed`, `ariaSort`

ARIA IDL attributes that reflect as `FrozenArray<Element>?` and `Element?` behave without issue in IDL. However, taking a closer look at ARIA IDL attributes that currently reflect as `DOMString?`: this means that the IDL attribute reflects either a null value (a content attribute's absence), or the string value of the corresponding content attribute. This is OK for attributes such as `aria-label` where the IDL attribute simply string-reflects (e.g., `<button aria-label="my accessible button">`). 

However, a large set of ARIA content attributes have a predefined set of values that correspond to unique states. For example, `aria-checked` supports `true`, `false`, `mixed`. These types of ARIA attributes also currently string-reflect in IDL, e.g.,:

```html
// example HTML file

<button id="my-button" aria-pressed="blah">
...
<script>
var button = document.getElementById("my-button");

console.log(button.getAttribute("aria-pressed"))  // "blah", content attribute value
console.log(button.ariaPressed)                   // "blah", IDL attribute value
</script>
```

Contrast the current JavaScript experience of the `type` attribute (for `<input>` elements) with the `ariaPressed` attribute. Notably, browsers aren't currently doing any validation of ARIA IDL `DOMString?` attributes, unlike the HTML `type` attribute. This is because many ARIA content attributes, that should behave like the `type` attribute, aren't formally defined as [enumerated](https://html.spec.whatwg.org/#keywords-and-enumerated-attributes), with predefined, browser-enforced keywords, states and missing/invalid value defaults. 

Conversely, the HTML spec defines attributes like [`type`](https://html.spec.whatwg.org/#attr-input-type) as [enumerated](https://html.spec.whatwg.org/#keywords-and-enumerated-attributes), and enumerated attributes have keywords, state and missing/invalid value defaults. Enumerated attributes have several benefits:
- Validation and error handling
- Feature detection
- Type safety 
- Easier authoring and predictability
- Spec alignment and interoperability
- Support accessibility - Invalid string assignments map to a defined fallback, preventing AT from receiving junk values.
- More exhaustive testing via WPT

For these reasons, any ARIA attributes like `type` (for `<input>`) should be migrated to enumerated. The following ARIA attributes meet this criteria:
* aria-atomic
* aria-autocomplete
* aria-busy
* aria-checked
* aria-current
* aria-disabled
* aria-expanded
* aria-haspopup
* aria-hidden
* aria-invalid
* aria-live
* aria-modal
* aria-multiline
* aria-multiselectable
* aria-orientation
* aria-pressed
* aria-readonly
* aria-required
* aria-selected
* aria-sort

# Enumerated ARIA Attribute Definitions

Here's a table for all the updated attributes, with keyboard, states, and missing/invalid defaults:

# FAQs

## How is the empty string being treated for enumerated ARIA attributes?

TBD.

## How is the "undefined" string being treated for enumerated ARIA attributes?

TBD.

## Which attributes support this in ARIA spec, and how does this differ from `undefined` the value?

TBD.

## Some attributes appear to have different missing and invalid value defaults. Why?

TBD.


## What is the purpose of a "canonical keyword"?

TBD.

## What about ARIA content attributes that are numeric? Is the ARIA spec making changes to such attributes, and how should they reflect?

TBD.