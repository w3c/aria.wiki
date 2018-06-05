## Things for which new roles are NOT required

### No parity needed because not mapped
* base
* br
* col
* data
* head
* html
* input (type=hidden)
* link
* map (when used as an imagemap)
* meta
* noscript
* param
* picture
* script
* source
* style
* template
* title
* track

### Already have parity
* a (represents a hyperlink): link
* a (represents a hyperlink and parent is a menu): menuitem
* area (represents a hyperlink): link
* article: article
* button: button
* datalist (represents pre-defined options for input element): listbox
* dd: definition
* dialog: dialog
* figure: figure
* form (with accessible name): form
* h1, h2, h3, h4, h5, h6: heading (level mapped using aria-level mapping)
* hr: separator
* img: img
* img (empty alt value): none (A.K.A. presentation)
* input (type=button): button
* input (type=button, parent is menu): menuitem
* input (type=checkbox): checkbox
* input (type=checkbox, parent is menu): menuitemcheckbox
* input (type=image): button
* input (type=image, parent is menu): menuitem
* input (type=number): spinbutton
* input (type=radio): radio
* input (type=radio, parent is menu) : menuitemradio
* input (type=range): slider
* input (type=reset): button
* input (type=submit): button
* input (type=search, no suggestions source element): searchbox
* keygen: listbox
* li (parent is ol or ul): listitem
* main: main
* math: math
* menu (type=context): menu
* menuitem (type=checkbox): menuitemcheckbox
* menuitem (type=command): menuitem
* menuitem (type=radio): menuitemradio
* nav: navigation
* optgroup: group
* option (in a list of options or represents a suggestion in a datalist): option
* progress: progressbar
* section (with accessible name): region
* select (with multiple attribute or size > 1): listbox
* table: table
* tbody: rowgroup
* td (in table that is not a grid): cell
* td (in table that is a grid): gridcell
* textarea: textbox, with mapping for aria-multiline=true
* th (is a column header): columnheader
* th (is a row header): rowheader
* th (not a header, table is not a grid): cell
* th (not a header, table is a grid): gridcell

### Semantics will be exposed via new attribute
* input (type=email, no suggestions source element): textbox
* input (type=email,search,telephone,text,url, suggestion source element): combobox
* input (type=telephone, no suggestions source element): textbox
* input (type=text, no suggestions source element): textbox
* input (type=url, no suggestions source element): textbox
* ol: list
* ul: list
* thead: rowgroup
* tfoot: rowgroup

### Other
* area (no href) - map to img and update HTML-AAM
* body  - no parity will be attempted (don't see a value in creating a root-type role)
* colgroup - investigate if it really should be mapped at all in HTML-AAM (Melanie will investigate; user agents are not exposing it for MSAA)
* dt: no new role, but if in definition list role will support aria-posinset and aria-setsize
* map (when not used as an image map) - not mapped, file bug against HTML-AAM
* select (no multiple attribute, size <= 1): combobox - change HTML-AAM mapping to listbox with aria-expanded set to false (needs to be added to listbox) and add aria-valuetext as a supported property of listbox
* wbr - tentatively not mapped, check with HTML-AAM and Apple about why it's mapped

## Things which require a new role

### Generic role
Two new "generic" roles will be created: block and inline. Once they are created, the following elements will be mapped to them:

* a (no href) - inline
* abbr - inline with TBD attribute
* b - inline with TBD attribute (when exposed)
* bdi - inline with TBD attribute (when exposed)
* bdo - inline with TBD attribute (when exposed)
* dfn - inline with TBD attribute (currently it is mapped to term)
* div - block
* em - inline with TBD attribute (when exposed)
* footer not scoped to body element - generic block
* header not scoped to body element - generic block
* form (without accessible name) - generic block
* i - inline with TBD attribute (when exposed)
* kbd - inline with TBD attribute (when exposed)
* mark - inline with TBD attribute
* pre - block with TBD attribute
* q - inline with TBD attribute
* s - inline with TBD attribute (when exposed)
* samp - inline with TBD attribute (when exposed)
* section (without accessible name) - block
* small - inline with TBD attribute (when exposed)
* span - inline (when exposed)
* strong - inline with TBD attribute (when exposed)
* u - inline with TBD attribute (when exposed)
* var - inline with TBD attribute (when exposed)

### Specific role

#### In Progress
* blockquote:
  * ARIA: https://github.com/w3c/aria/commit/907b62d
  * Core AAM: https://github.com/w3c/core-aam/commit/66af571
  * Authoring Practices: TODO (https://github.com/w3c/aria-practices/issues/700)
  * WPT: https://github.com/web-platform-tests/wpt/commit/e276a8b
  * Implementations:
    * WebKit: https://trac.webkit.org/changeset/232508
    * Gecko: https://bugzilla.mozilla.org/show_bug.cgi?id=1466822 (has patch)
    * Blink: https://bugs.chromium.org/p/chromium/issues/detail?id=849650
    * Edge: https://developer.microsoft.com/en-us/microsoft-edge/platform/issues/17770207/
  * Results: https://w3c.github.io/test-results/core-aam-1.2/all.html
* caption + figcaption
  * ARIA: https://github.com/w3c/aria/commit/907b62d
  * Core AAM: https://github.com/w3c/core-aam/commit/66af571
  * Authoring Practices: TODO (https://github.com/w3c/aria-practices/issues/700)
  * WPT: https://github.com/web-platform-tests/wpt/commit/e276a8b
  * Implementations:
    * WebKit: https://trac.webkit.org/changeset/232508
    * Gecko: https://bugzilla.mozilla.org/show_bug.cgi?id=1466822 (has patch)
    * Blink: https://bugs.chromium.org/p/chromium/issues/detail?id=849650
    * Edge: https://developer.microsoft.com/en-us/microsoft-edge/platform/issues/17770207/
  * Results: https://w3c.github.io/test-results/core-aam-1.2/all.html
* p
  * ARIA: https://github.com/w3c/aria/commit/907b62d
  * Core AAM: https://github.com/w3c/core-aam/commit/66af571
  * Authoring Practices: TODO (https://github.com/w3c/aria-practices/issues/700)
  * WPT: https://github.com/web-platform-tests/wpt/commit/e276a8b
  * Implementations:
    * WebKit: https://trac.webkit.org/changeset/232508
    * Gecko: https://bugzilla.mozilla.org/show_bug.cgi?id=1466822 (has patch)
    * Blink: https://bugs.chromium.org/p/chromium/issues/detail?id=849650
    * Edge: https://developer.microsoft.com/en-us/microsoft-edge/platform/issues/17770207/
  * Results: https://w3c.github.io/test-results/core-aam-1.2/all.html

#### TODO

* address
* audio
* cite
* code
* del
* dl
* fieldset
* iframe
* ins
* label
* legend (caption role will be expanded when fieldset is added to ARIA)
* meter
* sub (remember/consider discussion about attribute -> role at API level)
* sup (remember/consider discussion about attribute -> role at API level)
* time
* video

## Things for which we do not yet have consensus

* canvas
* details
* embed
* input (type=color)
* input (type=date)
* input (type=datetime-local)
* input (type=file)
* input (type=month)
* input (type=password)
* input (type=time)
* input (type=week)
* object
* rp (also check with i18n)
* rt (also check with i18n)
* ruby (also check with i18n)
* summary
