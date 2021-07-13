# Authors MUST / MUST NOT

## Both
### 5.2.1 Abstract Roles
Content authors MUST NOT use abstract roles because they are not implemented in the API binding.
### 5.2.2 Required States and Properties
Content authors MUST provide a non-empty value for required states and properties. Content authors MUST NOT use the value undefined for required states and properties, unless undefined is an explicitly-supported value of that state or property.
### 5.3.5/6 Required Owned Elements 
When a widget is missing required owned elements due to script execution or loading, authors MUST mark a containing element with aria-busy equal to true.
### 5.2.7 Required Context Role
The required context role defines the owning container where this role is allowed. If a role has a required context, authors MUST ensure that an element with the role is contained inside (or owned by) an element with the required context role.
### 5.3.1 Abstract Roles
Abstract roles are used for the ontology. Authors MUST NOT use abstract roles in content.
### 5.4 Definition of Roles
Abstract roles are used for the ontology. Authors MUST NOT use abstract roles in content.
### application role
authors MUST use one of the following techniques to ensure all non-decorative static text or image content inside an application is accessible:
### cell role
Authors MUST ensure elements with role cell are contained in, or owned by, an element with the role row.
### columnheader role
Authors MUST ensure elements with role columnheader are contained in, or owned by, an element with the role row.
### combobox role
* authors MUST set aria-autocomplete on the combobox element to the value that corresponds to the provided behavior.
* Authors MUST set aria-expanded to true on an element with role combobox when it is expanded and false when it is collapsed.
* Authors MUST set aria-controls on a combobox element to a value that refers to the combobox popup element.
* If the combobox popup element has a role other than listbox, authors MUST specify a value for aria-haspopup that corresponds to the role of its popup.
### grid role
Authors MUST ensure elements with role gridcell, columnheader, or rowheader are owned by elements with role row, which are in turn owned by an element with role rowgroup, or grid.
### gridcell role
Authors MUST ensure elements with role gridcell are contained in, or owned by, an element with the role row.
### listitem role
Authors MUST ensure elements whose role is listitem are contained in, or owned by, an element whose role is list.
### region role
Authors MUST give each element with role region a brief label that describes the purpose of the content in the region
### row role
Authors MUST ensure elements with role row are contained in, or owned by, an element with the role table, grid, rowgroup, or treegrid.
### rowgroup role
Authors MUST ensure elements with role rowgroup are contained in, or owned by, an element with the role grid, table, or treegrid.(treegrid only in 1.2)
### rowheader role
Authors MUST ensure elements with role rowheader are contained in, or owned by, an element with the role row. (grid in 1.1 but seems bogus)
### scrollbar role
Authors MUST set the aria-controls attribute on the scrollbar element to reference the scrollable area it controls.
### separator role
If the separator is focusable, authors MUST set the value of aria-valuenow to a number reflecting the current position of the separator and update that value when it changes.
### tab role
Authors MUST ensure elements with role tab are contained in, or owned by, an element with the role tablist.
### toolbar role
 Authors MUST supply a label on each toolbar when the application contains more than one toolbar.
### treeitem role
Authors MUST ensure elements with role treeitem are contained in, or owned by, an element with the role group or tree.
### aria-activedescendent
Authors MUST ensure that one of the following two sets of conditions is met when setting the value of aria-activedescendant on an element with DOM focus:
### aria-autocomplete
* If an element has aria-autocomplete set to list or both, authors MUST ensure both of the following conditions are met:
* If an element has aria-autocomplete set to list or both, and if a suggestion is automatically selected as the user provides input, authors MUST ensure all the following conditions are met:
### aria-busy
If changes to a rendered widget would create a state where the widget is missing required owned elements during script execution, authors MUST set aria-busy to true on the widget during the update process.
### aria-colcount
Authors MUST set the value of aria-colcount to an integer equal to the number of columns in the full table. If the total number of columns is unknown, authors MUST set the value of aria-colcount to -1 to indicate that the value should not be calculated by the user agent.
### aria-colindex
Authors MUST set the value for aria-colindex to an integer greater than or equal to 1, greater than the aria-colindex value of any previous elements within the same row, and less than or equal to the number of columns in the full table. For a cell or gridcell which spans multiple columns, authors MUST set the value of aria-colindex to the start of the span.
### aria-colspan
Authors MUST set the value of aria-colspan to an integer greater than or equal to 1 and less than the value which would cause the cell or gridcell to overlap the next cell or gridcell in the same row.
### aria-errormessage
* Authors MUST use aria-invalid in conjunction with aria-errormessage.
* When aria-errormessage is pertinent, authors MUST ensure the content is not hidden so users can navigate to and examine the error message.
### aria-haspopup
Authors MUST ensure that the role of the element that serves as the container for the popup content is menu, listbox, tree, grid, or dialog, and that the value of aria-haspopup matches the role of the popup container.
### aria-keyshortcuts
* Authors MUST specify modifier keys exactly according to the UI Events KeyboardEvent key Values spec [uievents-key] - for example, "Alt", "Control", "Shift", "Meta", or "AltGraph".
* Authors MUST ensure modifier keys come first when they are part of a keyboard shortcut. 
* Authors MUST ensure that required non-modifier keys come last when they are part of a shortcut.
* If the key that needs to be specified is illegal in the host language or would cause a string to be terminated, authors MUST use the string escaping sequence of the host language to specify it.
* Authors MUST handle scripted keyboard events to process aria-keyshortcuts.
* Authors MUST ensure that aria-keyshortcuts applied to disabled elements are unavailable.
### aria-modal
When a modal element is displayed, authors MUST ensure the interface can be controlled using only descendants of the modal element.
### aria-owns
Authors MUST ensure that an element's ID is not specified in more than one other element's aria-owns attribute at any time.
### aria-posinset
Authors MUST set the value for aria-posinset to an integer greater than or equal to 1, and less than or equal to the size of the set when that size is known.
### aria-rowcount
* Authors MUST set the value of aria-rowcount to an integer equal to the number of rows in the full table. 
* If the total number of rows is unknown, authors MUST set the value of aria-rowcount to -1 to indicate that the value should not be calculated by the user agent.
### aria-rowcount
* Authors MUST set the value for aria-rowindex to an integer greater than or equal to 1, greater than the aria-rowindex value of any previous rows, and less than or equal to the number of rows in the full table. 
* For a cell or gridcell which spans multiple rows, authors MUST set the value of aria-rowindex to the start of the span.
### aria-rowspan
Authors MUST set the value of aria-rowspan to an integer greater than or equal to 0 and less than the value which would cause the cell or gridcell to overlap the next cell or gridcell in the same column.
### aria-setsize
Authors MUST set the value of aria-setsize to an integer equal to the number of items in the set. If the total number of items is unknown, authors SHOULD set the value of aria-setsize to -1.
### aria-valuemax
Authors MUST ensure the value of aria-valuemax is greater than or equal to the value of aria-valuemin.
### aria-valuemin
Authors MUST ensure the value of aria-valuemin is less than or equal to the value of aria-valuemax
### State and Property Attribute Processing
However, authors MUST only use non-global states and properties on elements with a role supporting the state or property; 




## 1.1 Only
### 5. The Roles Model 
Roles are element types and authors MUST NOT change role values over time or with user actions. Authors wishing to change a role MUST do so by deleting the associated element and its children and replacing it with a new element with the appropriate role. Typically, platform accessibility APIs do not provide a vehicle to notify assistive technologies of a role value change, and consequently, assistive technologies may not update their cache with the new role attribute value.
### combobox role
* Authors MUST ensure an element with role combobox contains or owns a text input element with role textbox or searchbox and that the text input has aria-multiline set to false
* When a combobox is expanded, authors MUST ensure it contains or owns an element that has a role of listbox, tree, grid, or dialog. 
### group role
However, when a group is used in the context of list, authors MUST limit its children to listitem elements. 
### img role
In order for elements with a role of img be perceivable, authors MUST provide alternative text or a label determined by the accessible name calculation.
### menuitem role
Authors MUST ensure that menu items are owned by an element with role menu or menubar in order to identify that they are related widgets.
### menuitemcheckbox role
Authors MUST ensure that menu item checkboxes are owned by an element with role menu or menubar in order to identify that they are related widgets
### menuitemradio role
Authors MUST ensure that menu item radios are owned by an element with role group, menu, or menubar in order to identify that they are related widgets.
### option role
Authors MUST ensure elements with role option are contained in, or owned by, an element with the role listbox.
### scrollbar role
Authors MUST set the aria-valuemin, aria-valuemax, and aria-valuenow attributes.
### slider role
Authors MUST set the aria-valuemin, aria-valuemax, and aria-valuenow attributes.
### spinbutton role
Authors MUST set the aria-valuenow attribute


## 1.2 Only
### 4.3.1 – Information for Authors Authors MUST manage focus on the following container roles:
•	grid
•	listbox
•	menu
•	menubar
•	radiogroup
•	tree
•	treegrid
•	tablist
### 5.2.5 Prohibited States and Properties
List of states and properties that are prohibited on a role. Authors MUST NOT specify a prohibited state or property.
### 5.2.8 Accessible Name Calculation
* prohibited: the element has no name. Authors MUST NOT use the aria-label or aria-labelledby attributes to name the element.
* test: https://joanmarie.github.io/aria/validator-tests/name-prohibited.html
### combobox role
* Authors MUST ensure the popup element associated with a combobox has a role of listbox, tree, grid, or dialog.
### dialog role
* Authors MUST provide an accessible name for a dialog, which can be done with the aria-label or aria-labelledby attribute.
* test: https://github.com/w3c/aria/pull/1507
### form role
Authors MUST give each element with role form a brief label that describes the purpose of the form.
### group role
However, when a group is used in the context of a listbox, authors MUST limit its children to option elements. 
### heading role
To ensure elements with a role of heading are organized into a logical outline, authors MUST use the aria-level attribute to indicate the proper nesting level.
### img role
In order for elements with a role of img to be perceivable, authors MUST provide a label using the aria-label or aria-labelledby attribute.
### menuitem role
In order to identify that they are related widgets, authors MUST ensure that menu items are owned by an element with role menu or menubar.
### menuitemcheckbox role
In order to identify that they are related widgets, authors MUST ensure that menu item checkboxes are owned by an element with role menu or menubar.
### menuitemradio role
In order to identify that they are related widgets, authors MUST ensure that menu item radios are owned by an element with role menu or menubar, or by a role group which itself is owned by an element with role menu or menubar.
### option role
Authors MUST ensure elements with role option are contained in, or owned by, an element with the role listbox or group within a listbox.
### row role
 Therefore, authors MUST NOT apply aria-expanded, aria-posinset, aria-setsize, and aria-level to a row that descends from a table or grid,
### scrollbar role
Authors MUST set the aria-valuenow attribute to indicate the current thumb position. 
### slider role
Authors MUST set the aria-valuenow attribute.
### aria-errormessage
Similarly, when aria-errormessage is not pertinent, authors MUST either ensure the content is hidden or remove the aria-errormessage attribute or its value.

