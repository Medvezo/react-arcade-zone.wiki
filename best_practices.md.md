## Project best practices

Consider those points from checlist while evaluating code: 


Common:

- Does the code work?
- The code has no errors or warnings.
- The file names conform to conventions (refer to the README for details).
- The custom texts are stored in the dictionary object.
- Avoid using selectors with generated identifiers (e.g. data-testid="section-663867e05da39c45e85314d5-2", svelte-fj6qxk).
- If customizing the Store, do not add functions in the JS block; use the store card customization structure.



HTML:

- Follow correct BEM methodology.
- Avoid inline styles.



CSS:

- Use a mobile-first approach (except when redefining styles for the SiteBuilder element).
- Do not use !important.
- Use breakpoint variables from styles/breakpoints.scss.
- Correctly use hex/rgba values (avoid formats like rgba(255, 255, 255, 1) or #fff4e2b2).
- Group only media queries and pseudo selectors.
- Use the padding/margin short-hand when vertical and horizontal values are identical.
- Use integer values when applicable.


JavScript:

- Remove console.log and other debugging functions.
- Follow naming conventions:
- Boolean variables should use prefixes like is/has/can/should/able.
- Node elements should be named in camelCase.
- Avoid using generic names like "item".
- Use let/const appropriately.
- Replace hardcoded values with constants.
- Use the spread/rest operator.
- Use template strings.
- Implement event delegation instead of adding listeners to each function.
- Retrieve Node element attributes from the dataset.
- Ensure dataset values are treated as strings, not booleans.




Architecture:

- Ensure DRY principles: avoid duplicating code more than twice.
- Check that functions, classes, or components are not overly large. 