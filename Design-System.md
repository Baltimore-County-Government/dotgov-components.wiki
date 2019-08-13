Available: https://baltimorecounty.github.io/dotgov-components/

## Adding a Component

### Process

- Ensure requirements for component have been logged as an issue in github with _Acceptance Criteria_
- Create a feature branch for your component
- Develop component in react
  - If the components consists of other smaller components be sure to develop those components first
  - Components must include [PropTypes](https://www.npmjs.com/package/prop-types) for all required fields
  - A markdown file with at least one example of the component rendered and the corresponding `html` someone outside of react can use. This will include any other text provided in the requirements by the web team
  - At least one test verifying that the react component will render. If the component is more complicated, it should include more tests to verify functionality using [react-testing-library](https://github.com/testing-library/react-testing-library).
- Verify the component matches the [Definition of Done](#Definition-of-Done)
- Submit pull request referencing the issue of the component you added
- A dev version the styleguide will automatically be pushed to a cloud hosted service, so that web services can confirm the changes. There must be a least one approval from web services in order to complete the pull request.
- Any small changes will be handled as part of the pull request and not a bug.

### Definition of Done

- Acceptance criteria listed in the issue is validated
- Component is visible in styleguide `npm run-script styleguide` and
  - Required properties are documented
  - At least one example is rendered for example
  - Html code is available for a user not using React
- At least one test and all tests pass
- All code is committed and submitted to a focused pr
- No deepscan issues are found as part of the pr