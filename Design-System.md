**Available**: https://baltimorecounty.github.io/dotgov-components/

**Package**: https://www.npmjs.com/package/@baltimorecounty/dotgov-components

## Adding a Component

### Process

1. Ensure requirements for component have been logged as an issue in github with _Acceptance Criteria_
2. Create a feature branch for your component
3. [Develop](#Develop) component in react
4. Verify the component matches the [Definition of Done](#Definition-of-Done)
5. Submit pull request referencing the issue of the component you added
6. A _development version_ the styleguide will automatically be pushed to a cloud hosted service and the url for access will be provided in the pull request. There must be a least one approval from web services in order to complete the pull request.

_Note_: Any small changes will be handled as part of the pull request and not a bug.

### Develop
- 3 files should be created
  - **{ComponentName}.js** - the component
  - **{ComponentName}.test.js** - the test file for the component
  - **{ComponentName}.md** - the documentation file for the component
- If the components consists of other smaller components be sure to develop those components first
- Components must include [PropTypes](https://www.npmjs.com/package/prop-types) for all required fields
- A markdown file with at least one example of the component rendered and the corresponding `html` someone outside of react can use.
- [At least one test](#Testing) verifying that the react component will render. If the component is more complicated, it should include more tests to verify functionality using [react-testing-library](https://github.com/testing-library/react-testing-library).

### Definition of Done

- Acceptance criteria listed in the issue is validated
- Component is visible in styleguide `npm run-script styleguide` and
  - Required properties are documented
  - At least one example is rendered for example
  - Html code is available for a user not using React
- At least one test and all tests pass
- All code is committed and submitted to a focused pr
- No deepscan issues are found as part of the pr

### Testing

There are two types of tests that exist:

**Basic**

This test ensures a component renders. This should be used on components that have little to no functionality. 

```js
import React from 'react';
import ReactDOM from 'react-dom';
import TextInput from './TextInput';

describe('Text Input', () => {
  it('renders without crashing', () => {
    const div = document.createElement('div');
    ReactDOM.render(<TextInput id="full-name" label="Name" />, div);
    ReactDOM.unmountComponentAtNode(div);
  });
});

```

**Integration**

When a component provides anything more than basic functionality we want tests to cover the different ways a user can use that component. We will use [react testing library](https://github.com/testing-library/react-testing-library) to do this.

See their docs for an [example](https://testing-library.com/docs/react-testing-library/example-intro)

## Using Components

When a release is created against master the components are pushed to [npm](https://www.npmjs.com/package/@baltimorecounty/dotgov-components) using TravisCI.

To use the React components:

```bash
npm i @baltimorecounty/dotgov-components
```

Include the css

```js
import '@baltimorecounty/dotgov-components/lib/styles/dotgov.min.css';
```

Access components:

```js
import { TextInput } from '@baltimorecounty/dotgov-components';
```
 



