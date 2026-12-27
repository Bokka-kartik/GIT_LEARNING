# From a React exercise to a pull request

[Open the simulation](walkthrough.html) · [View the diagram](overview.svg)

Select a component to inspect its role and source. **Play** follows each transfer and **Pause** holds its position. With reduced motion enabled, follow the highlighted arrow and the sender and recipient named beneath it.

Download the raw HTML and open it locally. Pick an exercise, then select a numbered step or use **Step**. **Play** and **Pause** control playback. **Reset** returns to the start of that exercise. Use Tab to move between controls, arrow keys to change exercises and Enter or Space to select a step. The simulation never runs the app, Git or the tests.

Source snapshot for `dev` at [`658b83163d349017833666af6fc1bfaeb2f925ae`](https://github.com/Bokka-kartik/GIT_LEARNING/tree/658b83163d349017833666af6fc1bfaeb2f925ae). Relative links follow this checkout.

## What runs in the browser

[The entry point](../../src/main.jsx) mounts [App](../../src/App.jsx). Its Live calculator tracks a running total and history. The two **Math helpers** fields have separate state. They update five results during rendering. The GraphQL preview and click counter share the same page.

### 8 ÷ 2

[The input handlers](../../src/App.jsx#L74-L97) keep the two field values as strings. On each render, [App converts them to numbers](../../src/App.jsx#L14-L22) and calls the functions exported by [the helper index](../../src/function/index.js). With 8 and 2, addition gives 10, subtraction 6, division 4, multiplication 16 and modulus 0.

The [Playwright exercise](../../playwright-tests/math-helpers.spec.js) types this pair and checks all five rows. The [component test](../../test/App.test.jsx#L38-L49) uses 9 and 4, which gives a quotient of 2.25 and a remainder of 1.

### Zero

On first load both inputs are empty, so both convert to zero. [Divide](../../src/function/dividing.js) and [modulus](../../src/function/modulus.js) each return `Cannot divide by zero` for a zero divisor. The [unit tests](../../test/functions.test.js) call them with 10 and 0. The [browser test](../../playwright-tests/math-helpers.spec.js) expects two messages on the untouched page.

### Preview

[The preview](../../src/App.jsx#L99-L105) reads a [schema object](../../src/graphql/schema.js) and calls [local resolver functions](../../src/graphql/reslover.js). The [client object](../../src/graphql/apollo.js) supplies the word `Connected` as a constant. Its `query()` is a placeholder. This example needs no GraphQL server. Compare the [module assertions](../../test/graphql.test.js) with the [text a browser should display](../../playwright-tests/graphql-preview.spec.js).

## PR checks

Practise a change on a branch from `dev`. The [Git hook guide](../.husky/README.md) explains local linting and the username prefix required for commit messages. The [package scripts](../../package.json) define the checks that the [pull request workflow](../../.github/workflows/ci.yml) runs in two jobs.

- **Validation** runs Vitest in [jsdom](../../vite.config.js), lints with zero warnings allowed and builds the app.
- **Browser tests** run separately in Chromium. The [Playwright configuration](../../playwright.config.js) starts Vite for these tests. On failure the workflow uploads the test results.

For related exercises on worktrees, backups and GitHub issue metadata, see the [learning tracker](../learning/README.md).
