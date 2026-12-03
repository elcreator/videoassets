# aSocialAuth in action

Recorded in a real Evolution CMS 3.5.12 with Playwright. Steam is followed to its own sign-in page and no further. Google and GitHub carry dummy client ids and appear only as buttons. **Demo ID** and **Demo Chat** are local mock OAuth 2 providers, configured as `custom_providers`. Mail goes to a local Mailpit inbox.

### 1. The sign-in widget
`[[aSocialAuthLogin]]` puts e-mail/password sign-in and every enabled provider into one widget. Steam needs no credentials, so the clip follows it to Steam's own page.

[![The sign-in widget](01-sign-in-widget.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aSocial/01-sign-in-widget.mp4)

### 2. Registration
`[[aSocialAuthLogin? &form=`register`]]` opens on the registration form. Registration is opt-in through `credentials.register`.

[![Registration](02-register.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aSocial/02-register.mp4)

### 3. Signing in, and a wrong password
A mistyped password brings the widget back with the error. An e-mail address or a username both sign in.

[![Sign in and wrong password](03-sign-in-and-wrong-password.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aSocial/03-sign-in-and-wrong-password.mp4)

### 4. Modal mode
`&mode=`modal` &trigger=`…`` puts the same widget in a native `<dialog>` behind a button.

[![Modal mode](04-modal-mode.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aSocial/04-modal-mode.mp4)

### 5. Provider buttons only, and a social sign-up
`[[aSocialAuthButtons]]` renders only the buttons. A first sign-in through the local mock provider creates the account from the provider profile.

[![Buttons only and social sign-up](05-buttons-only-social-sign-up.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aSocial/05-buttons-only-social-sign-up.mp4)

### 6. E-mail and password only
`[[aSocialAuthCredentials]]` renders only the credential forms.

[![Credentials only](06-credentials-only.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aSocial/06-credentials-only.mp4)

### 7. Password recovery
The visitor requests a link, the mail arrives, and they set a new password on the `reset_path` page that carries `[[aSocialAuthCredentials? &form=`reset`]]`.

[![Recover and reset password](07-recover-and-reset-password.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aSocial/07-recover-and-reset-password.mp4)

### 8. Linked accounts
`[[aSocialAuthIdentities]]` connects a second provider to the same account and disconnects it again. The last identity cannot be removed.

[![Linked accounts](08-linked-accounts.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aSocial/08-linked-accounts.mp4)

### 9. Adding and proving an e-mail address
An account whose provider returned no e-mail holds a `@social.invalid` placeholder. The address the owner adds reaches the account only after they follow the confirmation link.

[![Add and verify e-mail](09-add-and-verify-email.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aSocial/09-add-and-verify-email.mp4)

### 10. Signing in to the manager
The manager login page gets the same buttons. With `context = auto`, a flow started there opens a manager session.

[![Manager login button](10-manager-login-button.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aSocial/10-manager-login-button.mp4)

### 11. Two-step verification in the login pipeline
A pipe in `cms.auth.pipeline` throws `ChallengeRequiredException`. The challenge page then finishes the sign-in with `SocialAuth::completePendingLogin()`. The clip uses a demo pipe with a fixed code.

[![Two-factor challenge](11-two-factor-challenge.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aSocial/11-two-factor-challenge.mp4)

### 12. Events
`OnSocialAuthLogin`, `OnSocialAuthLink` and `OnSocialAuthUnlink` reach ordinary plugins. A demo listener writes them to the event log.

[![Events and event log](12-events-and-event-log.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aSocial/12-events-and-event-log.mp4)

### 13. Promoting a social account
Promotion goes through the core as usual. When the account has no reachable e-mail address, a warning lands in the event log.

[![Manager role warning](13-manager-role-warning.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aSocial/13-manager-role-warning.mp4)

### 14. Configurable URLs
Change the route prefix and patterns, and the sign-in and callback URLs follow.

[![URL prefix](14-url-prefix.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aSocial/14-url-prefix.mp4)

### 15. Styling
Every colour is an `--asa-*` custom property and every element has a stable class, so a retint is a few declarations.

[![Styling](15-styling.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aSocial/15-styling.mp4)

### 16. Optional packages
`php artisan asocialauth:packages` lists the optional features and installs their packages (Google One Tap needs `firebase/php-jwt`).

[![Packages command](16-packages-command.webp)](https://raw.githubusercontent.com/elcreator/videoassets/main/aSocial/16-packages-command.mp4)

## Screenshots

![The sign-in widget](screenshots/01-sign-in-widget.png)

![Wrong-password message](screenshots/02-wrong-password.png)

![The widget in a modal dialog](screenshots/03-modal.png)

![Password reset mail in the local Mailpit inbox](screenshots/04-reset-mail.png)

![Linked accounts on the profile page](screenshots/05-linked-accounts.png)

![Provider buttons on the manager login page](screenshots/06-manager-login.png)

![Two-step verification challenge](screenshots/07-two-factor.png)

![The demo listener's event log entry](screenshots/08-event-log.png)

See [COVERAGE.md](COVERAGE.md) for which clip shows each feature, what could not be recorded, and the bugs found while recording.
