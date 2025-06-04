**Project examples of using **Playwright** tests:**
- [Caldera Playwright](https://stash.cengage.com/projects/MTS/repos/caldera-playwright/browse)
- [The Assessment And Authoring Service ](https://stash.cengage.com/projects/AT-AT/repos/snowspeeder/browse)
- [alfred-e2e-playwright](https://stash.cengage.com/projects/IAM/repos/alfred-e2e-playwright/browse)
- [MindTap/MT_LRNO_Automation](https://stash.cengage.com/projects/MT/repos/mt_lrno_automation/browse)

All these projects are covered by Playwright tests, which verify functionality and simulate real user behavior.

The main goal is to validate UI-side restrictions and limitations, as well as interactions between the frontend and backend.

***

All **React Magma components'** functionality is already covered by unit tests.

That's why we can focus on testing [React Magma website](https://react-magma.cengage.com/).

What we can test:
- simulating user interaction with the website
- running `Sandbox` examples and verifying that they work as expected
- accessibility testing (Storybook or React Magma Website?)
- visual regression testing for the React Magma website using screenshots.


 For acessability testing and following for [Web Content Accessibility Guidelines(WCAG)](https://www.w3.org/TR/WCAG21/) we can use [Axe-Playwright](https://www.npmjs.com/package/axe-playwright?activeTab=readme)

[Achieving WCAG Standard with Playwright Accessibility Tests](https://medium.com/@merisstupar11/achieving-wcag-standard-with-playwright-accessibility-tests-f634b6f9e51d)

Also, we can create scenarios for testing components: [example](https://stash.cengage.com/projects/MTS/repos/caldera-playwright/browse/src/tests/groups/scenarios/groups.feature) 

**How another UI-libraries use Playwright:**

- [Material-UI](https://github.com/mui/material-ui/tree/master/test/e2e-website) - uses for website testing.
- [PrimeReact](https://github.com/primefaces/primereact) -  doesn't use it.
- [Chakra-UI](https://github.com/chakra-ui/chakra-ui/tree/main) -  doesn't use it.
- [Carbon](https://github.com/carbon-design-system/carbon/tree/main) - added Playwright as a dependency, but doesn't use it in tests.

Playwright doesn't have the possibility of testing screen readers out of the box. However, there is guidepup-playwright, which provides the possibility to test screen readers on different browsers and systems. 

- [guidepup-playwrightd-docs](https://www.guidepup.dev/docs/intro)
- [guidepup-playwright-github](https://github.com/guidepup/guidepup-playwright)

