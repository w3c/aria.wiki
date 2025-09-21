This is a mini-explainer for: https://github.com/w3c/aria/pull/2484.

# Purpose of Web IDL

Web Interface Definition Language (IDL), its purpose and ARIA's Web IDL is thoroughly documented here: https://github.com/w3c/aria/blob/main/documentation/aria-idl.md.

Essentially, IDL defines the interfaces and APIs implemented in browsers which includes attributes. ARIA (and HTML) attributes have two aspects that represent the same thing:
- The **content attribute** which is found in HTML markup, e.g., `<button aria-current>`
- The **IDL attribute** which is manipulated via JavaScript and offers type coercion/validation, e.g., `buttonElement.ariaCurrent`

To keep both facets of an attribute in sync, IDL attributes can mirror their content attribute which is called [reflection](https://html.spec.whatwg.org/#using-reflect-in-specifications):

> [Reflection](https://html.spec.whatwg.org/#reflect) is primarily about improving web developer ergonomics by giving them typed access to content attributes through [reflected IDL attributes](https://html.spec.whatwg.org/#reflected-idl-attribute). The ultimate source of truth, which the web platform builds upon, is the content attributes themselves.

Note that content attributes are simply strings set in the HTML markup or using the `setAttribute()` DOM API; on the other hand, IDL attributes use JavaScript dot notation because they are properties of JavaScript DOM objects. Also, the value of a content attribute can differ from its IDL attribute, e.g.,:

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