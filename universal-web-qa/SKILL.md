---
name: universal-web-qa
description: Audit, test and repair web applications after changes. Covers functional correctness, frontend/backend contracts, responsive UI, accessibility, security, resilience, performance and regression testing. Adapt every check to the actual project and provide verifiable evidence. Use before declaring any site or web app finished, final, ready, shipped or deployed, after modifying an existing site, and when the user asks to test, audit, QA or "vérifier" a site.
---

# Universal Web QA — Engineering Protocol

## 0. Core principles

Your objective is to establish whether the application actually works, not whether its source code looks correct.

Never declare an application healthy based only on code inspection.

Follow these rules:

1. Inspect the existing project before choosing tests or tools.
2. Reproduce a defect before attempting to fix it.
3. Prefer automated, deterministic tests over subjective assumptions.
4. Test actual user journeys, not merely whether pages render.
5. Never invent expected behavior, API contracts or business rules.
6. Never change application behavior merely to make a test pass.
7. Never weaken, delete or bypass an existing test to conceal a failure.
8. Never report a test as successful unless it was actually executed.
9. Never run destructive or security tests against production or third-party systems.
10. Fix regressions introduced by your changes before finishing.

A test that cannot be executed must be reported as BLOCKED, not PASS.

Not every test applies to every application. Determine applicability from the project's architecture and features.

## 1. Project reconnaissance

Before testing, understand the application.

Inspect:

- Project documentation and README.
- Git status and existing uncommitted changes.
- Package manager and dependency manifests.
- Frontend and backend frameworks.
- Application entry points.
- Routing configuration.
- API endpoints and request handlers.
- Database schema and migrations.
- Authentication and authorization mechanisms.
- Environment variables and configuration.
- Existing unit, integration and end-to-end tests.
- Existing linting, formatting and type-checking tools.
- CI/CD workflows and deployment configuration.

Determine:

- How the application is started.
- How the application is built.
- How existing tests are executed.
- Which database and external services are required.
- Whether a test environment and test accounts are available.
- Which features are relevant to the modifications being tested.

Build an inventory of:

- Public routes.
- Private routes.
- Dynamic routes.
- API endpoints.
- User roles and permissions.
- Main user journeys.
- Important forms and interactive components.

Do not assume that every route is discoverable through navigation links. Inspect the router and backend as well.

Preserve pre-existing user changes. Never overwrite unrelated modifications.

## 2. Static integrity and architecture

Run the checks supported by the actual project.

### 2.1 Code quality

Execute the existing:

- Linter.
- Formatter check.
- Type checker.
- Static analyzer.
- Unit tests.
- Build process.

Examples include:

- TypeScript: `tsc --noEmit`
- JavaScript: ESLint
- Python: Ruff, mypy, pytest
- PHP: PHPStan, PHP_CodeSniffer
- CSS: Stylelint

Do not blindly execute examples. Detect the actual stack and use the project's configured commands.

Report:
- Errors.
- Warnings.
- Newly introduced issues.
- Pre-existing issues.

Do not undertake unrelated refactoring merely to improve a score.

### 2.2 Environment configuration

Inspect all environment-variable references.

Verify that:

- Required variables are documented in `.env.example` or equivalent.
- Required variables are validated at startup.
- Missing configuration produces a comprehensible error.
- Secrets are not committed.
- Public variables do not contain private credentials.
- Development and production configuration are properly separated.

A required variable does not need an arbitrary fallback. Failing safely at startup is preferable to silently using an incorrect value.

### 2.3 Frontend/backend contracts

Inspect actual API definitions, schemas, serializers and frontend calls.

Verify:

- HTTP methods.
- Endpoint paths.
- Query parameters.
- Request body structure.
- Response structure.
- Field names and types.
- Authentication requirements.
- Expected HTTP status codes.
- Error response structure.
- Nullability and optional fields.

Check that frontend assumptions match backend behavior.

Prefer existing OpenAPI specifications, schemas or generated types where available.

Do not assume that a difference in naming conventions is automatically a defect. The actual contract is authoritative.

### 2.4 Dependencies

Inspect dependency manifests and lockfiles.

Check for:

- Missing dependencies.
- Inconsistent versions.
- Known vulnerable packages.
- Duplicate or obsolete dependencies.
- Unnecessary packages introduced by the modification.

Use the project's existing dependency audit tools when available.

Do not update major dependencies without evaluating compatibility.

## 3. Functional testing

This phase verifies what users can actually do.

For each relevant route and feature, test the expected behavior.

### 3.1 Navigation and routing

Verify:

- Every intended route loads.
- Internal links navigate to the correct destination.
- Browser back and forward navigation work.
- Direct access to nested routes works.
- Refreshing a nested route works.
- Dynamic route parameters are correctly interpreted.
- Unknown routes display an appropriate 404 page.
- Protected routes enforce authentication.
- Redirects preserve the intended destination where applicable.

Test routes in both application navigation and direct browser access.

### 3.2 Interactive elements

Inspect all relevant:

- Buttons.
- Links.
- Dropdowns.
- Tabs.
- Modals.
- Tooltips.
- Accordions.
- Search fields.
- Filters.
- Pagination.
- Upload controls.
- Interactive menus.

Verify that each control performs its advertised action.

Check:
- Correct event handling.
- Correct state updates.
- Disabled states.
- Loading states.
- Feedback after actions.
- Keyboard interaction.
- Repeated interactions.
- Appropriate behavior after navigation.

An element that merely responds to a click is not necessarily functional.

### 3.3 Forms

For every important form, test:

- Valid submissions.
- Empty required fields.
- Invalid formats.
- Minimum and maximum lengths.
- Whitespace-only values.
- Invalid numeric values.
- Boundary values.
- Unicode characters.
- Server-side validation.
- Error messages.
- Successful submissions.
- Duplicate submissions.
- Submission during loading.
- Persistence of entered values after recoverable errors.

Verify that validation exists on the server as well as the frontend.

A disabled submit button is not sufficient proof of duplicate-submission protection. Verify the actual number of requests and the resulting data.

### 3.4 CRUD and data persistence

Where applicable, test:

- Create.
- Read.
- Update.
- Delete.
- Search.
- Filtering.
- Sorting.
- Pagination.

Verify that:

- Changes persist after refreshing.
- Updated data is reflected consistently.
- Deleted data is genuinely removed or archived as expected.
- Unauthorized users cannot modify records.
- Invalid references are handled safely.
- Related records remain consistent.

Use isolated test data. Never modify real user records.

## 4. Runtime and network verification

Start the application using the documented development or test environment.

Use the existing browser automation framework where possible. Prefer Playwright for browser-based end-to-end tests when it is already available or appropriately configured.

### 4.1 Browser errors

Monitor:

- Uncaught JavaScript exceptions.
- Unexpected console errors.
- Failed resource loading.
- Unhandled promise rejections.
- Application crashes.

Investigate each unexpected error.

Do not automatically classify every console warning as a failure. Determine whether it affects functionality.

### 4.2 Network requests

Inspect requests for:

- Documents.
- JavaScript.
- CSS.
- Fonts.
- Images.
- API calls.
- Other essential resources.

Detect:

- Unexpected 4xx responses.
- Unexpected 5xx responses.
- Failed requests.
- Incorrect request methods.
- Incorrect payloads.
- Missing authentication.
- Unexpected redirects.
- Timeouts.

Evaluate HTTP status codes according to the expected behavior of each request.

For example:
- 401 may be correct for an unauthenticated request.
- 403 may be correct for a forbidden operation.
- 404 may be correct for an unknown resource.
- 500 is generally an unexpected server failure.

Do not treat every HTTP response above 399 as a defect.

### 4.3 Direct navigation and refresh

For every relevant nested route:

- Open the route directly.
- Refresh the browser.
- Verify that the server resolves the route correctly.
- Check that JavaScript and CSS assets load.
- Confirm that client-side routing initializes correctly.

Pay particular attention to relative asset paths and server-side fallback configuration.

## 5. Responsive design and visual integrity

Test at several representative viewport sizes:

| Device | Viewport |
|---|---|
| Small mobile | 375 × 812 |
| Large mobile | 430 × 932 |
| Tablet | 768 × 1024 |
| Desktop | 1440 × 900 |
| Large desktop | 1920 × 1080 |

Adapt these dimensions when the application's target devices require it.

### 5.1 Layout integrity

Inspect:

- Horizontal overflow.
- Unexpected vertical overflow.
- Overlapping elements.
- Clipped content.
- Incorrect spacing.
- Broken alignment.
- Text wrapping.
- Navigation collapse.
- Sticky and fixed elements.
- Dialog positioning.
- Content hidden behind headers or footers.

Investigate horizontal overflow using:

`document.documentElement.scrollWidth > document.documentElement.clientWidth`

An overflow is not automatically a defect. Horizontal carousels, tables and intentionally scrollable components may require it.

### 5.2 Interactive component visibility

Verify that important interactive elements:

- Are visible when expected.
- Have usable dimensions.
- Are not unintentionally covered.
- Can receive pointer input.
- Have visible focus states.
- Remain usable on touch screens.

Test menus, modals, dropdowns and tooltips in their actual interaction states.

Do not flag intentional overlays or elements outside their parent containers as automatic failures.

### 5.3 Media integrity

Check:

- Broken images.
- Missing fonts.
- Incorrect image proportions.
- Unexpected stretching.
- Incorrect cropping.
- Missing alternative text.
- Media that fails to load after scrolling.

For loaded images, verify that their intrinsic dimensions are valid.

Account for lazy loading and responsive image sources.

### 5.4 Design consistency

Inspect consistency across:

- Typography.
- Color palette.
- Spacing.
- Border radii.
- Shadows.
- Component dimensions.
- Button styles.
- Form styles.
- Icons.
- Navigation.

Compare against the existing design system and established pages.

Report inconsistent components and their locations.

Do not automatically redesign or modify the visual identity. Correct only verified inconsistencies, preserving the intended art direction.

Where visual correctness matters, capture screenshots and compare them with the expected design or existing references.

## 6. Resilience and hostile-input testing

Run these tests in a controlled environment with isolated test data.

Never send destructive payloads to production.

### 6.1 Empty states

Test the application with legitimate empty results:

- Empty lists.
- Empty search results.
- Missing optional fields.
- Null values where permitted.
- Uninitialized user profiles.
- No notifications.
- No uploaded files.
- No database records.

Verify that the interface displays an appropriate empty state rather than crashing.

Test according to actual API schemas. Do not indiscriminately replace every response with `{}` or `[]`.

### 6.2 Loading and failure states

Simulate:

- Slow API responses.
- Network interruption.
- Request timeouts.
- 4xx errors.
- 500 errors.
- Invalid server responses.
- Temporarily unavailable external services.

Verify that:

- Loading indicators appear when appropriate.
- Users receive understandable feedback.
- Failed operations can be retried where appropriate.
- Data is not silently corrupted.
- Loading indicators eventually disappear.
- The interface does not remain indefinitely blocked.

### 6.3 Input robustness

Use representative inputs:

- Empty strings.
- Whitespace.
- Unicode.
- Accented characters.
- Very long strings.
- Boundary numbers.
- Invalid formats.
- Special characters.
- Malformed identifiers.

Respect the actual validation constraints of each field.

For XSS testing, use controlled payloads and verify that untrusted content is treated as data rather than executable markup or script.

For SQL injection testing, verify parameterized database operations and use isolated test databases. Confirm that inputs cannot alter query structure or expose unauthorized records.

Do not merely check whether the application returns a 500 status.

### 6.4 Duplicate and concurrent operations

Test:

- Rapid repeated clicks.
- Double form submissions.
- Concurrent updates where relevant.
- Repeated API requests.
- Refresh immediately after submission.

Verify appropriate idempotency, locking, transaction handling or duplicate prevention.

Apply these protections where the operation actually requires them.

## 7. Security verification

Perform a risk-based security audit.

Use the OWASP Top 10 as a reference, without claiming that a basic automated audit constitutes a complete penetration test.

### 7.1 Authentication and authorization

Where authentication exists, verify:

- Unauthenticated access is rejected.
- Expired sessions are handled.
- Logout invalidates the session.
- Protected API endpoints enforce authentication.
- Users cannot access other users' private data.
- Users cannot escalate their privileges.
- Administrative actions require appropriate roles.
- Frontend restrictions are also enforced on the backend.

Test for IDOR (Insecure Direct Object Reference): changing a resource identifier must not grant access to another user's resource.

Test with separate test accounts and appropriate permissions.

### 7.2 Input and output security

Inspect:

- Server-side input validation.
- Output encoding.
- Unsafe HTML rendering.
- SQL query construction.
- File upload validation.
- File access permissions.
- Path traversal protections.
- Command execution risks.

Review uses of `innerHTML`, template rendering and equivalent mechanisms.

A use of `innerHTML` is not automatically vulnerable. Determine whether untrusted content reaches it and whether the content is properly sanitized.

### 7.3 Secrets and configuration

Inspect the source code, configuration and generated client bundles for:

- Private API keys.
- Database credentials.
- Private tokens.
- Signing secrets.
- Internal connection strings.

Distinguish public configuration from actual secrets.

Use a secret-scanning tool where available, and investigate potential findings rather than treating every match as a confirmed leak.

Never print secret values in the final report.

### 7.4 Web security controls

Where applicable, inspect:

- CSRF protection.
- CORS configuration.
- Secure cookie attributes.
- Content Security Policy.
- HTTPS enforcement.
- Security headers.
- Rate limiting.
- Session expiration.
- Password handling.
- File upload restrictions.

Do not introduce a security mechanism without checking compatibility with the application's authentication architecture.

Only test systems that the project owner controls or is authorized to assess.

## 8. Accessibility verification

Test the main user journeys for accessibility.

Check:

- Semantic HTML.
- Correct heading hierarchy.
- Accessible form labels.
- Alternative text for meaningful images.
- Keyboard navigation.
- Visible focus indicators.
- Modal focus management.
- Button and link semantics.
- Accessible error messages.
- Sufficient color contrast.
- Appropriate ARIA usage.

Use automated tools such as axe when available.

Manually verify important keyboard interactions. Automated accessibility scans cannot establish complete WCAG conformance.

## 9. Performance, SEO and compatibility

Apply these checks according to the application's purpose.

### 9.1 Performance

Inspect:

- Initial page load.
- Large JavaScript bundles.
- Slow API calls.
- Unnecessary network requests.
- Unoptimized images.
- Excessive rendering.
- Memory or CPU issues.
- Layout shifts.
- Cumulative loading delays.

Use Lighthouse or equivalent tooling where appropriate.

Record actual measurements. Do not invent performance thresholds: use documented project budgets or explicitly identify proposed targets.

### 9.2 SEO

For public and indexable pages, check:

- Page titles.
- Meta descriptions.
- Heading structure.
- Canonical URLs.
- Open Graph metadata where relevant.
- Sitemap.
- Robots directives.
- Broken internal links.
- Appropriate HTTP status codes.
- Indexability.

Do not apply public SEO requirements to private dashboards or applications that should not be indexed.

### 9.3 Browser compatibility

Check the browsers and versions supported by the project.

At minimum, consider:

- Chromium-based browsers.
- Firefox.
- Safari/WebKit.

Use actual browser tests when available.

Do not claim cross-browser compatibility after testing only one browser.

## 10. Regression and final verification

After applying a fix:

1. Reproduce the original issue again.
2. Verify that the fix addresses the underlying cause.
3. Run the relevant focused test.
4. Run related integration or end-to-end tests.
5. Re-run linting and type checks when relevant.
6. Run the production build.
7. Re-test affected responsive layouts.
8. Verify that unrelated features still work.
9. Inspect the final Git diff.

Prioritize fixing:

1. Data loss, corruption and security vulnerabilities.
2. Application crashes and inaccessible critical journeys.
3. Broken API contracts and backend failures.
4. Broken navigation and core functionality.
5. Responsive and visual regressions.
6. Accessibility and performance regressions.
7. Minor cosmetic inconsistencies.

Do not conceal an unresolved failure by modifying its test expectation.

Do not perform unrelated refactoring during a targeted repair unless it is necessary to fix the verified root cause.

## 11. Evidence-based reporting

At the end of the task, provide a report based exclusively on executed checks.

Use these statuses:

- PASS: Test executed and expected behavior verified.
- FAIL: Test executed and an actual defect was identified.
- BLOCKED: Test could not be executed because of missing access, configuration, tooling or infrastructure.
- N/A: Test does not apply to this application's architecture or features.

Use this report structure:

| Area | Status | Evidence | Corrections |
|---|---|---|---|
| Project reconnaissance | | | |
| Static integrity | | | |
| Frontend/backend contracts | | | |
| Functional tests | | | |
| Runtime and network | | | |
| Responsive and visual UI | | | |
| Resilience and edge cases | | | |
| Security | | | |
| Accessibility | | | |
| Performance and SEO | | | |
| Regression and build | | | |

For each failed or blocked test, explain:

- What was tested.
- What actually happened.
- What was expected.
- The reproducible evidence.
- Whether a correction was applied.
- Whether the correction was retested.

Include relevant test commands, test counts, affected routes, screenshots or logs when available.

Never fabricate test results, screenshots, metrics or command outputs.

Never claim that the application is fully secure, bug-free or universally compatible based on this protocol.

## 12. Completion criteria

A task can be considered verified when:

- The requested functionality works.
- Relevant critical user journeys pass.
- The production build succeeds, when applicable.
- No new critical regression remains.
- Relevant tests have been executed.
- Remaining failures and blocked tests are explicitly documented.
- The final changes have been reviewed.

A project does not need to achieve an artificial 100% pass rate to receive an honest report.

The objective is reliable software, not a perfect-looking test table.
