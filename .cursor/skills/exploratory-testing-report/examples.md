# Exploratory Testing Report Examples

## Example Input (raw session notes)

```
Tested login page today with Maria.
Chrome 125 on Windows 11, staging build 2.4.1.
Wanted to check email/password login and "remember me".

- Entered valid credentials → dashboard loaded, OK
- Wrong password → generic "Invalid credentials" message, good
- Empty email field + submit → no validation message, form just refreshes
- "Remember me" checked, closed browser, reopened → had to log in again
- Password field has no show/hide toggle, hard to verify typing on mobile viewport
```

## Example Output

```markdown
Session Title: User Login — Email/Password Authentication
Date: 16/06/2026
Tester(s): Maria
Test Environment: Chrome 125, Windows 11, Desktop
Testing Scope: Login page on staging (build 2.4.1): email/password sign-in, validation messages, and "Remember me" persistence. OAuth and password reset were out of scope.
Test Objectives: Verify happy-path login, error handling for invalid credentials, client-side validation on required fields, and session persistence when "Remember me" is enabled.

Observations & Findings:

| Step | Action Taken | Expected Result | Actual Result | Notes/Issues |
|------|--------------|-----------------|---------------|--------------|
| 1 | Enter valid email and password, click Sign In | User is authenticated and redirected to the dashboard | Dashboard loads successfully | Happy path works as expected |
| 2 | Enter valid email with incorrect password, click Sign In | Clear error message; user remains on login page | Generic "Invalid credentials" message displayed; no redirect | Acceptable security messaging; consider whether message should distinguish invalid email vs password |
| 3 | Leave email empty, enter password, click Sign In | Inline validation error on email field | Form refreshes with no validation message | Missing client-side validation — likely defect |
| 4 | Sign in with "Remember me" checked, close browser, reopen app | User remains signed in | User must sign in again | "Remember me" does not persist session — likely defect |
| 5 | Resize viewport to mobile width, type password | Password visibility toggle or equivalent affordance | No show/hide toggle on password field | Usability concern on small screens |

Defects Found:

Issue #1: Empty email field submits without validation message (Link to bug tracker)
Issue #2: "Remember me" does not persist session after browser restart (Link to bug tracker)

Additional Notes & Suggestions: Core authentication flow works for valid and invalid credentials. Prioritize fixing required-field validation and "Remember me" behavior before release. Explore password visibility toggle and keyboard navigation on mobile viewports in a follow-up session. Password reset and account lockout flows were not tested and should be chartered separately.
```
