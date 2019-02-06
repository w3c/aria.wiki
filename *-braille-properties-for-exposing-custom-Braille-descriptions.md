## *-braille properties for exposing custom Braille descriptions

Initial ideas for Braille-specific descriptions.

### `aria-label-braille` property

Defines a string value that labels the current element in Braille.

The purpose of `aria-label-braille` is similar to that of `aria-label`. It provides the user with a recognizable name of the object in Braille. **TODO** The most common [accessibility API](#) mapping for a label is the XXX property.**END TODO**

There may be instances where the Braille version of the name of an element cannot be determined programmatically from the content of the element, and there are cases where using the value of aria-label for Braille is not the desired user experience. In this case, authors _MAY_ set the accessible name of the element using `aria-label-braille`. **TODO**As required by the [accessible name and description computation](#), user agents give precedence to `aria-labelledby-braille` over `aria-label-braille` when computing the accessible name property.**END TODO**

Characteristics:

Characteristic /  Value 
Related Concepts:  `aria-label`
Used in Roles: All elements of the base markup
Value: string **TODO**cf. questions**END TODO**

### `aria-roledescription-braille` property

Defines a human-readable, author-localized Braille description for the [role](#) of an [element]().

Some [assistive technologies](#), such as screen readers, present the role of an element as part of the user experience. Such assistive technologies typically localize the name of the role, and they may customize it as well. Users of these assistive technologies depend on the presentation of the role name, such as "region," "button," or "slider," for an understanding of the purpose of the element and, if it is a widget, how to interact with it.

The `aria-roledescription-braille` property gives authors the ability to override how assistive technologies localize and express the name of a role in Braille. Thus inappropriately using `aria-roledescription-braille` may inhibit users' ability to understand or interact with an element on Braille interfaces. Authors _SHOULD_ limit use of `aria-roledescription-braille` to clarifying the purpose of non-interactive container roles like [`group`](#group) or [`region`](#region), or to providing a _more specific_ description of a [`widget`](#widget) in a Braille context.

When using `aria-roledescription-braille`, authors _SHOULD_ also ensure that:

1.  The element to which `aria-roledescription-braille` is applied has a valid WAI-ARIA role or has an implicit WAI-ARIA role semantic.
2.  The value of `aria-roledescription-braille` is not empty or does not contain only whitespace characters.

User agents _MUST NOT_ expose the `aria-roledescription-braille` property if any of the following conditions exist:

1.  The element to which `aria-roledescription-braille` is applied does not have a valid WAI-ARIA role or does not have an implicit WAI-ARIA role semantic.
2.  The value of aria-roledescription-braille is empty or contains only whitespace characters.

[Assistive technologies](#) _SHOULD_ use the value of `aria-roledescription-braille` when presenting the role of an element in Braille, but _SHOULD NOT_ change other functionality based on the role of an element that has a value for `aria-roledescription-braille`. For example, an assistive technology that provides functions for navigating to the next `region` or [`button`](#) _SHOULD_ allow those functions to navigate to regions and buttons that have an `aria-roledescription-braille`.

The following example shows the use of `aria-roledescription-braille` to indicate that a button's description has a particular Braille contraction.

[Example 1](#example1-aria-roledescription-braille)

<button type\="button" aria-roledescription\="planet" aria-roledescription-braille\="pln" id\="jupiter" aria-label\="jupiter"\>
  <img alt\="" src\="images/jupiter.jpg"\>
</button\>

Characteristics:

Characteristic / Value

Used in Roles: All elements of the base markup

Value: string **TODO**cf. questions **END TODO**


### questions

immediate questions:

* resolve TODOs
* what should the value of the attribute be? (E.g., ascii braille, unicode braille)
* should there be a way of specifying the value's representation?
* should the value type be informed by the document encoding?

extended questions:

* aria-braille-* vs aria-*-braille
* aria-labelledby vs aria-label-braille
* what about aria-labelledby-braille? aria-describedby-braill?
