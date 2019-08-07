Available: https://baltimorecounty.github.io/dotgov-components/

## Adding a Component

### Process

- Ensure requirements for component have been logged as an issue in github
- Create a feature branch for your component
- Develop component in react
  - If the components consists of other smaller components be sure to develop those components first
  - Components must include [PropTypes](https://www.npmjs.com/package/prop-types) for all required fields
  - A markdown file with at least one example of the component rendered and the corresponding `html` someone outside of react can use. This will include any other text provided in the requirements by the web team
  - At least one test verifying that the react component will render. If the component is more complicated, it should include more tests to verify functionality using [react-testing-library](https://github.com/testing-library/react-testing-library).
- Verify the component matches the [Definition of Done](#Definition-of-Done)
- Submit pull request referencing the issue of the component you added
- TODO: Once pull request is complete, can we push this to a DEV server?

### Definition of Done

- Component is visible in styleguide `npm run-script styleguide` and
  - Any additional comments about the usage of the component are documented
  - Required properties are documented
  - At least one example is rendered for example
  - Html code is available for a user not using React
- All tests pass
- All code is committed and submitted to a focused pr
- No deepscan issues are found as part of the pr
- **TBD** Better code hub score is 10/10 