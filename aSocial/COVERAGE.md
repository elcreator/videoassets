# aSocialAuth: coverage of the demo clips

Each feature and usage named in the plugin's `README.md` is listed below, with the clip that shows it or the reason no clip does.

Where the clips were recorded: Evolution CMS 3.5.12 (artisan reports 3.5.11), from the plugin's own `ci/compose.yaml` `serve` stack on PHP 8.4 with sqlite. The demo site's pages carry the snippets.

The demo uses no real OAuth credentials:
- **Steam** (OpenID 2.0) needs none. Clips follow it to Steam's own sign-in page and stop there.
- **Google** and **GitHub** have dummy client ids. They appear only as buttons and are never clicked.
- **Demo ID** and **Demo Chat** are local mock OAuth 2 providers written for this demo. They are a `custom_providers` entry whose adapter is a small `Hybridauth\Adapter\OAuth2` subclass. The browser leg goes to `/demo-idp/authorize.php` and the token/userinfo leg to a second `php -S` inside the container. Every caption that uses them says "local mock".
- Mail goes to a local Mailpit container over SMTP.

## The widget

| Usage | Clip |
|---|---|
| `[[aSocialAuthLogin]]` inline: forms plus provider buttons | 01-sign-in-widget, 03-sign-in-and-wrong-password |
| `[[aSocialAuthLogin? &mode=`modal` &trigger=`…`]]` | 04-modal-mode (open, close with ×, sign in from the dialog) |
| `[[aSocialAuthLogin? &form=`register`]]` | 02-register |
| `[[aSocialAuthButtons]]` | 05-buttons-only-social-sign-up |
| `[[aSocialAuthCredentials]]` | 06-credentials-only |
| `[[aSocialAuthCredentials? &form=`reset`]]` on the `reset_path` page | 07-recover-and-reset-password |
| `[[aSocialAuthIdentities]]` on a profile page | 08-linked-accounts, 09-add-and-verify-email, 10-manager-login-button |
| `[!aSocialAuthOneTap!]` / One Tap prompt | Not recorded: needs a real Google client id and a signed-in Google account. Verified only that, once `firebase/php-jwt` is installed and `one_tap.enabled` is set, the page emits the prompt script with the client id, nonce and CSRF token. The demo then stops at Google's boundary. |
| `&return=` | 08 and 09: the identities widget carries `&return=`, so connect, disconnect and the e-mail claim all come back to the profile page |
| `&class=` | 15-styling (`&class=`brand``) |
| `&credentials=` / `&providers=` / `&onetap=` | Shown through the alias snippets in 05 and 06, which set these flags. Not called directly. |
| Modal is progressive (inline without JS) | Mentioned in a caption in 04. Not recorded with JS off. |

## Accounts and sign-in

| Feature | Clip |
|---|---|
| Register with e-mail and password | 02-register. Ends on "Your account has been created." The automatic sign-in afterwards fails on this core (see the bug section below). |
| Sign in with e-mail **or** username (`login_field` = both) | 03-sign-in-and-wrong-password |
| Wrong-password message | 03-sign-in-and-wrong-password |
| Recover → reset mail → `reset_path` page → new password | 07-recover-and-reset-password (mail in Mailpit) |
| Recovery answers the same whether or not the address has an account | 07 (caption at the success message) |
| Social sign-up from a provider profile with a verified e-mail | 05-buttons-only-social-sign-up (Carol, local mock) |
| One account, many identities: connect a second provider | 08-linked-accounts (Demo ID plus Demo Chat, both local mocks) |
| Disconnect (CSRF POST, confirm) | 08-linked-accounts |
| The last identity cannot be removed (`allow_unlink_last` = false) | 08-linked-accounts (disabled Disconnect button) |
| Registration without an e-mail → `@social.invalid` placeholder | 09-add-and-verify-email. The account was created by a real Demo ID round trip **before** the clip and then marked verified directly in the database, because the core refuses to sign in unverified users (see the bug section). In 08 a caption says Alex "signed up earlier"; 09 opens with Alex signing in to that same account through Demo ID. |
| Add an address later, confirmation link, address written only on confirmation | 09-add-and-verify-email |
| Matching an identity to an existing user by verified e-mail (`match_by_email`) | Not recorded separately. Covered by the plugin's unit tests. |
| An identity already linked to someone else is refused | Not recorded. Covered by the plugin's unit tests. |
| Giving a social user manager rights, and the warning for a placeholder address | 13-manager-role-warning |
| `Promotion::canBecomeManager()` | API only. Not recordable in a UI. |

## Manager, context, routes, styling

| Feature | Clip |
|---|---|
| Sign-in buttons on the manager login page | 10-manager-login-button |
| `context` = `auto`: a flow started on the manager login page opens a manager session | 10-manager-login-button (admin signs in to the manager via Demo ID) |
| Role 0 refused for manager sign-in | Caption only in 10. Not exercised. |
| Configurable URL prefix and patterns (`auth`, `in/{provider}`, `in/{provider}/back`) | 14-url-prefix. The prefix is switched for the clip and restored afterwards. A full round trip runs through `/auth/in/demoid/back`. |
| Styling with `--asa-*` custom properties | 15-styling (packaged and retinted widgets side by side) |
| `.asocialauth__btn--{slug}` per-provider classes | 15-styling (Google border) |
| `ASOCIALAUTH_INLINE_STYLES=false` | Not recorded: it removes the packaged CSS and the widget renders as unstyled markup. |
| `ui.views` override, `vendor:publish` tags (config, views, lang) | Not recorded: file-level configuration with nothing to show in a browser. The config used by the demo is itself the published `core/custom/config/cms/settings/aSocialAuth.php`. |
| Languages | Not recorded: the demo manager runs in English. |

## Login pipeline and events

| Feature | Clip |
|---|---|
| Social sign-ins go through `cms.auth.pipeline` | 11-two-factor-challenge |
| `ChallengeRequiredException` → challenge page → `SocialAuth::completePendingLogin()` | 11-two-factor-challenge. A demo pipe accepts the fixed code 123456 as a stand-in for TOTP. The challenge page is a small demo snippet. |
| `social` / `social_provider` markers for pipes (captcha example) | Used by the demo pipe in 11. The captcha variant is not recorded. |
| Events `OnSocialAuthLogin`, `OnSocialAuthLink`, `OnSocialAuthUnlink` (plus `OnSocialAuthEmailVerified`) | 12-events-and-event-log: a demo plugin subscribes to all four, and System Events shows its `OnSocialAuthLogin` entry for a social sign-up (provider, user id, `created: true`). Link, unlink and e-mail confirmation were checked to log the same way. Only the sign-in entry is opened on screen. |
| Package's own event-log entries | 13-manager-role-warning opens the promotion warning. The same list also holds the package's entries from Alex's sign-up before the clip: "Created user …" and the refused sign-in from bug 1. |

## Commands and packages

| Feature | Clip |
|---|---|
| `php artisan asocialauth:packages` (list) | 16-packages-command |
| `php artisan asocialauth:packages --install=onetap` | 16-packages-command. Real output, captured from the container and replayed on a terminal-styled page. |
| `php artisan migrate` | Not recorded: run by the stack build. The tables `social_providers`, `social_accounts` and `social_email_verifications` exist. |

## Not recordable

- **Real OAuth providers** (Google, Facebook, LinkedIn, X, Telegram, GitHub, Discord, Apple, …) need OAuth apps and secrets. The demo shows their buttons, plus Steam up to the provider's page.
- **Apple / `form_post` and `SESSION_SAME_SITE=none`** need HTTPS and an Apple developer account.
- **Worker mode (FrankenPHP, Evolution 3.6)** has nothing visible to show; the behaviour is identical to a classic request.
- **Security notes** (open-redirect filtering, CSRF middleware, Referer host check, 404 when disabled) are behaviour without UI. Two related issues turned up while recording; see below.

## Bugs found while recording

1. **Accounts created by the plugin with `verified = 0` cannot sign in on this core.** Evolution's `UserLogin::validateAuth()` refuses every user whose `verified != 1` with "User verification required!" (`core/vendor/evolutioncms-services/user-manager/src/Services/Users/UserLogin.php:202`, user-manager 1.0.15, the same version in 3.6.x). The plugin creates:
   - password registrations with `'verified' => 0` (`src/Support/Credentials.php:138`);
   - social sign-ups without a provider-verified e-mail with `'verified' => 0` (`src/Support/UserResolver.php:254`).

   As a result, a self-registered user can never sign in, and the first social sign-up from Telegram, Steam or any provider that returns no verified e-mail creates the account and is then refused. `CredentialsController::register()` (`src/Http/Controllers/CredentialsController.php:101`) swallows the refused automatic sign-in and reports "Your account has been created." The distinct "User verification required!" message also tells a visitor that an account exists, which contradicts the README's promise of no account enumeration.
2. **The return to the form page is broken by HTML-escaped Referer.** The core's `protect.inc.php` HTML-escapes `$_SERVER['HTTP_REFERER']`. `Config::refererPath()` (`src/Support/Config.php:139`) uses that value as-is, so a form posted from `/index.php?id=1&form=recover` redirects to `/index.php?id=1&amp;form=recover`.
3. **Form-switch links lose the page on sites without friendly URLs.** `views/partials/credentials.blade.php:23` (the `$switch` closure) builds the "Forgot your password?" and "Create an account" links as a bare `?form=…`. On `index.php?id=N` that drops `id`, so the links land on the site start page. The demo places the main widget on the start page for this reason.
4. **`OnSocialAuthLogin` is not fired** when a sign-in completes through `SocialAuth::completePendingLogin()` after a challenge. Only the callback controller fires it (`src/Http/Controllers/SocialController.php:163`).
