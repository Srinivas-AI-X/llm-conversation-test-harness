# Build plan

One week per step. Each step is done when its "Done when" line is true.

| Week | Dates | Focus | Done when |
|---|---|---|---|
| 1 | 1-7 Dec | Playwright fundamentals | 5 UI tests pass against a public demo site |
| 2 | 8-14 Dec | pytest fixtures, parametrize, Page Object Model | The same tests restructured with fixtures and page objects |
| 3 | 15-21 Dec | API testing with pytest | API suite including negative cases |
| 4 | 22-28 Dec | Harness core | Tests that catch and report a non-deterministic failure |
| 5 | 29 Dec-7 Jan | GitHub Actions, HTML reports, README | Green CI badge and a README a hiring manager can read in 3 minutes |

## Week 1 suggestions

Pick one demo site made for test practice, such as saucedemo.com or the-internet.herokuapp.com, and write five tests:

1. Successful login
2. Failed login shows the right error
3. Add an item and check the count changes
4. A form submits and shows confirmation
5. A test that checks something after waiting for it to appear (no fixed sleeps)
