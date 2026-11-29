# Adding Jest Tests to an Open-Source UI Toolkit and Finding a Bug Along the Way

## Overview

WebDevTools (github.com/Bashamega/WebDevTools) is an open-source toolkit that helps developers generate CSS, copy code snippets, and customize UI components in the browser. I picked up issue #385, which asked for Jest tests for the Button Customizer. The component was around 645 lines long and had no test coverage.

I added 17 tests covering the main features: rendering, switching between tabs, opening and closing the code preview modal, and copying CSS to the clipboard. I followed the testing patterns already used in the repository.

During code review, a reviewer pointed out that one of my copy tests wasn't checking enough. I was only verifying that the clipboard function was called, not what was actually copied. After strengthening the assertion, I discovered that the component was missing `border-style` from the copied CSS. I fixed the issue and updated the test to check the actual CSS output.

PR #703 is currently open with changes requested. All 17 new tests pass, bringing the total number of passing tests from 65 to 82.

## What Happened

### Finding the issue

I found issue #385 using the issue-scout skill, which searches GitHub for issues that could be good opportunities for a first open-source contribution.

My first scan on November 9, 2026, returned five potential issues. After reviewing the results, I also made an adjustment to the tool's evaluation criteria. The original `newcomer-scope` check was too strict because it rejected issues with any unresolved design details. I replaced it with `scope-feasible`, which focuses on whether the actual work is manageable rather than rejecting an issue just because some details are still open.

I chose issue #385 the following day. It hadn't been claimed, the maintainer was active, and the repository already had an established pattern for writing component tests. A similar test PR (#696) had also been merged that same week, which gave me more confidence that this was a good issue to work on.

### Fixing my issue claim before posting

Before commenting on the issue, I used voice-guard, a pre-push hook that checks GitHub comments against my writing guidelines.

My first draft was blocked because I had included wording that implied I would have the PR ready soon. The tool flagged it with:

`rule broken: "Don't promise timelines"`

I removed that wording and posted the revised comment a minute later. It was a small change, but it reminded me to avoid making promises about timelines before knowing how much work an issue would involve.

### Writing the tests

I started by reading `src/app/customizer/button/page.jsx` and comparing it with the existing `LoremIpsumGenerator` test file.

One thing I had to account for was the clipboard API. Since Jest's jsdom environment doesn't provide `navigator.clipboard` by default, I needed to mock it in `beforeEach`. The repository's existing tests already used this approach, so I followed the same pattern.

I organized the 17 tests into four groups:

- 5 tests for component rendering
- 7 tests for switching between tabs
- 2 tests for opening and closing the preview modal
- 3 tests for copying CSS to the clipboard

Before my changes, the main branch had no Button Customizer test suite:

```bash
$ ls __tests__/customizer/
LoremIpsumGenerator  Readme-generator

Test Suites: 2 failed, 10 passed, 12 total
Tests:       65 passed, 65 total
```

After adding my tests:

```bash
$ npm test -- __tests__/customizer/button

Test Suites: 1 passed, 1 total
Tests:       17 passed, 17 total

$ npm test

Test Suites: 2 failed, 11 passed, 13 total
Tests:       82 passed, 82 total
```

The two failing suites were existing `JsonGenerator` failures caused by an ESM import issue with `@faker-js/faker`. I checked the main branch before making my changes and confirmed that these failures were already there, so they weren't caused by my PR.

### Working through the pre-push checks

Before pushing the PR, I ran into a few issues with ship-gate, a pre-push hook that checks the project manifest and runs the PR precheck process.

It blocked my push four times on November 14:

- **01:12:** The project name in `ship-manifest.md` still contained the `<owner/repo>` placeholder. I replaced it with the actual repository name.
- **01:14:** The test command exited with an error because of the two existing `JsonGenerator` failures. I documented these in the manifest's excluded tests section, including the reason and date.
- **01:16:** Prettier checks failed on `pr_draft.md` and `ship-manifest.md`. I ran the formatter on both files.
- **01:17:** The branch had no changes compared with main because I hadn't staged and pushed my files yet.

By 01:22, all checks passed. The PR precheck also passed all four sections: plan-fidelity, test-evidence, diff-quality, and standards-compliance.

Although the repeated blocks were frustrating at first, each one pointed me to something specific that needed fixing. Once I addressed them, the checks passed.

### How code review helped me find a bug

I opened PR #703 at 09:27 on November 14. About 20 minutes later, CodeRabbit flagged one of my assertions in the clipboard test.

My original test only checked whether the clipboard function was called:

```js
expect(writeText).toHaveBeenCalledTimes(1);
```

That confirmed the function ran, but it didn't tell me whether the correct CSS was copied.

I updated the test to check the actual output:

```js
const copied = writeText.mock.calls[0][0];

expect(copied).toEqual(
  expect.stringContaining("background-color: #3B82F6")
);

expect(copied).toEqual(
  expect.stringContaining("border-style: solid")
);
```

When I ran the updated test, it failed because `border-style` was missing from the copied CSS string.

After looking into the component's copy handler, I found that the property wasn't included in the CSS interpolation. I fixed it in the component (commit `0ca9a95`) and ran the test again. It passed.

This was probably the most valuable part of the contribution for me. A test can pass without actually checking whether a feature works correctly. The reviewer's feedback pushed me to test the output itself, which helped me catch and fix a bug I wouldn't have noticed with the original assertion.

## Limitations and What's Next

PR #703 is still open with changes requested as of November 14, 2026. I've responded to the review, and the next step is waiting for the maintainer's feedback. The last pr-monitor check on November 14 showed one failing CI check and that merging was still blocked.

If there is no response after seven days, the repository's usual review process suggests sending one follow-up message to the maintainer. If there is still no response after 30 days, the plan is to close the PR.

There are also a few things I would improve if I continued working on this.

The current tests cover the main behaviors requested in the issue, but they don't individually check all 13 style properties. I'd like to add tests that change individual style controls and verify that the preview button's inline styles update correctly.

I also noticed a gap in my issue-scout tool. The updated `scope-feasible` check works better for issues with some open details, but I haven't added a separate check for blocked issues. For example, the scan previously marked budget-bae #61 as a potential candidate even though it depended on another open issue. That's something I'd like to improve in a future version.

Overall, this contribution gave me experience with more than just writing Jest tests. I also got to work with an existing codebase, follow its conventions, respond to review feedback, and make a fix based on what I learned from testing.
