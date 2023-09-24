#  HTML Coding Standards:
## 1. Indentation and Formatting:
- Use a consistent number of spaces for indentation
Example: 2 or 4 spaces
- Use lowercase letters for HTML tags and attributes
Example: (`<div>`, `class="my-class"`)
- Use double quotation marks for attribute values
Example: (`class="my-class"`)
## 2. Document Structure:
- Start with a `<!DOCTYPE>` declaration to specify the HTML version.
- Use the `<html>` element as the root element, with `<head>` and `<body>` sections.
- Include a character encoding declaration in the `<head>` section
Example: (`<meta charset="UTF-8">`)
- Use `<title>` to provide a meaningful title for the page.
## 3. Semantic Elements:
- Use semantic HTML elements
Example: (`<header>`, `<nav>`, `<main>`, `<footer>`) to convey the structure and
meaning of your content.
- Use appropriate headings (`<h1>` to `<h6>`) to create a hierarchical structure.
## 4. Comments:
- Use comments to explain complex or non-obvious parts of your code.
- Use `<!-- -->` for HTML comments.
## 5. Whitespace:
- Use spaces for indentation, not tabs.
- Avoid unnecessary whitespace within elements, especially for inline elements.
## 6. Attribute Ordering:
- Maintain a consistent order of attributes
Example: (`class` before `id`, `src` before `alt` in `<img>`) elements
## 7. Self-Closing Tags:
- Use self-closing tags for void elements
Example: (`<img>`, `<input>`, `<br>`) to maintain consistency.
## 8. Quoting Attribute Values:
- Use double quotation marks for attribute values
Example: (`class="my-class"`), although single quotes are also acceptable.
## 9. Avoid Inline Styles:
- Minimize the use of inline styles (`style` attribute) and prefer using external CSS
for styling.
## 10. Data Attributes:
- Use `data-*` attributes for storing custom data associated with elements.
## 11. Form Elements:
- Use appropriate form elements (`<input>`, `<select>`, `<textarea>`) for collecting
user input.
- Include `<label>` elements with the `for` attribute for form element labeling.
## 12. Accessibility:
- Ensure your HTML is accessible by using appropriate ARIA attributes and
semantic HTML elements.
- Provide alternative text (`alt` attribute) for images.
- Use proper heading structures and semantic elements for screen readers.
## 13. Encoding:
- Use the `charset` attribute to specify character encoding
(`<meta charset="UTF-8">`) in the `<head>` section.

# CSS Coding Standards:

## Formatting
- Use a consistent number of spaces for indentation (e.g., 2 or 4 spaces).
- Choose between using tabs or spaces for indentation, but stick to one
consistently throughout the project.
- Use a new line for each selector, rule, or declaration block.
## Naming
- Use lowercase letters for selectors with hyphens used for separation.
Example: my-class
## Property and Value Formatting
- Use lowercase letters for properties and property values (e.g., `font-size: 16px;`).
- Separate property-value pairs with a colon and a space (e.g., `margin: 10px;`).
- Use a space after the colon in property-value pairs.
- Put each declaration on a separate line.
- End each declaration with a semicolon.
## Comments
- Use comments to explain complex sections, hacks, or workarounds.
- Follow a consistent commenting style, such as using `/* */` for comments.
- Use comments to separate different sections of your CSS (e.g., layout,
typography, components, etc.)
## Sizing Units
- Use relative units (e.g., `em`, `rem`, `%`) for better responsiveness.
- Use `px` for fixed-size elements if necessary.
## Modularity and specificity
### Try keep all selectors loosely grouped into modules where possible and avoid having too many selectors in one declaration to make them easy to override.
* /* Avoid */
* ul#dataset-list {}
* ul#dataset-list li {}
* ul#dataset-list li p a.download {}
* Instead here we would create a dataset “module” and styling the item outside of the
* container allows you to use it on it’s own e.g. on a dataset page:
* .dataset-list {}
* .dataset-list-item {}
* .dataset-list-item .download {}
### In the same vein use classes make the styles more robust, especially where the HTML may change. For example when styling social links:
<ul class="social">
<li><a href="">Twitter</a></li>
<li><a href="">Facebook</a></li>
<li><a href="">LinkedIn</a></li>
</ul>

### You may use pseudo selectors to keep the HTML clean:
* .social li:nth-child(1) a {
* background-image: url(twitter.png);
* }
* .social li:nth-child(2) a {
* background-image: url(facebook.png);
* }
* .social li:nth-child(3) a {
* background-image: url(linked-in.png);
* }
### However this will break any time the HTML changes for example if an item is added or removed. Instead we can use class names to ensure the icons always match the elements (Also you’d probably sprite the image :).
* .social .twitter {
* background-image: url(twitter.png);
* }
* .social .facebook {
* background-image: url(facebook.png);
* }
* .social .linked-in {
* background-image: url(linked-in.png);
* }
### Avoid using tag names in selectors as this prevents re-use in other contexts.
/* Cannot use this class on an <ol> or <div> element */
ul.dataset-item {}
### Also ids should not be used in selectors as it makes it far too difficult to override later in the cascade.
* /* Cannot override this button style without including an id */
* .btn#download {}
# JavaScript coding standards
## 1. Indentation and Formatting:
- Use a consistent number of spaces for indentation
Example: 2 or 4 spaces
- Use a new line for each statement or declaration.
- Opening curly braces should be on the same line as the statement
Example: (`if (condition) {`)
## 2. Variable and Function Naming:
- Use descriptive names for variables and functions that convey their purpose.
- Use camelCase for variable and function names (e.g., `myVariable`,`calculateTotal`).
- Use PascalCase for class or constructor function names (e.g., `MyClass`,`Person`).
- Use all uppercase with underscores for constants (e.g., `MAX_COUNT`).
## 3. Semicolons:
- Use semicolons to end statements, even though JavaScript allows omitting them
in some cases. This helps prevent unexpected issues.
## 4. Quotation Marks:
- Use single (`'`) or double (`"`) quotation marks consistently for strings. Choose
one style and stick to it.
## 5. Spacing:
- Use spaces around operators and after commas for improved readability (e.g., `if
(x === 5)`, `function myFunction(param1, param2)`).
## 6. Comments:
- Use comments to explain complex logic, assumptions, or any non-obvious
behavior.
- Use `//` for single-line comments and `/* */` for multi-line comments.
- Document functions and classes using JSDoc-style comments.
## 7. Function Structure:
- Keep functions focused on a single task.
- Use parameters to pass values into functions rather than relying on global
variables.
- Return values explicitly from functions, especially if they're meant to provide a
result.
## 8. Error Handling:
- Always include appropriate error handling in your code (try-catch blocks for
synchronous code, handling promises/async code).
- Throw meaningful error messages when appropriate.
## 9. ES6+ Features:
- Take advantage of ES6+ features like arrow functions, const/let for variable
declaration, destructuring, and template literals.
## 10. Modules:
- Use ES6 modules (`import` and `export`) to organize and encapsulate code.
## 11. Spacing and Brackets:
- Use consistent spacing around curly braces. Opening curly braces should be on
the same line, and closing curly braces should be on their own line.
## 12. Naming Conventions for Classes and Constructors:
- Use descriptive class names in PascalCase.
- Prefix abstract classes with "Abstract" (e.g., `AbstractShape`).
## 13. Avoid Global Variables:
- Minimize the use of global variables to prevent naming collisions and maintain a
clear scope.
# PDF FILE:
[Coding_Standards-.pdf](https://github.com/zihan07/Infinity_Lock/files/12709251/Coding_Standards-.pdf)