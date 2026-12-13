# Finskool

Flutter app on clean architecture: bloc + freezed + injectable + go_router.
Flutter 3.47 / Dart 3.13.

## Commands

```bash
flutter pub get
dart run build_runner build     # after ANY freezed / injectable change
flutter analyze                 # must stay at zero errors
flutter run
```

`build_runner` lives in `dev_dependencies`. `--delete-conflicting-outputs` is
removed in this version — it is accepted but ignored.

## Layers

Dependencies point inward. `presentation` → `domain` ← `data`.

```
lib/src/
  data/
    datasource/       remote + local sources
    repository/       repository IMPLEMENTATIONS
  domain/
    repository/       abstract repository contracts
    usecases/         one class, one operation
    model/            API models
  presentation/
    bloc/<feature>/<subfeature>/
    pages/<feature>/<subfeature>/
  comman/             shared widgets + methods + enums + failures
  utilities/          theme, router, logger, storage, extensions
  injections/         get_it + injectable wiring
```

`data/` and `domain/` are real: auth, the feed and communities all run the
full datasource → repository → usecase chain through them. (Older notes in
this file called them empty scaffolding — they aren't any more.)

## Rules

**Files stay under ~100 lines.** When a page grows, extract widgets into a
local `widgets/` folder beside it, or into `comman/widgets/` when shared. Do
not let a file sprawl.

**Models are plain classes.** Hand-written `fromJson` / `toJson`. Freezed is
for bloc events and state **only** — never for API models.

**Never hardcode a `Color` or `TextStyle` in a widget.** Read from
`Theme.of(context)`, `Theme.of(context).colorScheme`, or `context.gradients`.
If a value is missing from the theme, add it to the theme.

## Bloc pattern

One folder per sub-feature, containing three files plus generated output:

```
bloc/authentication/login_form/
  login_form_bloc.dart          # the library
  login_form_event.dart         # part of the bloc
  login_form_state.dart         # part of the bloc
  login_form_bloc.freezed.dart  # generated
```

The bloc file declares the parts in this order:

```dart
part 'x_event.dart';
part 'x_state.dart';
part 'x_bloc.freezed.dart';
```

Conventions in use:
- Annotate the bloc `@singleton` (injectable), then register it in the
  `MultiBlocProvider` in `main.dart` via `locator<T>()`.
- One `on<XEvent>` catching the union type, dispatching through
  `await event.map(...)` — not one handler per variant.
- State is either a freezed union (`.initial()` / `.loading()` / …) or a single
  data class with `copyWith` carrying `RequestState` + `message`. Both appear
  in the codebase; match whichever the neighbouring bloc uses.

`RequestState` (`comman/enum.dart`) has `isEmpty` / `isLoading` / `isLoaded` /
`isError` getters — use those rather than comparing enum values.

Note the existing folder is spelled `sing_up_form` (typo). Leave it unless
renaming is the actual task.

### Bloc granularity — one bloc per responsibility

Give each distinct responsibility its own singleton bloc rather than
merging unrelated state onto one screen's bloc just because it's on one
screen. E.g. the Feed tab uses three: `BottomNavBloc` (which tab is
selected), `FeedBloc` (the post list + reaction state), `FeedFilterBloc`
(the search text) — search state and post data are
different responsibilities even though they render on the same screen.
Screens combine multiple blocs' states in the widget layer (nested
`BlocBuilder`s); blocs don't talk to each other directly.

**Not everything is a bloc.** Transient gesture/animation-only UI state —
which icon a long-press reaction picker is currently hovering, a
scroll-driven app-bar hide/show — has no app-state meaning and stays as
local widget state (`ValueNotifier`, `AnimationController`, plain fields on
a controller object), not bloc state. A bloc models business/app state;
don't "fix" one of these into a bloc later just for consistency.

### Form validation

Use `comman/validators.dart` (`Validators.email`, `.required`, `.password`,
`.confirmPassword`, `.phone`) rather than inlining regex/length checks in a
bloc. Convention: validate on submit (not on every keystroke), store the
per-field error as a nullable `String?` on the state, and clear that field's
error on its own `*Changed` event. See `sign_up_form_validation.dart` for the
pattern of moving multi-field validation into an `extension on <State>` when
inlining it would push the bloc file over the line-length rule.

## Networking / API integration

The contract lives in `docs/auth_api_doc.md`. **Auth is fully wired to the
real backend**, and so is the **feed** (posts + reactions — see "Feed /
Dashboard"). Only the communities catalog is still mocked.

**Mobile auth is cookie-based, not a Bearer token.** `POST /auth/mobile/login`
returns no token — it sets an httpOnly `mobile_session_id` cookie, and that
cookie *is* the credential. `data/api/session_interceptor.dart` is the entire
session mechanism: it lifts the cookie off `Set-Cookie`, persists the opaque
value via `SharedPreferenceHelper`, and replays it as a `Cookie` header on
every later request. Consequences worth remembering:

- **There is no refresh/rotation step.** Don't add one; the cookie is valid
  (400-day `maxAge`) until logout or a login elsewhere.
- **One active session per account** — a login on another device invalidates
  this one, which arrives as `401 SESSION_INVALIDATED`. The interceptor drops
  the dead cookie when it sees that, so the app self-corrects.
- No `cookie_jar`/`path_provider` dependency was added on purpose: a
  `PersistCookieJar` needs async init, which would flip the generated
  `configureDependencies()` to `Future<void>`.

`data/api/api.dart` is the **single registry of every endpoint**. New modules
append their constants there rather than scattering path strings through
datasources. Its `baseUrl` switches with `--dart-define=API_ENV=local`,
defaulting to production.

`data/api/api_client.dart` owns the one `Dio` and unwraps the envelope every
endpoint shares (`{success, data, message, code, errors}`), returning `data`
or throwing `ApiException`. It sets **`validateStatus: (s) => s < 500`** on
purpose — without it, documented 4xx bodies become opaque `DioException`s and
the `code` field (`OTP_INVALID`, `EMAIL_TAKEN`, `NOT_REGISTERED`) never
reaches the UI. Don't "tidy" that away.

The chain is datasource → repository → usecase, and the layer boundary is a
rule: **everything below the repository throws; everything above gets an
`Either<Failure, T>`.** Repositories are one-liners wrapping
`handleErrors` (`comman/error_handler.dart`), which maps `ApiException` onto
`ServerFailure`/`ValidationFailure`. A `422` becomes a `ValidationFailure`
carrying per-field messages, which each bloc drops onto its own
`emailError`/`phoneError`/… slots instead of one generic snackbar.

**The backend owns all failure copy.** `ApiException.message` is passed to
the user **verbatim** — there is deliberately no client-side code-to-copy
mapping. A `messageForCode` switch used to rewrite known codes
(`SUBSCRIPTION_REQUIRED`, `SESSION_INVALIDATED`, `OTP_INVALID`, …) into
local wording; it was **removed on purpose**, so don't reintroduce one. If a
failure message reads badly, fix it on the backend rather than overriding it
here. `code` is still preserved on the failure, because the UI branches on
it.

The only locally-worded failures left are the ones where no server message
exists at all, and they must stay: `_dioMessage` (timeout, DNS, TLS, a 5xx
with no body), `SocketException` → "No internet connection.", and
`api_envelope.dart`'s last-resort string for a response that omits
`message` entirely. Local **form validation** copy (`comman/validators.dart`)
is unrelated to this and stays as it is.

Blocs take usecases by constructor injection, so **any bloc change needs
`dart run build_runner build`** — the generated registrations are no longer
zero-arg. Related: `main()` must `await SharedPreferenceHelper().init()`
**before** `configureDependencies()`, because `gh.singleton` is eager and
builds the whole bloc → usecase → repository → `ApiClient` graph on the spot.

**Navigation is gated on real responses.** The old "dispatch and navigate in
the same call" pattern is gone; `pages/authentication/widgets/
auth_form_listener.dart` wraps each form, navigating only on
`RequestState.loaded` and showing the server's message on `isError`. Its
`isMine` predicate exists because the four password-reset screens share one
bloc *and* stay mounted on the stack — without it, finishing step 3 would
re-fire step 1's listener.

`test/auth_api_smoke_test.dart` hits the live API (tagged `network`; it needs
`HttpOverrides.global = null`, since `flutter_test` blocks real requests).
Exclude it with `flutter test --exclude-tags network`.

**Google and Apple sign-in are wired to the real backend** — see "Sign in with
Google / Apple" below (contract: `social-logins.md`).

## Authentication screens

`presentation/pages/authentication/` — `login/` and `signup/` are two states
of one tab-switch screen (see `widgets/auth_tab_switch.dart`), matching the
Figma design. Shared pieces live in `widgets/`: `AuthHeader` (gradient hero),
`AuthCard` (animated entrance sheet), `AuthTextField`, `PhoneField`,
`GoogleAuthButton`, `AuthDivider`, `MemberHintCard`, `AuthSwitchPrompt`.
`login_form.dart` / `signup_form.dart` wire `LoginFormBloc` /
`SignUpFormBloc` + `SocialAuthBloc` (via `SocialAuthButtons`). Splash now routes to `/login` after
its delay (`AuthenticatorWatcherBloc` still doesn't resolve auth state — see
Known gaps).

Field-label icons (`AuthFieldIcons.person/mail/phone/lock`) are the exact
SVGs exported from Figma, not Material `IconData` — `FieldLabel` renders
them via `flutter_svg` with a `colorFilter` tint. When a screen needs a new
field icon, export the exact asset from Figma (`get_design_context` on that
node) rather than substituting a Material icon that merely looks similar.

`PhoneField`'s country code is a real, working picker (`CountryCodeChip` +
`showCountryPicker`), not a hardcoded "+91" — `comman/country_codes.dart`
holds the `Country` list (dial code, flag, expected digit count), and
`Validators.phone(value, expectedDigits: ...)` validates against whichever
country is currently selected in `SignUpFormState.countryCode`. When adding
a phone field elsewhere, reuse this pattern rather than hardcoding a
country or a fixed digit length.

When wrapping a `TextField` with your own border (see `PhoneField`'s
borderless inner field next to the country chip), you must null out
`enabledBorder`/`focusedBorder`/`errorBorder`/`focusedErrorBorder`/
`disabledBorder` individually — the global input theme defines those
per-state, and they override a plain `border: InputBorder.none`.

### Password reset flow

Four **separate screens** (not an in-place tab switch, unlike Login/Sign up)
sharing one bloc: `pages/authentication/reset_password/` →
`verify_reset_code/` → `new_password/` → `password_reset_success/`, routed
at `/reset-password`, `/reset-password/verify`, `/reset-password/new`,
`/reset-password/success`. `PasswordResetBloc` (singleton, like the other
auth blocs) carries `email`/`code`/`newPassword` across all four screens —
each screen just reads the same bloc instance rather than passing data
through route params.

All three steps are wired to the real API and **navigation is gated** on the
response (see "Networking / API integration"). The bloc carries one extra
field for it: `cypher`, the single-use token `forgot-password/verify-otp`
returns and `forgot-password/reset` spends. That token is consumed **even
when the reset fails**, so a failure clears it and the user must fetch a
fresh code — never retry the same cypher.

`PasswordResetState.step` exists because all four screens share this bloc and
all stay mounted, so each screen's listener sees every state change;
`AuthFormListener`'s `isMine` filters on it. Also note `forgot-password`
answers 200 whether or not the email exists (deliberate anti-enumeration), so
don't word that screen's success as confirmation an email was sent.

The resend-code countdown runs on a `Timer.periodic` owned by the bloc
(cancelled in `close()`) — the one bloc in this app that manages its own
timer; a `tick()` event drives the countdown so the timer never touches
`emit` outside an event handler.

The success screen is deliberately **plain white**, not the gradient
`AuthHeader` — check Figma per-screen rather than assuming every auth
screen shares the same chrome.

`AuthHeader`'s subtitle takes `subtitleSpans: List<TextSpan>` (built via
`authSpan(text, {bool bold, int? weight})`), not a `subtitle`/`emphasis`
string pair — several of these screens bold text mid-sentence, not just a
trailing clause, so build whatever run pattern the copy actually needs.

### Signup verification flow

After "Send Verification Code" on the sign-up form: `verify_phone/` →
`signup_success/`, routed at `/signup/verify-phone` and `/signup/success`.

**`verify_email/` is intentionally unrouted.** The backend has exactly one
signup OTP step (`POST /auth/mobile/verify-otp`, delivered by email as an
explicit stand-in for WhatsApp), so a second verification screen has nothing
to call. Its files and route constants stay on disk for when a genuine second
channel exists — don't delete them, and don't re-add the `GoRoute` without a
matching endpoint. `SignupVerificationBloc` still carries the email-channel
events for the same reason; they're local-validation only.

`SignUpFormBloc` holds the `userId` returned by `/register`, and
`signup_form.dart` hands it to `SignupVerificationEvent.prefill` **after** the
call succeeds — registration is a real round-trip now, so the form waits
rather than navigating in the same breath. `sendPhoneCode` no longer sends
anything (`/register` already did); it only starts the resend countdown. A
`429 OTP_COOLDOWN` on resend surfaces the server's "N seconds remain" message
and deliberately leaves the countdown alone.

Verifying the OTP does **not** create a session — the API says so explicitly.
`verify_phone_form.dart` therefore dispatches
`LoginFormEvent.loginWith(email, password)` (reading both from
`SignUpFormBloc`) on success, so `/dashboard` lands with a live cookie. That
combines two blocs **in the widget layer**, matching the rest of the app; the
blocs never talk to each other.

**`SignupVerificationState.isBackedByApi` / `isFromSocial` are now legacy.**
The social flow no longer goes through `verify_phone/` (it has its own code
screen, below), so nothing reaches the `userId == null` branch any more; the
mock Google path that needed it is gone. They are dead and can be deleted along
with `SignUpFormEvent.isFromSocial`.

**`verify_phone/` is one screen,
not two** — per Figma, the WhatsApp number confirmation (inline icon + number
+ "Change" link, no bordered field, no separate label) and the 6-digit OTP
entry live on the same screen, not a "confirm number" screen followed by a
separate "enter code" screen. Don't split it back out.

One singleton `SignupVerificationBloc` carries both channels' state
(`phoneCode`/`emailCode`, independent `phoneResendSeconds`/
`emailResendSeconds` each backed by their own `Timer.periodic`) — same
pattern as `PasswordResetBloc`, just two of everything since there are two
channels to verify. The signup form's submit button calls
`SignupVerificationEvent.prefill(...)` **and** `sendPhoneCode()` (which
starts the resend timer) right before pushing — the code is sent
immediately on arrival since there's no separate "send" button on this
screen — rather than the verification screens reading `SignUpFormBloc`
directly, keeping the flow able to run standalone from the Google path too.

**`verify_email/` has no Figma source** — Figma only designed the WhatsApp
pair. It's built to reuse the exact chrome (`AuthHeader`, `AuthCard`,
`OtpBoxes`, `ResendCodeRow`) already pixel-matched for the password-reset
email-code screen, since a signup flow that verifies a phone but not the
email it was created with isn't standard. If Figma adds this screen later,
diff against it rather than assuming the current copy is final.

`ResendCodeRow` and `ChangeLinkRow` (the "Wrong X? Change it" line) live in
`widgets/` and are shared across the password-reset and signup-verification
flows — don't fork per-flow copies; pass the question/label text in.

### Sign in with Google / Apple

Contract: `social-logins.md`, base `/auth/mobile/social/*`. The provider's
button gives the app an **ID token**; the server decides what happens next, so
the screens follow `SocialAuthState.step`, not the order of taps:

| `POST /social/login` answers | Step | Screen |
|---|---|---|
| `logged_in` | `done` | straight to `/dashboard` (cookie set, same body as a password login) |
| `link_required` (an account with this email exists) | `linkRequired` | `social_link/` — that account's password → `POST /social/link` |
| `phone_required` (new member, or one an admin added) | `phoneRequired` | `google_last_step/` ("One last step", provider-agnostic despite the name) → `POST /social/phone` |
| — after the phone | `codeSent` | `social_verify/` — WhatsApp code → `POST /social/verify-otp` → logged in, **no success page** |

**`SocialAuthBloc`** (`@singleton`, one bloc across all four screens like
`PasswordResetBloc`; handlers split into `social_auth_steps.dart`) replaced
`GoogleSigninBloc`. It holds the provider's tokens in memory only and is wiped
by `reset` — dispatched when a flow finishes and by the shell's `_forgetSession`.
`SocialAuthListener` (wrapping `AuthScreen`, which stays mounted underneath)
is the **only** place that navigates and shows the snackbar, so no step shows an
error twice. Pushes are keyed on the step *transition*: `_sendCode` steps back
to `phoneRequired` while sending, so "Change number → send again" re-opens the
code screen and never stacks a second phone screen (pinned by
`social_auth_listener_test.dart`).

* **Nonce, per sign-in.** The server rejects a token without the nonce it was
  sent. `google_sign_in` v7 only takes a nonce at `initialize`, which it says
  to call **exactly once** — that would pin one nonce for the app's life. So
  `PlatformSocialCredentialSource` talks to `GoogleSignInPlatform` directly
  (`google_sign_in_platform_interface` is a direct dependency for this), whose
  `init` just stores the parameters. Apple gets `sha256(raw)`; the server always
  gets `raw`. Don't "simplify" this back to `GoogleSignIn.instance.authenticate()`
  — the facade was never initialised in this app anyway, so the old button could
  not have worked.
* **The Web client ID is the audience** (`SocialConfig.googleWebClientId`,
  `--dart-define=GOOGLE_WEB_CLIENT_ID`). Android and iOS client IDs identify the
  app to Google and live in the platform files; the server only knows the Web
  one. The plugin is signed out right after the token is taken, so the next tap
  shows the account chooser (this also replaced the `GoogleSignIn.instance
  .signOut()` in `AuthenticatorWatcherBloc`).
* **Apple is iPhone-only** (`SocialAuthButtons` hides it elsewhere): Android
  would need a Services ID and a web flow. The button is our own
  `AppleAuthButton`, an `OutlinedButton` with a solid `onSurface` fill — **not**
  the package's `SignInWithAppleButton`, whose label is hard-wired to ~43% of
  the button height and read as far larger than Google's. Built on the same
  base as `GoogleAuthButton` (and with the same 18px glyph) so the two are the
  same height; it still uses Apple's logo and an approved title. The name arrives **once, outside the token**, so it is
  sent as `fullName` on the first login; if the server still has no name the
  phone step asks for it (`NAME_REQUIRED` too).
* **Inline vs snackbar.** Errors with a field of their own (wrong link
  password, wrong/expired/locked code, `NAME_REQUIRED`, a 422 phone) are drawn
  under it with `message: ''`; the rest are the server's words verbatim. A closed
  provider sheet is `CancelledFailure` — silent. `SOCIAL_STEP_EXPIRED`,
  `SOCIAL_LINK_LOCKED` and `SOCIAL_TOKEN_INVALID` close the step for good: the
  bloc emits `restart` and the listener goes back to login.
* **Resend** reuses `POST /auth/mobile/resend-otp` with the `otpToken` as the
  `userId` (60 s wait, bloc-owned `Timer.periodic`; a `429 OTP_COOLDOWN` shows
  the server's message and leaves the countdown alone).
* **Logged-in side effects** are shared with password login:
  `AuthRepository.adoptSession` caches the user and auto-selects a lone
  community. The tokens (`idToken`, `signupToken`, `linkToken`, `otpToken`) are
  redacted from logs like a password.
* **There is no "connect Google/Apple" in the Profile.** It was built
  (`POST /auth/mobile/me/social/link`, a `SocialConnectBloc` and Account rows) and
  then **removed on request** — Figma's Profile has no such rows. Don't re-add it
  without a design. `409 ALREADY_REGISTERED` still sends the member back to login
  with the server's explanation (it is in `_restartCodes`). `UserModel.
  linkedProviders` is still parsed from `/me` but nothing reads it.
* **`404 SOCIAL_LOGIN_DISABLED` hides the buttons.** There is no status endpoint,
  so the only way to learn the server has it off is a tap: the snackbar says so
  once and `SocialAuthState.unavailable` is set, after which `SocialAuthSection`
  (the "Or" divider **and** the buttons) renders nothing. The flag is about the
  server, not the member, so it **survives `reset` and sign-out** (`_fresh()`
  carries it) and is re-learned on the next launch. The code screen also says how
  long the code is good for (`otpExpiresInSeconds`, 600 → "10 minutes").
* **Account deletion is an email request, not an in-app delete.** Profile →
  Account → **Delete account** (`/profile/delete-account`, `DeleteAccountScreen`)
  shows what the Privacy policy and Terms say happens (personal data deleted;
  KYC / subscription / communication records kept per SEBI; payments final), asks
  to confirm, then opens a `mailto:` to support@finskool21.com prefilled with the
  member's name, email and phone (`delete_account_request.dart`). With **no email app** (an emulator
  has none) `tryOpenExternal` returns false and the screen copies the support address
  and says so, instead of the generic "Could not open that."; the manifest's
  `<queries>` carries a `SENDTO mailto` entry so a real Android 11+ phone can find
  its mail app. It exists
  because the compliance PDF promises "Profile > Delete account" and gives **no
  steps or endpoint**; there is no delete API in `docs/` or the spec. **Apple's
  rule (5.1.1(v)) wants deletion startable in-app, and "write an email" may not
  pass review** — if it is rejected, the fix is a backend delete endpoint, then a
  `DeleteAccount` usecase here with the same screen and confirm dialog. **Not
  built:** sending the optional `deviceId` / `appVersion` metadata.
  The buttons are shown until the server says it is off. Pinned by
  `social_auth_test`.
* **iOS: the Google SDK crashes the app unless it has a client ID — and
  `GoogleService-Info.plist` can't be relied on for it.** The file is in
  `ios/Runner/` but **not in the Xcode project** (0 references in
  `project.pbxproj`; it is absent from the built `Runner.app`), so the plugin
  found no `CLIENT_ID` and `-[GIDSignIn signInWithOptions:]` threw an uncaught
  `NSException` ("No active configuration") the instant the button was tapped.
  Fixed in code: `SocialConfig.googleIosClientId` is passed as `clientId` on iOS
  only (never on Android), and `Info.plist` carries the matching URL scheme
  (`CFBundleURLTypes` = `REVERSED_CLIENT_ID`) the SDK also insists on. Change
  both together if the iOS client changes. A side effect worth knowing:
  `Firebase.initializeApp()` also reads that plist, so on iOS it fails (caught,
  "Push disabled") until the file is added to the Runner target in Xcode.
* **Other platform setup the code can't do:** the SHA-1 of every signing key on
  the Android OAuth client (debug, upload, Play App Signing), and the *Sign in
  with Apple* capability in Xcode (Signing & Capabilities) and on the App ID.
  Verified on the iOS simulator up to Google's consent prompt; not past it.

### Responsive layout (iOS + Android, phone + tablet)

This app ships on both platforms and a range of screen sizes, so:

- **Never hardcode a status-bar or home-indicator inset.** iOS notch/Dynamic
  Island heights, Android status bars, and gesture-nav bars all differ.
  Read `MediaQuery.paddingOf(context).top` / `.bottom` and add it to padding
  yourself when a gradient/background needs to extend behind the system UI
  but the *content* must not sit under it (see `AuthHeader`, `AuthCard`) —
  don't reach for `SafeArea` there, since it would also inset the background
  and cut the gradient short.
- **Cap content width on large screens.** Wrap screen content in
  `Center(child: ConstrainedBox(constraints: BoxConstraints(maxWidth: ...)))`
  (see `AuthScreen`) rather than letting it stretch edge-to-edge on tablets
  or wide Android devices.
- **Use `MediaQuery.sizeOf(context)` / `.orientationOf(context)`** (not the
  deprecated `MediaQuery.of(context).size`) when a layout genuinely needs to
  branch on available space — not as a default for every widget.
- Let system font scaling apply normally; don't set `textScaler` to a fixed
  value to "fix" a layout — fix the layout to tolerate larger text instead.

## Feed / Dashboard

`pages/dashboard/dashboard_shell_screen.dart` hosts the 4 bottom-nav tabs
(Feed / Communities / Services / Profile) behind an `IndexedStack`
driven by `BottomNavBloc` — a flat widget switch, not a go_router
`StatefulShellRoute` (the router elsewhere in this app is flat too;
revisit only if deep-linking to a specific tab becomes a requirement).
`IndexedStack` (not a plain conditional) is what keeps Feed's scroll
position across tab switches. Feed and Communities are fully built;
Performance is no longer a tab (see "Services"), and Profile
is a stub with a real logout (see Known gaps).

Three singleton blocs back the Feed tab (see "Bloc granularity" above for
why they're separate): `BottomNavBloc` (tab selection), `bloc/feed/posts/
FeedBloc` (post list + reaction state), `bloc/feed/filter/FeedFilterBloc`
(the search text). **There are no feed filters**: the filter button, its sheet and
the chip selection were removed on request — only search remains. The shared
`SearchTopBar` still has an optional `onFilterTap`, but no screen passes it.

**The feed is wired to the real API.** `GET /mobile/posts` via
`PostsRemoteDatasource` → `PostsRepository` → four usecases in
`domain/usecases/feed/`. `FeedMockDatasource` is retired but left on disk —
it's the only offline sample of the typed `PostMediaModel` shape.

**The post list now carries `reactionCounts` and `myReaction`** (the backend
added them; the OpenAPI spec doesn't show them). So counts and the user's own
reaction are **exact**, parsed straight out of `FeedPostModel.fromJson`, and
the old per-post count hydration is gone — along with `reactionTotal`, which
only existed to paper over the undercount, and `FeedBloc`'s `AuthRepository`,
which only existed to infer `myReaction` by matching the cached user id
against the reactor rows.

`FeedBloc` still hydrates one thing per post: the **reactor list** (*who*
reacted) for the Reactions sheet, via
`GET /mobile/posts/{id}/reactions?pageSize=50`, fired without `await` so the
cards paint first. `applyReactors` touches nothing but `reactors` — folding
counts back out of those rows would undo exact figures and undercount any
post past 50 reactors. Notes that still apply:

- A write (`PUT`/`DELETE`) answers with counts but **no rows**, so `_write`
  re-runs `_hydrateOne` for that post afterwards. Without it the Reactions
  sheet kept listing whoever had reacted at load time — i.e. nobody, for a
  post whose first reaction is the user's own, which read as "the sheet is
  broken". The sheet's tab counts read `post.reactionCounts` (authoritative)
  rather than folding `post.reactors`, which lag by that one round-trip.
- The sheet still **cannot page**, so it lists at most 50 reactors even on a
  post whose (now exact) count is higher.
- An `int _generation` guard drops responses belonging to a feed that's
  since been replaced, and a `Set<String> _pendingWrites` stops a slow
  hydration from clobbering a reaction the user just made.

Reactions are **optimistic then reconciled**: the bloc patches counts
locally, then replaces them wholesale with the `PUT`/`DELETE` response
(the API omits zero-count types, so replace — never merge), or rolls that
one post back on failure. A failed reaction or a failed extra page keeps
`RequestState.loaded` and raises `FeedState.message` as a snackbar; it
never blanks a feed the user is already reading.

Paging is `page`/`pageSize` (20), with infinite scroll from a local
`ScrollController` in `feed_screen.dart` and a `RefreshIndicator`. Two
guards in `_onScroll` are load-bearing: it returns when `maxScrollExtent`
is 0, and it **clamps** the 600px trigger distance to half the list rather
than subtracting it flat. A plain `maxScrollExtent - 600` goes negative on
any feed shorter than 600px, which made the check true from `pixels: 0`
and fired `loadMore()` on every scroll notification in both directions. It
also repeats the bloc's own `hasMore`/`isLoadingMore` guard, so a feed with
no next page stops dispatching at the source instead of churning one
dropped event per tick. The
endpoint's `date`/`order` params are plumbed through `GetPosts` but have no
UI.

**Pinned posts.** A post carries `pinOrder` (1–3, null = not pinned). The server
sorts pinned posts first, and `FeedPostModel.pinnedFirst` re-asserts it on every
load and every appended page (a **stable** sort — Dart's `List.sort` isn't, and
the unpinned posts must keep the server's order), so a pinned post is on top
however pages arrive. A pinned card shows a teal **Pinned** tag at the far end of
the author row (`PostAuthorRow.pinned`; not in Figma — flag for the designer).
It is the same feed everywhere, so this holds in the Feed tab and inside a
community. Pinned by `test/pinned_posts_test.dart`.

The feed is always scoped to **exactly one community**. `communityId` is
omitted, which asks for the one free community every account is subscribed
to at registration. `FeedEvent.loadFeed({communityId})` carries it for when
a picker exists.

**Video players are mounted only while their post is on screen**
(`widgets/lazy_embed.dart`, via `visibility_detector`) — an autoplay feature
and a bug fix at once. The players are native **platform views**; Flutter
composites those by inserting the native view and painting overlapping
Flutter widgets into overlay layers above it, which goes wrong inside a
scrolling list — a video low in the feed painted straight **over the bottom
navigation bar**. The layout was never at fault (the shell's `Scaffold` has
no `extendBody`), so padding and clipping can't fix it; holding at most one
or two live views, and none at all offscreen, is what keeps it in check.
**If that overlap returns, start here** — raising `_mountAbove`, or going
back to mount-on-tap, are the levers.

Mount at 70% visible, unmount below 40%. The **hysteresis is deliberate**: a
single threshold thrashes a player in and out at the boundary, and every
remount is a fresh page load.

`YoutubeEmbedPlayer` therefore sets `autoPlay: true` — safe because the
widget is never built for a card the viewer can't see — and **`mute: true`,
which is not optional**: webviews refuse unmuted autoplay and the refusal is
silent, so it would read as a broken player. **There is no "tap the
player's own control" for sound** — `youtube_player_flutter` v10's default
controls overlay (play/pause, skip, fullscreen, a seek bar) has no volume
button at all, and `YoutubePlayerParams.showControls` is silently ignored
on mobile (the package always hides YouTube's own native controls in favour
of its own). `YoutubeEmbedPlayer` therefore draws its own small speaker
button, calling the controller's `mute()`/`unMute()` directly — that's the
one and only route to sound. **The button must live in its own overlay, not a
`Stack` beside the player.** On mobile the package draws the WebView inside an
`OverlayPortal`, which paints above every ordinary widget, so a button in a
sibling `Stack` is *underneath the video* and never visible (on iOS and Android
alike — this was the "no mute button" bug). It is a second `OverlayPortal`,
shown 400 ms after mount so it lands above the player's own entry (the later
entry is the upper one), pinned by a `CompositedTransformFollower` to the middle
of the player's right edge, clear of the package's title/speed row, play button
and bottom bar. The follower needs an `Align` above it: overlay children get
*tight* screen-size constraints, which stretched the button into a full-screen
circle. It hides in fullscreen. Like the player's own overlay it isn't clipped
by the scroll viewport, so the existing mount/unmount hysteresis is what keeps
it from floating over the bottom nav. `NativeVideoPlayer` follows the identical
pattern (muted `play()` + its own speaker button driving `setVolume`),
since `video_player` ships with no UI chrome of its own either.

**Sound on YouTube is verified, not assumed.** `_toggleMute` calls `unMute()` +
`setVolume(100)`, waits ~350 ms, and asks the iframe `isMuted`; if the player
quietly refused (the call comes from Flutter, not a tap inside the page, which a
WebView can treat as "no gesture"), it **rebuilds the player unmuted at the same
second** (`startSeconds`) — a player *created* unmuted does start with sound
because both platforms are configured not to demand a tap. A silent-mode iPhone
(ringer switch) still mutes WKWebView audio; that is the OS, not the player.

**Instagram: our own controls, and gestures that reach the page.** Instagram
lays its own UI over the `<video>`, so the native controls were unreachable, and
the carousel's `PageView` swallowed every horizontal drag — no scrubbing.
`EmbedPlayer` now (1) injects a control bar into the page (−10 s, play/pause,
+10 s, a draggable scrubber, mute) — ordinary in-page buttons, so a tap is a real
user gesture and sound can come on — and (2) gives the `WebViewWidget` **Tap and
HorizontalDrag** recognizers so those gestures reach the page while vertical
drags still scroll the feed. Cost: swiping to the next carousel item can't start
on an Instagram embed. The bar's selectors depend on Instagram's page (`video`,
`PlayButton`) and may need updating if it changes.

**Taps on the embed leave the WebView.** "View profile", the caption or the post
itself navigate the page to Instagram's own site, which is a login wall or an
error and can't render in the card — it used to replace the post with "This post
can't be shown". `EmbedPlayer`'s `onNavigationRequest` now lets the first load and
the embed's own sub-frames through, and once the embed has loaded hands any
**main-frame** navigation to the system (`embed_navigation.dart`: the Instagram
app or the browser, http/https/instagram schemes only) and cancels it in the
page. Also `_loaded` makes a late error harmless — only a failure **before** the
first paint blanks the card (the old `_failed || failed` let any later one do it).
**A page can ask to navigate on its own** — after returning from Instagram the
embed re-tried its "open in the app" jump and bounced the member straight out
again, untouched. `OutsideLaunchGuard` (in `embed_navigation.dart`) therefore
cancels every such navigation but only *launches* when a real touch on the embed
came within 1.5 s, the app is foregrounded and 1.5 s past a resume, and nothing
opened in the last 3 s (a double tap opens once). Not reproduced on a device.
Pinned by `test/embed_navigation_test.dart` (the WebView itself can't run under
`flutter_test`); verify on a device by tapping the profile name and the post.

Instagram **cannot be autoplayed unmuted** — its embed exposes no play API to drive
— so its post renders automatically and the video inside still needs a tap.
It also has **no poster frame at all** (the API supplies none, and its embed
URL is not an image), so `_EmbedPoster` falls back to a gradient plate rather
than the flat black rectangle that used to sit there and read as broken.

Note `LazyEmbed`'s placeholder holds a `CircularProgressIndicator`, so a
widget test must not `pumpAndSettle` on it — it never settles.

**Post media comes from three places**, unioned by `FeedPostModel._media`
in that order — images first, then videos:

1. `imageUrls` — a flat list of strings, no type, host-sniffed by
   `PostMediaModel.fromUrl`.
2. **Pictures embedded inline in the HTML `content`**, which is where the
   admin composer actually puts them; a post can have images while
   `imageUrls` is `[]`. Deduped against source 1.
3. **`videos`** — a typed array the OpenAPI spec **does not document** but
   the API does send: `{id, kind, url, embedUrl, externalId, title,
   thumbnailUrl}`. `PostMediaModel.fromVideoJson` parses it. `kind` maps
   `youtube`/`instagram` onto their types; anything else falls to
   `looksLikeVideoFile` on the playable URL — a raw file (`.mp4`/`.mov`/
   `.m4v`/`.webm`/`.mkv`, query string and all) is `nativeVideo`, an embed
   *page* (Vimeo and the like) is `videoEmbed` and still goes to the
   WebView rather than being dropped. An entry with neither `embedUrl` nor
   `url` returns null and is skipped.

**The backend now sends each file's measured size** (`mobile-post-media.md`):
`images[] {url, width, height, ratio, orientation}` and, on a `videos[]` upload,
`width`/`height`/`ratio`/`durationSec`, plus post-level `ratio`/`orientation`/
`mediaWidth`/`mediaHeight` (the first sized item). They land on
`PostMediaModel.ratio` — `images[]` only *enriches* the `imageUrls` items
(matched by URL; a URL found only in `images[]` still renders), and a YouTube/
Instagram link, a body-only picture or a pre-change post is `null` = unknown.
`PostMediaCarousel._ratioFor` prefers that ratio (clamped to [0.5, 2.0]) over
the decoded one in `MediaRatioCache`, so a card is its final shape on the first
frame — no fallback-then-jump. The post-level fields are not parsed: the
carousel sizes per item and page 0 *is* the first sized item. `durationSec` is
not used either (the badge is still decorative). `mobile-post-media-layout.md`,
which the doc points to for frame/fit rules, was not supplied.

`PostMediaType` is therefore `image` / `youtubeEmbed` / `instagramEmbed` /
`videoEmbed` / `nativeVideo`. **A raw video file was previously typed
`image`** when it arrived via `imageUrls` or an inline `<img>` (source 1/2
above) rather than the typed `videos` array — `fromUrl` only host-sniffed
youtube/instagram, so anything else fell through to `image` and rendered as
a broken `CachedNetworkImage` tile. `looksLikeVideoFile` is checked there
too now, for the same reason.

### Embeds play in-app

Three renderers, picked in `PostMediaCarousel._MediaItem` — first by
whether the item resolved a `videoId`, then by `type == nativeVideo`:

**YouTube → `YoutubeEmbedPlayer`** (`youtube_player_flutter`). It takes the
**video id**, not a URL — `videos[].externalId` is exactly what
`YoutubePlayerController.fromVideoId` wants, so nothing parses a watch link
on this path. `PostMediaModel.videoId` carries it, falling back to
`youtubeVideoId(url)` only for a YouTube link that came through `imageUrls`
or the post body. Note the package is **v10**, a rewrite on top of
`youtube_player_iframe`: the widely-copied `YoutubePlayerController(
initialVideoId:, flags: YoutubePlayerFlags(...))` snippet is the 8.x API and
will not compile. Use `.fromVideoId(videoId:, autoPlay:, params:
YoutubePlayerParams(...))`, and `close()` the controller in `dispose` **and**
in `didUpdateWidget` when the id changes — the carousel reuses one element
per page slot, so without that the previous video keeps playing under the
next card. It is handed `aspectRatio: item.aspectRatio`, which for a video is
**16:9** (`PostMediaModel.aspectRatio`). It must match the carousel's box, and
it must be 16:9, not Figma's 332:171 media box: the package's controls overlay
lays its title bar / spacer / bottom bar in a fixed-height `Column` bounded by
this ratio, and 332:171 (1.94) is ~3px too short for it — a `RenderFlex
overflowed by 2.7px` that a `ClipRect` can't suppress (it clips painting, not
the Flex assertion). 16:9 is the video's real ratio and gives the controls the
room they need.

**A raw uploaded video file → `NativeVideoPlayer`** (`video_player`). Picked
by `PostMediaModel.type == nativeVideo`, i.e. `looksLikeVideoFile` matched
the URL (or an upload-ish `kind`) — never trust an unconfirmed `kind` string
alone, since nothing else distinguishes "a page a WebView can open" from "a
file only a decoder can". **It auto-detects the clip's real ratio** and is
shown **whole**: `video_player` exposes `value.aspectRatio` after
`initialize()` (unlike the YouTube/Instagram embeds, whose players don't), so
`NativeVideoPlayer` reports it via `onRatio` to `PostMediaCarousel`, which
sizes the card to the clip — portrait phone footage included — exactly like
an image. It then displays with `AspectRatio` + `contain` on a black plate,
so there's no crop; the 16:9 in `PostMediaModel.aspectRatio` is only the
fallback until init resolves the true one. `NativeVideoPlayer` also handles
the two states `video_player` otherwise fails silently on — a load error and
a 0×0 "successful" decode — with a visible tile instead of the blank white
that read as "nothing happened".

**`NativeVideoPlayer` has a control bar** (`native_video_controls.dart`):
play/pause, elapsed, a draggable seek bar, length and the speaker; tapping the
picture also toggles play/pause. The bar is a plain widget over values (testable
without a platform video). Dragging **pauses, then seeks once on release** and
resumes if it was playing — seeking on every tick stutters the decoder. The
carousel passes `controlsInset` so the bar sits above the page dots on a
multi-item post. **Known, unresolved: on some Android devices the picture is torn
into diagonal stripes with green pixels** (a row-stride mismatch in the decoder →
texture path, not layout). Not reproduced here; see the open question before
changing `viewType` or Impeller.

**Instagram and everything else → `EmbedPlayer`**, a WebView. It
**loads the embed URL directly** — it does *not* wrap it in an `<iframe>`
inside a `loadHtmlString` document, which is what it used to do for
YouTube's referer check. For Instagram that wrapper was actively harmful:
its embed script sizes itself by posting to `window.parent`, and nesting it
a frame deeper under a synthetic origin left posts **intermittently blank**.
Two more things keep it working, and both are easy to delete by accident:

- **A real browser `userAgent`.** Instagram serves a stripped page or a
  login wall to clients it doesn't recognise — the other common cause of a
  blank embed.
- **Failures are surfaced**, via `onWebResourceError`/`onHttpError`, as an
  "This post can't be shown" tile. A deleted or private Instagram post can
  never render, and a black rectangle is indistinguishable from one that is
  merely slow. Only the *first* outcome counts, so a late sub-resource
  error can't blank a frame that already painted.
- **`comman/embed_urls.dart` normalises the URL first.** A watch/permalink
  URL is not embeddable. `embedTargetFor` maps every YouTube shape
  (`watch?v=`, `youtu.be/`, `/embed/`, `/shorts/`, `/live/`, and
  `youtube-nocookie.com`) onto `youtube.com/embed/<id>` with
  **`playsinline=1`**, and maps Instagram `/p/`, `/reel/`, `/tv/` onto
  `/embed` — Instagram frames no other route. It returns the matching
  `origin` for the `baseUrl`. Plain `/embed`, not `/embed/captioned`: the
  captioned variant grows to fit the caption and no card ratio can hold it.
- **Inline playback is enabled per platform.** The federated
  `webview_flutter` surface can't express it, so `webview_flutter_android`
  and `webview_flutter_wkwebview` were promoted from transitive to direct
  dependencies for `WebKitWebViewControllerCreationParams(
  allowsInlineMediaPlayback: true)` and Android's
  `setMediaPlaybackRequiresUserGesture(false)`. Without them iOS takes the
  first tap fullscreen into the system player.

`test/embed_urls_test.dart` pins every URL shape — still worth keeping for
Instagram, and because `youtubeVideoId` feeds the real player. `EmbedPlayer`
has **no `AspectRatio` of its own**: `PostMediaCarousel` sizes each *embed/
video* item from `PostMediaModel.aspectRatio` (16:9 for video/YouTube,
`instagramEmbed`'s portrait 4:5; the old 332:171 is now only the image
fallback — see the YouTube overflow note). The carousel wraps that in an
`AnimatedSize` so a mixed carousel doesn't snap height mid-swipe.

**Images are sized to the picture, not the other way round.** They are shown
**whole** — `BoxFit.contain`, never `cover` — because cropping an uploaded
photo into the video box was literally cutting people's images off. The box
follows the picture's own ratio: `_FeedImage` resolves the decoded
width/height (an `ImageStreamListener`), reports it up, and
`PostMediaCarousel._ratioFor` feeds it to the shared `AspectRatio` (clamped
to [0.5, 2.0] so one absurd upload can't make a screen-tall card; a neutral
1:1 until it resolves, so `AnimatedSize` only nudges, never jumps). With the
box at the picture's own ratio, `contain` fills it exactly, so there's no
letterboxing in the common case. `PostMediaModel.aspectRatio` is now only the
fallback/known-ratio for the non-image types.

**Resolved ratios are cached app-wide (`comman/media_ratio_cache.dart`).** An
image or native video only learns its true shape after it decodes, and the
card is sized from that. Held only in the carousel's `State`, it was lost every
time the `SliverList` disposed the card off-screen, so scrolling back rebuilt
it at the fallback (16:9 / 1:1) and then jumped to the real shape — a portrait
reel is ~2:1 tall — under the user's finger. That repeated resize is what
looked like the feed "juggling up and down" (diagnosed from a screen recording
of the simulator). Keyed by media URL; only the first-ever build of a card
uses the fallback. Don't add an `AnimatedSize` back around the media box
either — animating the height in a scrolling sliver makes it worse.

**Only source 3 has a poster frame.** `thumbnailUrl` is why
`PostMediaModel.posterUrl` exists: it returns the thumbnail, or the
`imageUrl` for a real image, or **null** for an embed that came from
`imageUrls` — whose `imageUrl` is the embed URL and would 404 in an image
widget. `MediaThumbnailStrip._Poster` falls back to a play glyph on a dark
plate when it is null. The "01:11"-style badge is a decorative overlay, not
a real video control, and `durationLabel` is never populated from the API.

**`ReactionType` is the backend's set exactly** (`mobile-post-reactions.md`):
`like, love, insightful, haha, celebrate` (👍 ❤️ 💡 😂 👏; API ids 1, 2, 7, 3, 8),
in the API's `sortOrder`. The backend **removed wow, sad and angry** (their
reactions were deleted and post counts recalculated) and added insightful and
celebrate — which are Figma's **bulb and clap discs**, so the set now matches
Figma's badge stack. Don't re-add the removed three. The integer
`reactionTypeId` that `PUT .../reactions` wants is resolved at runtime by
`ReactionTypeCatalog` (which memoises the **in-flight future**, so N
simultaneous reacts cause one fetch) — never hardcoded. An app that sent 4/5/6
would get `400 Invalid reaction type`; this one only sends ids the catalog
returned. The API also sends an `emoji` per type, which could draw a type this
build doesn't know — **not done**: the enum is closed and an unknown name is
dropped.

`ReactionTypeX.fromName` is **nullable on purpose**: every reaction name now
arrives from the API, so an unknown one drops that single datum rather than
throwing and taking the whole feed down. Callers skip the row or count key.

**Tapping Like opens every reaction; it never likes by itself.** The Like control's
`onTap` calls `ReactionPickerOverlay.showTappable`: the same pill as the
long-press picker, but each reaction is a button, the member's current one is
on a soft plate, and a tap anywhere else dismisses it. Choosing the reaction you
already have **takes it back** (`removeReaction`); choosing another sends it.
Long-press still works as drag-and-release. (Before, a tap sent an instant 👍.)

**🔥 and 🚀 stand in for the backend's `insightful` and `celebrate`.** The design
asked for fire and rocket; the backend has no such types, so those two wire names
are *drawn* as 🔥 and 🚀 (`ReactionTypeX.emoji`/`label` only — the enum values,
ids and counts are untouched, and a member who reacted 🔥 shows as `insightful`
to the backend and in any other client). When the backend adds real `fire` /
`rocket` types, rename the values and delete this paragraph. The notes below that
say 💡 / 👏 describe the wire types; on screen read them as 🔥 / 🚀. The badge
discs are still amber and green, and `ReactionGlyph._emojiInkRise` was measured
on other glyphs — **eyeball the two new ones in a disc**.

**The picker is the backend's five, in its order** — 👍 ❤️ 💡(🔥) 😂 👏(🚀)
(`ReactionIcons.pickerOrder`; `available()` limits it to the types
`GET /mobile/reaction-types` actually returned, so a type the backend drops
disappears without a release). Figma's own picker drew 👍 ❤️ 🔥 👏 ✅ 😮 — that
set is superseded; the backend's emoji table wins.

**Reaction icons: emoji are the design, not a placeholder.** Figma's
long-press picker is a frame literally named `Picker` (`605:17127`) holding
six *text* nodes of emoji characters — the designer used emoji too, so
`ReactionTypeX.emoji` is correct and there is no picker art to export. Do
not "upgrade" it to an icon set.

Its geometry is pinned to Figma in `ReactionPickerOverlay`: a 235x39 pill
(`#F2F2F2` plate, 0.38px `#D7D7D7` hairline), six 27.87px items on a 36px
pitch, 15px glyphs, 13.9/5.7 padding. `pillWidth` **must** include the
border width — Flutter draws a `Border` inside the box, and omitting it
made the row 0.76px wider than its content box and tripped a RenderFlex
overflow.

**Every reaction renders as its emoji, everywhere** — the picker, the Like
control once the member has reacted, the badge stack, the Reactions sheet's tabs
and the reactor rows (`ReactionGlyph` is emoji-only). It used to prefer Figma's
illustrations (a vector 👍, a raster ❤️, a vector 😂), so the picker (emoji text,
as Figma draws it) disagreed with the card — pick 😂, see a different 😂 — and
only the art-less types matched. The illustrations were deleted
(`reaction_like.svg`, `reaction_haha.svg`, `reaction_heart.png`). The one piece
of art left is `reaction_like_fill.svg`, Figma's grey outlined thumbs-up on the
Like control **before** the member reacts; once they have, it shows their emoji,
including 👍. If Figma art is ever exported, replace it in the picker *and*
`ReactionGlyph` together or they will drift apart again. The Reactions sheet's
tabs use `ReactionIcons.sheetOrder`, which is the picker's order.

**Emoji text needs `inherit: false`.** The app theme sets a custom
`fontFamily`, and U+2764 (❤) defaults to *text* presentation — under a
custom family it resolves to a monochrome heart instead of falling through
to colour emoji. Every reaction emoji is rendered with `inherit: false` so
the heart stays red; the other five happen to work either way.

**The Like control has no text label** — there is no `Like` text node
anywhere in the file.

**There are two feed variants in Figma — use `605:15302`, the colourful
one.** `605:16036` renders every reaction badge in flat dark teal
(`#153D3A`, kept as `AppPalette.reactionRing`); `605:15302` gives each
reaction its own colour, and that's the shipped design.

**The heart's badge disc is the Like control's grey** (`AppPalette.likeButtonSurface`), not
Figma's red — on request; the other four keep their colours (`ReactionIcons.badgeColor`).

**The badge stack shows reaction *types*, not people.** Five 20.65px discs
on a 13px pitch, each holding ~12px of art, then the total. Who reacted is
the Reactions sheet's job; `FeedPostModel.rankedReactions` drives the stack.

Per-reaction disc colours live on `AppGradients` and are resolved by
`ReactionIcons.badgeColor`. All five are Figma's own discs (`605:15302`): blue
`#388FE7` like, red `#F15759` love, amber `#FFDA56` insightful (the bulb), teal
`#108B8B` haha, green `#6DAE53` celebrate (the clap). The orange token that
belonged to `angry` is deleted.

### Reactions bottom sheet

Measured from Figma's sheet in `605:16036`. It is **not** a Material chip
row: every tab label is teal `#108B8B` regardless of state, and the *only*
selected indicator is a 1px underline sitting on the tab row's `#D9D9D9`
rule. Zero-count reactions still get a tab.

`showReactionsSheet` takes a **post id**, not a reactor list: it reads the
post back out of `FeedBloc` through a `BlocSelector`, so the sheet keeps up
with hydration still arriving and with the user reacting from the card
behind it. It is pushed on the root navigator, outside the feed's subtree,
so the bloc is handed across with `BlocProvider.value`. The "All" tab shows
`post.totalReactions` (authoritative) rather than `reactors.length`, and
the sheet **cannot page** — it shows the hydrated 50 even though the
endpoint supports `page`. Paging it would need a per-post reactions bloc.

| Part | Figma |
|---|---|
| sheet | white, `[10, 10, 0, 0]` corners, 486/852 of the screen |
| drag handle | 82x5, `#141414`, radius 10, 8px from the top |
| title | Inter 600 · 18 · `#000000`, inset 13 |
| tab label / count | Inter 400 · 12 · `#108B8B` |
| tab badge | 16px disc, 9.3px art |
| tab rule / underline | 1px `#D9D9D9`, selected segment `#108B8B` |
| reactor row | 35px avatar, 15px gap, name Inter 500 · 12 · `#000000` |
| row badge | 19.5px disc, 12.6px art, **beside the name** (not trailing) |
| row rule | 1px `#E7E7E7`, inset 45 to the text column |

The tab underline must be a **bottom border on the padded tab**, not a
sibling box: a `Container(height: 1)` with no child collapses to zero width
inside a `Column`, so it renders as nothing. A transparent border on the
unselected tabs keeps heights equal so selecting causes no layout shift.

### Post body is HTML, whatever the spec says

The OpenAPI spec calls `content` "Markdown source". **It isn't** — the admin
side composes posts in a rich-text editor, so what arrives is HTML
(`<p>test</p>`, which used to render with the tags visible on screen).

`comman/rich_text_spans.dart`'s **`bodySpans()`** is the entry point: it
sniffs for a tag and routes to `htmlSpans()` or, for genuinely plain text,
the original `boldSpans()` markdown path. Use `bodySpans` for any post body.

API request/response bodies are logged by `ApiLoggingInterceptor` at
**debug** level, and `main()` passes `LogOptions(level: LoggerLevel.debug)`
to make them actually print — the default is `info`, which silently filtered
every one of those lines. `CommunitiesRemoteDatasource._log` does the same for both community
endpoints, and `PostsRemoteDatasource._logMedia` additionally
dumps each post's raw **key set** plus `imageUrls` and the inline `<img>`
srcs, because the parsed model can't show you media that arrived under an
unexpected key. All of it is debug level, so none reaches release.

`comman/html_spans.dart` handles the subset a rich-text editor emits — bold,
italic, `br`/`p`/`div`/`hN` line structure, `ul`/`ol`/`li` bullets, and HTML
entities — with everything else degrading to its text content. It is a hand
parser on purpose, not `flutter_html`; add a real package only if posts start
carrying tables or tappable links. `test/html_spans_test.dart` pins the
behaviour.

**Images come from two places.** `imageUrls` is a flat list of strings with no
type, so `PostMediaModel.fromUrl` sniffs the kind from the URL host
(youtube.com/youtu.be, instagram.com, else image). But the composer embeds
uploaded pictures **inline in `content`** instead, so a post can have images
while `imageUrls` is empty — `FeedPostModel.fromJson` therefore unions
`imageUrls` with `htmlImageUrls(content)`, deduped. If images still don't
appear, check the URLs are absolute: `PostMediaCarousel` now draws an
explicit error tile, so a broken URL shows a placeholder glyph rather than
the blank 16:9 hole it used to leave.

The API gives no poster frame for an embed — `imageUrl` carries the embed URL
itself — and no duration, so that decorative "01:11" badge can never render
from real data.

### Centring glyphs in reaction discs

**Emoji ink sits high in its line box**, so layout-centring alone leaves it
visibly lifted inside a round badge. `ReactionGlyph._emojiInkRise` corrects
it. That constant was *measured*, not guessed: render all six badges at a
60pt disc, then compare each glyph's ink centroid to the disc centre. The
two **symmetric** glyphs — ✅ and 😮, whose centroid must equal their
optical centre — both sat 3.58pt high (9.94% of the 36pt art box); applying
the correction moved both to +0.01pt.

Don't "fix" 🔥 and 👏 to zero: their artwork is genuinely bottom-heavy, so a
non-zero centroid offset is correct and is present in Figma too. Likewise
the thumbs-up SVG sits slightly low in its own viewBox — Figma's render
does the same, so leave it. The constant is derived from Apple Color Emoji;
**re-measure on Android** (Noto Color Emoji) before trusting it there.

### Post card typography

Measured from `605:15302` and held in the **`FeedTypography`** theme
extension (`context.feedType`), *not* the global `TextTheme`:

| Element | Figma |
|---|---|
| author name | Manrope 700 · 14 · 20.25px · `#143F3D` |
| title | Manrope 700 · 14 · 16.70px · `#000000` |
| timestamp | Inter 400 · 11 · 13.31px · `#B4B2A9` |
| body | Inter 400 · 10 · 13.36px · `#2D2D2D` |
| hashtag | Poppins 400 · 10 · 15.06px · `#7D7D91` |
| reaction count | Nunito 400 · 13 · 17.88px · `#000000` |
| duration badge | Inter 500 · 8.5 · 11.40px · `#FFFFFF` |

It has to be a separate extension: the card's author name and title are
**Manrope 700**, but the theme's `titleMedium`/`titleLarge` are Inter by
design because the auth screens are pixel-matched to them — repurposing
those would silently reskin every auth screen.

**Two Figma families aren't bundled**: hashtags are Poppins and the
reaction count is Nunito, and the app ships only Manrope + Inter. Both are
approximated with Inter at Figma's exact size/weight/line-height/colour.
Add the real families to `pubspec.yaml` if that gap matters.

**The Like control matches Figma's `Group 1739329635`**: the 16x16
`#7D7D91` thumbs-up sits on a 24px `#E4E4E4` disc (`AppPalette
.likeButtonSurface`). An earlier pass dropped that disc for a bare-glyph
look; the user asked for it back with a reference screenshot, so
`post_reaction_bar.dart` now renders the disc via a `Container(shape:
BoxShape.circle)` around the existing 24px tap target.

The long-press reaction picker (`widgets/reaction_picker_overlay.dart`) is
a plain controller class (`OverlayEntry` + `ValueNotifier<int?>`), not a
bloc — see "Bloc granularity." `widgets/reactions_bottom_sheet.dart` and
`widgets/feed_filter_sheet.dart` reuse the exact bottom-sheet chrome
established in `authentication/widgets/country_picker_sheet.dart`
(`showModalBottomSheet(isScrollControlled: true, backgroundColor:
Colors.transparent)`, drag handle, `AppRadii.sheet`).

**The selected tab resets to Feed when the user signs out, not on shell
entry.** `BottomNavBloc` is a `@singleton` built eagerly at startup, so
`selectedIndex` outlives a logout — signing out from Profile left it at 3
and the next login opened on Profile. The shell's `unauthenticated` listener
dispatches `BottomNavEvent.reset()` before `context.go`-ing to login.
Deliberately **not** done in `DashboardShellScreen.initState`:
`compliance_form.dart` and `payment_success_screen.dart` both re-enter the
shell with `context.go(DASHBOARD)`, and resetting there would drop the user
on Feed after a purchase instead of back on Communities. Logout is the only
hole, since a cold start constructs the bloc at 0 anyway.

**The session is resolved against the server, and expiry signs you out.**
`AuthenticatorWatcherEvent.authCheckRequest()` now calls
`GET /auth/mobile/me` (`RefreshSession` usecase) instead of trusting the
prefs cache, so the signed-in user is the server's answer and the cache is
only a fallback. Two failures are treated differently on purpose: if the
cookie is gone after the call (`SessionInterceptor` clears it on a 401), the
user is signed out; **any other failure keeps the cached user signed in**,
because losing network is not losing your account.

Mid-session death is handled too. `SessionInterceptor` fires
`SessionExpiry.instance.notifyExpired()` whenever a 401 comes back **and a
cookie was actually stored** — that last condition is what stops a failed
*login* (also a 401) from looking like an expiry. `AuthenticatorWatcherBloc`
subscribes to that stream and raises `sessionExpired`. It's a plain
broadcast-stream singleton rather than a bloc because the interceptor is in
the data layer and fires from inside a Dio callback, not an event handler.

The resulting **signed-out redirect lives on `DashboardShellScreen`**, not
`ProfileScreen` — the session can die on any tab. It resets the nav index and
`context.go`s to login.

`DashboardShellScreen` re-dispatches `AuthenticatorWatcherEvent
.authCheckRequest()` in `initState`. Logging in only updates `LoginFormBloc`,
so without that the watcher would still report `unauthenticated` and the
Profile tab would show nobody; doing it at the shell covers every route in —
login, signup, and the Google path — in one place.

The top search bar's hide-on-scroll-down/snap-back-on-scroll-up behavior
is `SliverAppBar(floating: true, snap: true)` — Material's built-in
floating-app-bar pattern — not a hand-rolled `AnimationController`.

`AppRoutes.DASHBOARD_ROUTE_PATH` (`/dashboard`) was a dead constant before
this — `AuthScreen`'s Google-listener and `SignupSuccessScreen`'s
"Go to Home" were already calling `context.go` on it. It's now routed.

## Communities

The Communities tab (`pages/communities/`) is a catalog of communities the
user can enter, buy, or ask the price of. Built from Figma's `750:1111`
(list), `893:16761` (payment success) and `893:16303` (compliance). It lives
at `pages/communities/`, **not** under `pages/dashboard/` — `FeedScreen` set
that precedent; the shell just imports the tab screen.

**The catalog is wired to the real API.** `CommunitiesRemoteDatasource` →
`CommunitiesRepositoryImpl` → the existing usecases.
`CommunitiesMockDatasource` is retired but left on disk, like
`FeedMockDatasource`.

It takes **two** endpoints, because neither answers the whole question:

| | `GET /mobile/communities` | `GET /auth/mobile/me` |
|---|---|---|
| what | every **purchasable** community | the ones the user **is in** |
| has | plans, `whatsIncluded`, `type`, member count | `expiresAt` |
| lacks | any notion of membership | price, plans, benefits |

The catalog also **excludes the one free community** outright, so a user's
free membership only ever appears via `/me`. `getCommunities` fires both
together (`Future.wait` — they're independent) and merges: a community in
both keeps its catalog detail and gains `subscribed` + its expiry; one only
in `/me` is appended as-is. `expiresAt` is what finally makes
`subscribedUntil` real — the "Active till…" / "Expires in N days" line and
the Renew pill were mock-only before.

Note `data` on the catalog endpoint is a **top-level array**, so it needs
`ApiClient.getList`; plain `get` maps it to null and loses the response.

**Four fields have no API equivalent** and are derived or defaulted in
`CommunityModel.fromCatalogJson` rather than faked:

- `access` — derived, as above. A community with **no plans** becomes
  `pricingOnRequest`, since nothing is purchasable.
- `planStyle` — always `duration`. The academy's "Enroll Now" tier styling
  needs a backend field.
- `newAnnouncements` — always 0, so the Communities nav badge now reads 0
  rather than an invented count. No unread endpoint exists.
- `CommunityPlanModel.featured` — always false, so `headlinePlan` falls back
  to the cheapest. Which plan headlines a card stays editorial; nothing in
  the payload expresses it.

`saveLabel` and `perMonthLabel` **are** derived
(`CommunityPlanModel.fromCatalogList`) — unlike `featured` these are
arithmetic, not editorial: the per-month rate (comma-grouped, and **absent on a
one-month plan** — it would only repeat the headline price), and the saving against the
dearest per-month rate on offer.

`subscriptionInfo` (transaction id, paid date, method) has no endpoint
either. `SubscriptionDetailScreen` guards on null and would simply omit its
Plan and Transaction cards, which left the screen looking half-built, so
`DemoSubscriptionDatasource` **derives a stand-in receipt** for every
subscribed community and the repository attaches it in `_withDemoReceipt`.

It is derived, not hardcoded: the plan and amount are the community's own
`headlinePlan`, and `startedOn`/`paidOn` are counted back from the real
`expiresAt`, so the dates bracket the plan's duration and differ per
community. Only the transaction id (deterministic from the community id, so
it doesn't change as you navigate) and the payment method are invented. The
free community has no plans, so it gets a truthful **₹0 "Free membership"**
card rather than a price it never charged.

A fallback that injected three mock *subscribed communities* was added and
then **removed on request** — don't reintroduce it. The consequence is
intended: with no real subscription, `ProfileScreen` hides its whole "My
Subscription" section and the Welcome Kit is unreachable. `communities_mock_
datasource.dart` is now unreferenced; it stays on disk like
`FeedMockDatasource`, as the only sample of the full `CommunityModel` shape.

**This is demo scaffolding — delete it when a purchase-history endpoint
exists.** Grep `DemoSubscriptionDatasource`. Same category as
`comman/placeholder_images.dart`, which stands in for a null
`coverImageUrl` with the retired mock's three Unsplash covers, picked
deterministically per community id so the list isn't six copies of one
photo. Both exist so an empty field still *looks* finished; both make it
easy to forget the field is empty.

**One `CommunityModel`, two shapes.** Login returns a *subset* of its fields
(the subscribed communities); the catalog knows more (category, pricing,
benefits, announcement counts). Catalog-only fields are optional so the
login payload still parses. It was moved out of `domain/model/auth/` into
`domain/model/community/` to say so.

**The CTA is derived, never stored** — `CommunityModel.ctaLabel` maps
access + plan style onto "Enter Community" / "Unlock Subscription" /
"Request Pricing" / "Enroll Now", so all four variants change in one place.

**Which plan headlines a card is editorial, not computed.** Figma features
Swing Alpha's *6-month* plan — neither the cheapest nor the dearest — so
`CommunityPlanModel.featured` marks it and drives both the headline price
and the default selection. Don't "simplify" this to a min/max over price.

**The list remembers where the member scrolled** (`CommunitiesScreen._remembered`, a
static, so it survives the State being rebuilt). Anything that swaps the list for its
skeleton and back — a reload — clamps the scroll view to 0, which sent the member to the
top after Performance → back. The offset is recorded only while the real list shows, put
back the next time it does, and cleared on sign-out (the bloc's `empty` state). Pinned by
`test/communities_scroll_test.dart`. If it still jumps, the cause is something that
*recreates the shell*, not the list — look there.

### Communities blocs

Four, one per responsibility (see "Bloc granularity"):
`CommunitiesBloc` (the catalog + access), `CommunityFilterBloc` (search
text, mirroring `FeedFilterBloc`), `CommunityPurchaseBloc` (what's being
bought, carried across payment-success → compliance) and `ComplianceBloc`
(the DOB/PAN form).

**Deliberately NOT blocs:** the "What You Get" expand/collapse and the
per-card plan selection. Both are transient UI local to one card — the
chosen plan reaches `CommunityPurchaseBloc` only when the CTA is tapped.

Blocs don't call each other: on compliance success the **widget** reads
`CommunityPurchaseBloc` and dispatches `CommunitiesEvent.unlockCommunity`,
the same widget-layer composition `verify_phone_form.dart` uses.

### Purchase flow

**Payment is on the web, not in the app** (no in-app purchase). Contract:
`mobile-community-payment-integration.md`. Tap Buy/Renew →
`POST /payments/checkout-sessions {communityId, planId}` → the backend returns a
`checkoutUrl` → the app opens it in a **webview** → the page runs Razorpay and
reports back → the app **confirms against `GET /auth/mobile/me`**. The app never
touches Razorpay, a payment signature, or an amount (the server prices from the
plan). Buy and Renew are the same call; the server adds a renewal after the
current end date.

`CommunityPurchaseBloc` (`@singleton`, it spans catalog → webview → success →
compliance) is a status machine: `idle → starting → checkout → confirming →
confirmed | pending` (+ `checking` and `failed`). Events: `started`,
`paymentReported(PaymentOutcome)`, `checkoutDismissed`, `recheck`, `cleared`.
Three rules carry the design:

* **The page's message is a hint, never proof.** Confirmation polls `/me`
  (`GetSubscriptionExpiry`, 5 tries 2s apart — `retryDelay` is a static a test
  can zero) until the community's `expiresAt` is **later than before the
  purchase** (`previousExpiry`), so a renewal isn't "confirmed" by the old date.
* **Not seen is `pending`, never `failed`.** The Razorpay webhook can land after
  the page did and the member may have been charged, so the screen says "if
  money was deducted your access will be added shortly, you do not need to pay
  again" and offers *Check again* — never another Buy. `failed` is only for a
  checkout that could not be *started* (429 after 10/hour, bad plan, network),
  shown with the server's own message.
* **A stale result is dropped.** `_generation` is bumped by every purchase and
  by `cleared`, so a slow poll for an abandoned purchase can't overwrite a new
  one.

The webview (`pages/communities/checkout/checkout_webview_screen.dart`, routed
at `/community/checkout` **before** `/community/:id`) has rules that are easy to
break: the URL carries a **one-time token** — open it exactly as returned, read
it from the bloc (never a route param, so no router log), **never reload** (a
load error offers *Close*, not *Retry*), and **never log it**
(`ApiLoggingInterceptor` redacts the `checkout-sessions` body). The page posts
`{"type":"payment","status":"paid|closed|error"}` to a JS channel named
**`ReactNativeWebView`** — the object its script looks for — parsed by
`PaymentOutcome.parse`, which returns null for anything unknown. `paid`/`error`
swap the webview for the success screen (`pushReplacement`, so Back never
returns to a spent link); `closed` is only Razorpay's popup being dismissed and
keeps the page. Leaving the page without a message does one quiet `/me` look
(`checkoutDismissed`): found ⇒ success screen, not found ⇒ back to idle.
Non-web schemes (`upi://`, `gpay://`, `intent://`…) are handed to the system via
`url_launcher`; Android has a `<queries>` entry for `upi` and iOS lists the UPI
apps in `LSApplicationQueriesSchemes`. **Not handled:** `window.open` popups for
some banks' 3-D Secure.

`PurchaseNavigationListener` (`checkout/purchase_flow.dart`) turns status into
navigation (`checkout` → push the webview, `failed` → snackbar, `checking →
confirmed` → success screen) and `startPurchase` is the one kickoff shared by
the Communities tab and Profile → Renew. The listener is stateful only to
remember the previous status — `confirmed` means two things depending on the
path. `PaymentSuccessScreen` shows confirming / confirmed (Figma `893:16761`,
"active until" is the server's date; the mock's transaction id and method are
gone because the API has none) / pending.

Access is now **real**: the old local "unlock" (`unlockCommunity`, the
`unlocked_community_ids` replay over the catalog) is deleted — it could mark a
community subscribed that nobody paid for. `CommunitiesEvent.refresh` re-reads
the catalog *without* the loading state; it runs after a purchase and when the
app returns to the foreground (`DashboardShellScreen`'s `AppLifecycleListener`,
alongside `authCheckRequest` — the guide's §10 safety net for a payment the
webhook confirmed while the app was away).

**KYC (SEBI date of birth + PAN) is the server's, never stored on the device.**
Contract: `kyc.md` — `GET/POST/PUT /auth/mobile/me/kyc` (`Api.kyc`). The client validates **exactly** the server's rules and no stricter: PAN is 5 letters + 4 digits + 1 letter (the CBDT holder-type check was dropped — it refused the contract's own sample `ABCDE1234F`), the date is `1900-01-01` through **today inclusive**. `GET` answers
`{completed, dateOfBirth: 'YYYY-MM-DD'|null, panMasked: 'XXXXXX234F'|null}` —
the full PAN is never returned. `POST` sends the details once; a second call is
`409 KYC_ALREADY_SUBMITTED` and changes nothing. `PUT` edits them and is **not
wired** (no UI for it). Layers: `KycRemoteDatasource` → `KycRepository` →
`GetKycStatus` / `SubmitKyc`. The old local flag (`StorageKeys.compliance
Completed`, `GetComplianceStatus`, `SubmitCompliance`) is deleted, and `main()`
removes the leftover `compliance_completed` key from devices that have it.

* **Decided after payment, by the server.** When a purchase is `confirmed`,
  `CommunityPurchaseBloc` asks `GetKycStatus` and sets `state.needsKyc`
  (`!completed`); the success screen shows "Continue to Compliance" only then.
  An **unreadable** answer asks anyway — a repeat is harmless (`409` is
  treated as done), a skipped one is not. A member who already gave the details
  (their second community) is never asked again.
* **`KycBloc`** (`@singleton`, in memory only) holds the status for the Profile.
  The shell loads it on every `authenticated` (login and launch) and the form
  reloads it after saving; sign-out resets it (`_forgetSession`).
* **The DOB field checks itself as soon as the 10th character is typed**
  (`dateOfBirthChanged` → `validateDateOfBirth`), so 31/02/2000 or a future date
  is flagged without waiting for Submit; a partial date stays quiet. This is the
  one deliberate exception to "validate on submit". "Enter a valid date." is
  right-shape-impossible-date; "Use DD/MM/YYYY." is wrong shape.
* **`DateSlashFormatter` writes a slash only *before* the next digit**, never
  trailing. The first version wrote it right after the 2nd/4th digit, so
  deleting the slash in `12/` gave `12`, instantly rebuilt as `12/` — **backspace
  looked dead at every slash** (the number pad's ⌫ "cross" key). Pinned by
  `test/date_slash_formatter_test.dart`.
* **`ComplianceBloc` is the form.** The date is typed `DD/MM/YYYY` and sent as
  `YYYY-MM-DD` (`KycDetails.toJson`); a two-digit year, an impossible date
  (31/02), a future date or one before 1900 is rejected before any request. A
  `422` lands under `dateOfBirth`/`panNumber`. On success **the typed DOB and PAN
  are wiped from the bloc's state**, and sign-out clears it too.
  `ApiLoggingInterceptor` redacts `panNumber` and `dateOfBirth` — except in **debug builds, temporarily** (`_visibleInDebug`), so the exact body can go to the backend while `POST /me/kyc` 500s; delete that set once it is fixed.
* A member who completed the old local step has nothing on the server, so
  they are asked once (by the prompt above).
* **A paid member without KYC is asked to complete it** (`KycReminder`, wrapped
  around the dashboard in the shell). It listens to `KycBloc` and
  `CommunitiesBloc` (they answer separately, in either order) and, once the
  server says `completed: false` **and** the member holds a paid membership
  (`CommunityModel.isPaidMembership` = subscribed **with plans** — the free
  community is excluded from the catalog so never has any; there is no explicit
  "free" flag in the payload), shows "Complete your KYC" → *Complete KYC* opens
  the same form, *Later* is respected until the next launch/login. It stays
  quiet while a purchase is in flight (the success screen asks at the right
  moment) and while another screen covers the dashboard. Edit Profile → "Verified
  with SEBI" also shows a **Please complete KYC** button for as long as it is
  owed, so dismissing the dialog is never a dead end. Pinned by
  `test/kyc_reminder_test.dart`.

**Tests** (`test/community_purchase_bloc_test.dart`, `kyc_test.dart`, `payment_outcome_test.dart`,
`payment_success_screen_test.dart`, fake repo in `test/support/purchase_fakes.dart`):
the bloc against a scripted repository (confirm after N polls, renewal needs a
later date, pending after all tries, recheck, popup-closed no-op, quiet dismiss
check, stale result dropped), the message parser, and the three success-screen
states. The webview itself can't run under `flutter_test` — verify it on a
device with Razorpay test mode, using the guide's §12 checklist.
Widget tests that drive a bloc must **pump the clock** to advance it (it lives
in the test's fake-async zone), not `runAsync` — that hangs.

### Community card details worth keeping

- **Subscribed cards drop the "What You Get" dropdown.** Once joined the
  benefits are moot, so the panel renders only when
  `!access.isSubscribed`.
- Every icon is the exported Figma asset, not a Material lookalike:
  `what_you_get.png` (the panel's 17x16 mark), `check_circle_glyph.svg`
  (the 9px tick, white-stroked to sit on an 11px teal disc — see
  `BenefitCheck`), `lock_small_icon.svg` (prefixes the locked CTA) and
  `bell.svg`.
- **The bell export had a red dot and a literal "3" baked in.** Both were
  stripped from the SVG so `SearchTopBar` can draw a live count; if you
  re-export it from `750:1626`, strip them again.
- **Plans are radio rows, not chips**: a radio dot, the period or tier,
  then the price pinned to the right edge (`Expanded` on the label, not
  `Flexible`). Selected takes a teal border over a pale teal fill with
  teal text; the "Save ₹ 1k" flag is a slate pill notched onto the
  top-right corner.
- **Benefit lines carry `**bold**` runs too**, same mechanism as the card
  description.
- **The member-count pill is frosted glass** — a `BackdropFilter` behind a
  white-at-18% fill. Its Figma fill is only white-at-10%, which reads as
  nearly invisible without the blur, so the blur is load-bearing rather
  than decorative.

### Conventions this feature introduced

- **`comman/widgets/search_top_bar.dart`** — the gradient search bar,
  extracted from `FeedTopBar` (which is now a thin wrapper binding it to
  `FeedFilterBloc`). Both tabs use identical chrome in Figma. Its pinned
  `fontSize`/`height: 1.0`/`strutStyle` trio is the hint-centring fix
  documented under "Feed / Dashboard" — don't unpick it.
- **`comman/rich_text_spans.dart`** — `boldSpans()` renders `**bold**` runs,
  per the designer's "important words in the description will be bold"
  (`921:21875`). Mock copy carries the markers.
- **Subscribed communities pin to the top** (`911:20521`) via
  `CommunitiesState.pinnedFirst`, and wear a **`PinBadge`** — a frosted-glass
  disc with Material's `push_pin`, top-left of the cover opposite the member-count
  pill (`CommunityCover.pinned`, set from `access.isSubscribed`). The glyph is a
  stand-in: Figma only says the card "will be pinned" and its mark couldn't be
  exported.
- **`NavBarItem.badgeCount`** drives the bottom-nav bubble. Only the
  Communities badge is real (sum of unread announcements); Figma also shows
  one on Feed, which is absent rather than faked because the feed has no
  unread count yet.

**`Container(alignment:)` expands to fill.** It wraps the child in a bare
`Align`, so chips and pills built that way stretched full-width inside a
`Wrap`/`Row`. Use `Center(widthFactor: 1)` for anything that should hug its
label — this bit the tag chips, the announcement tag and the plan buttons.

### Inside a community

`CommunityDetailScreen` is **the Feed, scoped to one community** — literally
`FeedListView`, the same widget the Feed tab uses, so cards, reactions,
search, filter, refresh and paging are identical by construction. Only the
top bar differs: `SearchTopBar` gained optional `onBack`/`title`, which only
a *pushed* feed sets (the two tabs sit in the nav shell and pass neither, so
their chrome is untouched).

**A taller bar must raise `toolbarHeight` or it overflows.** `SliverAppBar`
cannot size itself to its `flexibleSpace`, so the title row has to be paid
for explicitly: `FeedListView` takes a `toolbarHeight` and the community
screen passes `SearchTopBar.heightFor(context, hasTitle: true)`. That helper
*measures* the row against `MediaQuery.textScalerOf` rather than adding a
flat 30px — at a large system font scale a constant would clip the title.
`test/community_top_bar_test.dart` pins both the fit and the overflow it
replaced.

**`FeedBloc` and `FeedFilterBloc` are `@injectable`, not `@singleton`** —
the one deliberate deviation from the bloc convention above, and it is
load-bearing. The community screen scopes its own pair via
`BlocProvider(create: (_) => locator<T>())`, so entering a community cannot
clobber the Feed tab's posts, scroll offset or search text. `main.dart` is
unchanged and still yields one app-lifetime instance for the tab; every
other `locator<FeedBloc>()` call now returns a **new** bloc, so don't add
one expecting the shared instance. `ReactionTypeCatalog` stays
`@lazySingleton`, so reaction types are still fetched once across both.

Every consumer (`FeedPostCard`, `PostReactionBar`, `showReactionsSheet`,
`feedBodySlivers`) resolves its bloc from `context`, so the
scoped provider redirects the whole subtree with no further changes.

The route passes the whole `CommunityModel` via `extra` (like
`/subscription-detail`), falling back to the `:id` path parameter for a cold
deep link. The error-retry in `feedBodySlivers` passes
`state.communityId` — without it a failed community feed retried as the
*free* feed.

### Final-page pass (Home, Communities top bar, Subscription Detail)

Everything under this heading was matched against Figma's **Final** page with
goldens (`test/*_goldens_test.dart` → `build/profile_goldens/`). **Where it
disagrees with older text below, this wins** — the `WORKING` page holds earlier,
different versions of these screens.

* **Top bar** (`comman/widgets/search_top_bar.dart`, shared by Feed and
  Communities): 62px of content under the status bar (`baseHeight`), a 36px
  glass field (white 12% fill, white-18% hairline, r10.55), exported search and
  filter glyphs, a 23px filter chip and a 29px bell disc. The unread badge is **not** Figma's 6.5px dot with a 4.46px "3" (unreadable with a real count): it is a 19px red pill with a 10px bold number (sized in the widget — `TopBarTypography.light` is a `static final`, which a hot reload never rebuilds, so a change made only there looks like it did nothing), ringed in the bar's teal and hung off the disc's top-right corner.
  Text styles live in `TopBarTypography` (`context.topBarType`); the hint is
  Poppins in Figma, approximated with Inter. The first card sits 20 below it.
* **Post card** (`FeedPostCard`): r20, a 0.5dp `#A5D3D3` hairline (Figma's
  `#108B8B` stroke renders as one device pixel at 2x), 35px avatar, **video/
  embed** media at 16:9 (`PostMediaModel.aspectRatio`; Figma's 332:171 proved
  too short for the YouTube controls — see that note) while **images show
  whole at their own ratio** (see "Images are sized to the picture"), 37px
  thumbnails veiled with white 20%, a 17.8px `#F5F6F9` hashtag pill.
  `Container(alignment:)` makes that pill fill the Wrap — it uses a
  width-hugging `Center`.
* **Subscription Detail**: same chrome as Edit Profile — `TealSheetScaffold`
  (the ticket hero, sheet 56px under the status bar here, 61 on Edit Profile),
  `TealSectionCard` (the one teal-header/`#F6F6F6` card, shared with tickets),
  `DetailCell` with exported glyphs (`assets/icons/sub_*.svg`). Only the red risk
  notice is shown for Intraday: the amber "~70% accuracy" banner is blank in
  Figma and was removed from the data. The cover image gets a scrim that is
  solid `#108B8B` on the left and clears to the art on the right.
* **Row taps**: a subscription row opens its detail; only the Renew pill
  renews. (An earlier pass sent a row tap to the purchase flow for an expiring
  plan, which made it impossible to open.)
* **Golden tests that touch network images** can't use `cached_network_image`
  (its cache needs sqflite/path_provider). Pre-seed
  `PaintingBinding.instance.imageCache` with `CachedNetworkImageProvider(url)`
  keys — see `subdetail_goldens_test.dart`.

### Subscription Detail screen

`pages/communities/subscription_detail/` — reached from the Profile tab's
"My Subscription" rows, routed at `/subscription-detail`. Receives the full
`CommunityModel` via `state.extra`. Shows four sections: a community card
header (cover image + name + "Active" pill), Plan Details (plan, amount,
dates, auto-renew toggle), Transaction Details (ID, paid date — the payment-method cell was removed on
request, along with `SubscriptionInfo.paymentMethod`,
Download Invoice), and What You Get (reuses `BenefitCheck` + `boldSpans`).

`SubscriptionInfo` (`domain/model/community/subscription_info.dart`) is a
plain class holding plan, transaction and auto-renew data — optional on
`CommunityModel`. Mock data lives in `CommunitiesMockDatasource`.

**Chrome is the auth pattern, not a Material `AppBar`** — the teal grid
(`auth_header_bg.png`) bleeds behind the status bar and a white sheet with
rounded top corners carries the content, back arrow inside the sheet. It's
`comman/widgets/teal_sheet_scaffold.dart` (`TealSheetScaffold` +
`SheetBackArrow`), shared with Edit Profile; the section card
(`TealSectionCard`) and the grid cells (`DetailCell`, `GridVRule`,
`GridHRule`) live in `comman/widgets/` for the same reason.

`SubscriptionDetailTypography` (`context.subscriptionType`) holds the
screen's text styles, following the same `ThemeExtension` pattern as
`CommunityTypography`. Note the detail cells **invert** the usual
emphasis: the label is bold near-black and the value beneath it is the
quiet grey. `label` is capped at 12 — at 13 "Amount Paid" wraps to two
lines, and Figma keeps it on one.

A detail cell is `[teal disc] label / value`, with the disc **inline to
the left** and the value indented under the label, not under the disc.
Cells are separated by full-height 1px rules (`GridVRule`, which needs the
`IntrinsicHeight` above the `Row`), rows by `GridHRule`. Auto-renew takes
a double-width cell — Figma has no third item on that row and no rule to
its right.

#### Welcome Kit

Figma `Frame 2121453573` adds onboarding material **between** the invoice
button and the help link: "Watch before you start" (intro + video rows),
"Capital Allocation" (a figure on a mint plate, then "Strategy at a glance"
tiles), risk notices, then — *after* "What You get" — a blue disclaimer and
the centred teal mission sign-off.

That interleaving is why it is **two widgets, not one**:
`WelcomeKitSection` renders everything up to the benefits list and
`WelcomeKitFooter` everything after, with `SubscriptionDetailScreen` owning
the order. Don't merge them without moving the benefits list too.

**The Welcome Kit is backend-owned — `GET /mobile/communities/{id}/welcome-kit`.**
Admins author it (Figma's "Create Welcome Kit" admin frames), so each paid
community has its own. It used to be a design sample keyed by slug
(`WelcomeKitDemoDatasource`); that matched only communities whose slug
contained `intraday`/`investor`/`academy`, so **every other subscription
showed no kit at all** — the bug that prompted the real wiring — and it is
deleted. The chain is the usual one: `CommunitiesRemoteDatasource.getWelcomeKit`
→ `CommunitiesRepository.getWelcomeKit` → `GetWelcomeKit` →
**`WelcomeKitBloc`**, which is `@injectable` (route-scoped on
`SubscriptionDetailScreen` via `BlocProvider(create:)`, **not** a singleton, so
one subscription's kit can never show under the next). `SubscriptionDetailView`
is the screen minus its bloc, public so goldens/tests can supply a ready one.

Contract details that shape the code (all from the OpenAPI spec):

* **404 and 403 are "no kit", not errors.** 404 = nothing published, or the
  free community; 403 = no active subscription. The datasource returns `null`
  for both and the section is simply absent. Only a real failure becomes
  `RequestState.error` and shows the small "Couldn't load" + Retry row.
* **Every section is optional** (`watchBeforeYouStart`, `capitalAllocation`
  can each be `null`; lists can be empty) — the model is all-nullable/empty and
  the widgets render only what exists.
* **Lists carry `priority`** and are sorted by it client-side too, so a
  reordered payload can't reorder the screen.
* **Text fields are raw markdown** (`introMarkdown`, descriptions, notice
  bodies, `whatYouGet`). `comman/markdown_text.dart` normalises the subset the
  editor emits (bold stays bold via `boldSpans`; bullets, headings, links and
  italics collapse to plain text) — **links aren't tappable and italics aren't
  italic**; reach for a real markdown package if kits start leaning on that.
* **Notice `type` is `normal`/`warning`** → `NoticeTone.info` (teal "i" card)
  / `danger` (red triangle). The old amber tone is gone: the API has no such
  type.
* **The capital caption is split out of `description`.** The design has a short
  label ("Recommended capital") above the paragraph, but the API has one
  `description` field, and admins type the label on its first line. A first
  line ≤48 chars that isn't a sentence becomes the caption; otherwise the whole
  text stays the description rather than inventing one.
* **Videos carry no title** in the documented payload (`url`, `videoId`,
  `embedUrl`, `thumbnailUrl`), so a row reads "Watch video N" unless the
  backend sends a `title`. Tapping a row opens `url` externally.
* **"What You get" comes from the kit** (`whatYouGet`), falling back to the
  catalog's `community.benefits` when the kit has none.

`WelcomeKitFooter` — the blue "understand the trading process" banner and the
two-line mission sign-off — is **fixed design copy**, the same under every
kit in Figma and with no API field, so it lives in the widget, not the model.

Two details worth not "fixing": the stat grid is a `Wrap` of half-width
tiles rather than a `GridView`, because Investor's **five** stats must
leave the last tile half-width (the design does this) instead of stretching
it; and the notice banners share one widget driven by `NoticeTone`, which
selects plate, hairline, ink and icon together.

**These colours and sizes came from a screenshot, not Figma** — the Figma
MCP was unavailable (it authenticates by OAuth, so a pasted PAT can't be
used). The `AppPalette` "Welcome Kit" block and the new
`SubscriptionDetailTypography` entries are screenshot-derived and flagged
as such; re-verify them when Figma is reachable. Video thumbnails fall back
to a play glyph on a dark plate, since nothing supplies the artwork.

**There is no auto-renew.** Figma draws an Auto-renew cell and switch; it was
removed on request (a plan is renewed by buying it again), along with
`SubscriptionInfo.autoRenew` and its icon. "Valid till" is a full-width row.

**Every filled surface is `AppPalette.primary`** — section headers, the
detail icon discs, the card scrim, the Download Invoice button. An earlier
pass invented a darker `subscriptionHeader` teal for them; it was removed
rather than left as a near-duplicate of the brand colour, same correction
as the Profile menu rows' icon discs.

The card scrim over the cover art is **horizontal**, not bottom-up: the copy sits
on the left, so a vertical fade would wash out the name while leaving the
right side unreadable. The "Active" pill is green-on-white, not the
white-on-green the community cards use.

**Download Invoice is real.** Each community row of `GET /auth/mobile/me`
carries `invoice {id, number, issuedAt, amount, currency, downloadUrl, downloadPath, fileName}`
for the member's **latest purchase** — or `null` when an admin added them and
they never paid through the app. **The button is always drawn** (Figma has it
there, and hiding it made members ask where it went): with no invoice it is dimmed
and a tap says 'No invoice is available for this subscription yet.' It lands on `CommunityModel.invoice`
(`SubscriptionInvoice`) via `fromMembershipJson`, and the repository merge copies
it across from `/me` (the catalog row never has it). The tap does **not** use the
`downloadUrl` in `/me`: that signed link lives ~5 minutes from when `/me` was read
and can be null, so `InvoiceDownloadBloc` (`@injectable`, route-scoped on
`SubscriptionDetailScreen` beside `WelcomeKitBloc`) calls the invoice's
**`downloadPath`** exactly as sent (`/api/v1/payments/receipts/<id>/download`,
`InvoiceDownloadEvent.requestedPath`) → `{url, fileName}` **on every tap** — the same
routine, and the same path form, as Transaction history. `downloadPath` was added to
`/me` on 2026-12-11 (`mobile-api-update-invoice-download-path.md`); against a backend
without it `SubscriptionInvoice.downloadPath` is null and the tap builds the same
request from `invoice.id` (`InvoiceDownloadEvent.requested`) — **delete that fallback
once the field is deployed everywhere**. A reply that isn't JSON at all is the gateway
(502/503/504, e.g. mid-deploy), not the API, and reads "The server did not respond
properly. Please try again in a moment." (`api_envelope.dart`).

**The file is downloaded inside the app and saved on the device — never opened in
a browser.** `InvoiceRemoteDatasource.download` fetches the link, then the PDF
itself via `ApiClient.downloadBytes` (its own `Dio`, like `putBytes`: **no
session cookie** reaches the storage host; a non-2xx — an expired link — or an
empty body throws rather than saving an error page). The bloc state carries
`InvoiceFile {fileName, bytes}`; the button's listener hands it to
`FilePicker.saveFile(bytes:, mimeType: 'application/pdf')`, which is the OS's own
save dialog (Files/"Save to Files" on iOS, the system create-document picker on
Android — no storage permission needed). A cancelled dialog is silent, success
says "Invoice saved.", and the bloc is `reset` right after so it never holds the
bytes. Rules: one request at a time (spinner; a second tap asks for nothing);
`SubscriptionInvoice.toJson` omits `downloadUrl`; the log interceptor masks
`downloadUrl` and the receipts `download` response. Invoices have their own
`InvoiceRepository` / `InvoiceRemoteDatasource` / `DownloadInvoice` rather than
widening `CommunitiesRepository` (several test fakes implement it). Pinned by
`test/invoice_download_test.dart` and `test/invoice_file_download_test.dart` (a
real local HTTP server). The services invoice saves the same way (see "Services"). Not built: an in-app PDF viewer, and showing the invoice's own
number / date / amount in the Transaction card — it still shows the stand-in
receipt from `DemoSubscriptionDatasource`, which the real invoice could replace
in part.
"Need help with this plan?" navigates to the Help & support placeholder.

## Profile

The Profile tab (`pages/dashboard/profile/`) is built from Figma's mockup
(`893:15731`, found in a cached page dump so it cost no fresh Figma quota):
an avatar header, then five titled sections (My Subscription, Account,
Support, Finskool21, Settings) of a single reused row shape.

**Every row is the same widget** — `ProfileMenuRow` (18×18 icon box, title +
subtitle, a trailing slot). What differs per row is only the trailing
widget: a chevron (default, most rows), a `Switch` (Notifications), a
"Renew" pill (an expiring subscription), or a count badge (My tickets).
`ProfileSectionCard` wraps a section's rows in the title + white-card +
divider chrome, mirroring the Reactions-sheet divider convention already
used elsewhere.

**No new bloc for the screen.** It composes two existing blocs in the
widget layer, same pattern `CommunitiesScreen` already uses:
`AuthenticatorWatcherBloc` for identity, and `CommunitiesBloc` filtered to
`access == subscribed` for the My Subscription rows.

**Two notification switches** — see "Push notifications": "Notifications" is the
master push switch (`PushSettingsBloc`); "Post alerts" is
`UserModel.postNotificationsEnabled`, still on `AuthenticatorWatcherBloc`
(`notificationsToggled`), which now `PATCH`es `/auth/me/notifications` before
caching.

**Subscription expiry is mocked on `CommunityModel`.** `subscribedUntil:
DateTime?` drives two derived getters — `subscriptionStatusLabel` ("Active
till 31 Dec 2026" / "Expires in N days") and `needsRenewal` (< 14 days,
which is also what swaps the row's chevron for a Renew pill). Figma's own
Profile mockup shows **three** communities subscribed (Intraday, Investor,
Finskool21 Academy) — `CommunitiesMockDatasource` matches that exactly
rather than inventing a different mock, so Investor and the Academy are
subscribed there too, not just locked-with-plans.

**"Renew" reuses the purchase flow.** There's no dedicated renewal screen
designed, so tapping Renew starts the same mocked purchase →
compliance-skip → payment-success path a fresh purchase takes, just from an
already-subscribed community. If a real renewal flow gets designed later,
that's the call site to change.

### Final-page Profile (the shipped look)

Source: Final page, frame `Profile` (`1372:1676`) — **not** the `WORKING`
page's profile, which is an older, different design. Everything below was read
with figma-mcp-rust and checked against Figma's render
(`test/profile_goldens_test.dart` → `build/profile_goldens/profile.png`; it
matches pixel for pixel).

* **Header** `ProfileHeader`: the same `ticket_hero_bg.png` as the ticket
  screens, a white sheet 61px under the status bar (from `MediaQuery`), the
  107px avatar straddling the seam, name Manrope 700 · 22 `#108B8B`.
* **Rows** `ProfileMenuRow`: a 36px `#108B8B` tile with Figma's exported white
  glyph (`ProfileGlyphs` → `assets/icons/profile_*.svg`), title Inter 600 ·
  13/18, subtitle Inter 400 · 11/15. Cards are `#F6F6F6`, r16, with a soft
  shadow; section labels are upper-cased Manrope 700 · 11 at 0.88 tracking.
* **Renew** is a green `#34C759` pill with a chevron; "Expires in N days" is
  red `#E10200`. The switch is `ProfileToggle` (40x24, `#108B8B`), not a
  Material `Switch`.
* **Privacy & security** was drawn and shipped, then **removed on request**: it duplicated "Terms & privacy policy", which opens the same Privacy tab. The route constant and `GoRoute` stay unused.
* **Log out** is not drawn in Figma and stays below the cards.
* `ProfileTypography` pins `letterSpacing: 0` (see the ticket note — the
  ambient 0.25 widened every row by ~4px).
* The avatar is the user's photo or initials; Figma's cartoon face is a
  sample, not a default for everyone.

### Motion

* **Routes**: `utilities/page_transitions.dart`. Apple platforms keep the
  Cupertino transition (it carries the interactive swipe-back, which a custom
  builder would drop); Android gets `PremiumPageTransitionsBuilder` (slide +
  fade with a parallax on the covered page). Whole-screen *replacements*
  (splash, login, signup, dashboard) use `fadeThroughPage`.
* **Tabs**: `AnimatedIndexedStack` fades the incoming tab in. Each child is
  wrapped identically whether active or not — swapping a wrapper in and out
  would change its element type and discard the tab's state.
* **Entrance**: `FadeSlideIn` staggers the profile cards. The nav item's disc,
  glyph, label and underline animate together on select.
* **Platform views**: don't wrap a native view (the YouTube/Instagram embeds)
  in `Opacity`/`FadeTransition` for longer than a blink — compositing a
  platform view under a layer is what once drew a video over the nav bar.

### Edit Profile

`pages/dashboard/profile/edit_profile/`, routed at `/edit-profile` — Figma
`Frame 2121453561`. Wears the shared `TealSheetScaffold` chrome: centred
avatar + camera badge, a "Personal Details" `TealSectionCard` holding the
auth screens' own `AuthTextField`/`PhoneField`, then a read-only "Verified
with SEBI" pair built from `DetailCell`.

`EditProfileBloc` (`bloc/profile/edit_profile/`, `@singleton` like every
other form bloc) validates **on submit** via `Validators`, keeps per-field
`String?` errors cleared by their own `*Changed` event, and saves through
the `UpdateProfile` usecase. **Saving is local-only** —
`docs/auth_api_doc.md` has no profile-update endpoint, so
`AuthRepository.updateProfile` just rewrites the cached `UserModel`, the
same category as the notifications toggle. On success the *widget* fires
`AuthenticatorWatcherEvent.authCheckRequest()` so the Profile header
re-reads that cache; the blocs never call each other.

**`prefill` must not be read back synchronously.** `bloc.add()` only
queues, so the screen fills its `TextEditingController`s from a
`BlocListener` gated on `!isEditing` — that catches the prefill and a
successful save without fighting the cursor mid-type. The bloc's `_seed`
splits the cached `+918866996655` into a `Country` and a bare national
number, since the chip renders the dial code separately.

The header **pencil toggles `isEditing`** and stays a pencil in both
states; fields are read-only until it's on. Committing is the job of the
Save / Discard pair (`EditProfileActions`) that appears *between* the
Personal Details and SEBI cards while editing, plus the amber
`PhoneChangeNotice` below SEBI. `AuthTextField` and `PhoneField` gained
optional `controller`/`enabled` params for this; both default to the old
uncontrolled, always-enabled behaviour so the auth screens are untouched.

**"Save Changes" is deliberately not gated on "something changed."** Figma
shows it solid teal the moment edit mode opens, and a save with no edits is
a harmless rewrite of the same cached values. An `isDirty` getter was
written and then removed rather than left unused. "Discard Changes"
re-seeds from `EditProfileState.user` (the retained prefill source) and
leaves edit mode; `_submit` re-anchors that field on the saved user, or
a later discard would revert to pre-save values.

`PhoneChangeNotice` shows whenever editing, not only once the number is
dirty — it explains what *would* happen, which is only useful beforehand,
and Figma shows it with the number untouched. Nothing implements that
re-verification flow yet; the copy is a promise the app doesn't keep.

**Prefill is seeded synchronously.** `EditProfileState.fromUser` is a pure
function; the screen fills its controllers from it in `initState` *and* the
bloc's `prefill` uses it. A listener alone fails on a revisit (singleton bloc,
same values, no state change → fresh controllers stay blank). The screen also
re-prefills when `AuthenticatorWatcherBloc` delivers a user, unless editing.
`_resolve` no longer emits `authenticating` when a cached user exists, so a
background `/me` refresh can't null the user mid-screen.

**The profile photo is a real upload** (`upload_user_profile.md`). The camera
badge — on Edit Profile and on the Profile header — opens `showPhotoSourceSheet`
(Camera / Gallery; **there is no "Remove"**: the API can only replace a
picture). `changeProfilePhoto` picks with `image_picker` at **512px / q85** (the
guide's size) and dispatches `EditProfileEvent.avatarPicked` → `UpdateAvatar` →
`AuthRepositoryImpl.updateAvatar`, which does the three calls:

1. `GET /auth/me/avatar/upload-url?filename=me.<ext>` → `uploadUrl` + `publicUrl`;
2. `PUT` the **raw bytes** to `uploadUrl` via `ApiClient.putBytes` — its own
   `Dio`, so **no cookie and no `Authorization`** reach the storage host
   (pinned by `test/avatar_upload_test.dart` against a local server);
3. `PATCH /auth/me/avatar {avatarUrl: publicUrl}`.

**Step 3 runs only if step 2 succeeded** — a saved URL for a file that never
uploaded is a broken image on the profile. A failure anywhere is retried from
step 1 (the link lives ~5 min, so it is always requested just before use). The
server doesn't validate the file yet, so the repository does, **before any
request**: JPG/PNG/WebP only, ≤5 MB, and the filename carries the real extension
(it becomes part of the stored name). From the PATCH response only `avatarUrl`
is taken (`copyWith(avatarUrl:)`), so it can't overwrite the local-only
name/email/phone edits or `memberSince`; it is then cached. Each upload gets a
fresh URL, so `UserAvatar` (now network-only) can never show the old picture
from the image cache. The earlier on-device-only photo machinery
(`UserModel.avatarLocalPath`, its prefs key, the documents-directory copy,
`path_provider`) is **deleted** — don't bring back a local overlay: it would hide
the server's picture on another device.

**The SEBI date of birth and PAN come from the server.** `SebiDetailsSection`
reads `KycBloc` (`GET /auth/mobile/me/kyc`): the date as `d MMM yyyy` and the
**masked** PAN (`XXXXXX234F`) — the app never has the full PAN. Until the member
has submitted them (their first paid community), or while it loads, each shows
an em-dash, with a *Please complete KYC* button when it is owed. Read-only; the footer still says to contact support to change them
(`PUT` exists but isn't wired).

**Menu rows with no destination designed** (About &
SEBI info, Help & support, Give feedback, Terms &
privacy policy — Edit Profile and My tickets are now built, see above and
"Support tickets") — routed to one
shared `ProfilePlaceholderScreen`
parameterized by title, rather than seven near-duplicate files. Same
"no design provided" approach as `CommunityDetailScreen`, just factored for
reuse since there are several here instead of one. "Share the app" is in
this set too: **`share_plus` isn't a dependency**, so real sharing is out
of scope until it's added.

`EDIT_PROFILE_ROUTE_PATH` was fixed from `"edit-profile"` to `"/edit-profile"`
while wiring it — it was the one route constant missing its leading slash,
and this is the first time anything actually routes it.

### Info screens: About & SEBI, Terms & privacy, Help & support

`pages/dashboard/profile/info/`. **About & SEBI info** (`1554:8149`) and **Terms
& privacy policy** (`1554:8682`) are drawn in Figma on the Final page; **Help &
support is not**, and is built from the same blocks so a designer can restyle it
without restructuring. Shared chrome is `InfoPage` — the teal hero with the
title *inside* it, a translucent 34px back button, and a white sheet 84px under
the status bar (not `TealSheetScaffold`, whose arrow sits on the sheet and
whose offset is 56–61). Blocks: `InfoPlate` (`#F6F6F6` r16), `InfoRow` (36px
white icon tile · title · subtitle · chevron), `InfoSectionLabel`, `InfoHairline`.
Text is `context.infoType` (`InfoTypography`), colours the `AppPalette` "Profile
info screens" block; the `info_*.svg` glyphs are Figma's own exports.

**All content is placeholder.** There is no endpoint, so
`ProfileInfoDemoDatasource` supplies it behind `ProfileInfoRepository` (sync,
read with `locator<…>()`; becomes `Future<Either>` + a bloc when a backend
exists). The About copy and the legal texts come from the compliance PDF
(see below); **the Help FAQs are still invented and must be replaced with
approved copy before release.** Same category as
`DemoSubscriptionDatasource`: delete it when the real source lands.

* The Terms screen's two tabs (`LegalTabs`) and the FAQ accordion (`FaqList`)
  are local `State`, not blocs — which tab/row is open is transient UI.
  `/profile/terms-privacy?tab=privacy` opens on the Privacy tab (the About
  screen's "Privacy policy" row uses it).
* Call / email / directions go through `url_launcher` (`openExternal`) and say
  so in a snackbar when the device can't handle the link. The registration
  number copies to the clipboard.
* **The compliance documents are in the app, under Profile → Compliances** (their own
  card after Settings; they used to sit in Settings).
  "Finskool21 App – Compliance Documents" (7 Nov 2026) supplies all of it. The
  About screen's old *Documents* list is **gone** (it moved to Settings, and
  `SebiInfo.documents` was deleted): Compliances now holds **Disclosures**,
  **Investor charter**, **Refund policy** and **Terms & privacy policy**. The PDF has
  **no standalone refund policy**: `refund_text.dart` is its "5. No refunds" Terms
  clause verbatim — swap it if a separate policy is written. The first two, and the
  *full* Terms & conditions and Privacy policy (reached from "Read the full text"
  under the short tabs), are one screen, `PolicyDocumentScreen`, routed at
  `/profile/documents/:kind` (`PolicyKind.slug`: `disclosures`,
  `investor-charter`, `refund`, `terms`, `privacy`). A document is a list of `PolicyBlock`s
  (heading / label / paragraph / bullets / links) in `data/datasource/policy_texts/`,
  read through `ProfileInfoRepository.policy(kind)`. The short two-tab screen
  carries the PDF's section 5 verbatim. Text is the PDF's, so a change to the
  legal copy is a change to that PDF first. **Check with the owner before
  release:** the Disclosures bullet that says the analyst "*have received* any
  compensation for products or services other than investment banking…" (missing
  "not", unlike every bullet around it) is transcribed as written; the Privacy
  policy points to **Profile > Delete account** (now a real row — see below, but
  it is an email request, not an API call); and the SEBI "list of registered RAs" link is the general intermediaries page,
  since the PDF gives no URL. Pinned by `test/policy_documents_test.dart`.

**Logout** is drawn like the cards around it (a red-tinted 48px plate, red icon
and label — `LogoutButton`) and asks first: `showLogoutDialog` resolves `true`
**only** on the explicit "Log out" button; Cancel, a tap outside and system
back all resolve `false`, so a stray tap can't sign the user out
(`test/logout_dialog_test.dart`). The Profile screen dispatches
`AuthenticatorWatcherEvent.signOut()` only after that `true`.

### Bottom nav — real avatar, not a fourth icon

`NavBarItem` takes either `icon: IconData` or `customIcon: Widget`
(mutually substitutable, `customIcon` wins). The Profile tab passes
`UserAvatar(user: ..., radius: 16)` — Figma's nav bar has **no glyph** for
that tab at all, just a filled circle, i.e. a real photo. Selection is
therefore a *ring* on that tab (a border) rather than the filled-disc
treatment the icon tabs get, since a solid circle behind a photo would hide
most of it.

**The nav glyphs are Figma's own exports** (`assets/icons/nav_*.svg`, from
`iPhone 16 - 12`). Performance's glyph is a node *named*
`search-alt-2_svgrepo.com` but drawn as the trend arrow, and that arrow is what
ships — an earlier note here called it a placeholder and kept a Material icon.
Tabs hug their labels and sit `space-between` inside a 42/29px gutter, not in
four equal columns; that asymmetry is Figma's.

### `UserAvatar` — shared, not duplicated

`comman/widgets/user_avatar.dart` (network image with an initials
fallback) is used by the Profile header, the bottom nav's Profile tab, and
is the natural place to add any future avatar-editing UI — don't re-inline
this logic a third time.

### Figma access, as of this feature

The MCP server disconnected mid-session and the REST token in use expired
(403). A fresh token was supplied and confirmed working with one call, but
the very next batched request 429'd, and **stayed 429 for 15 straight
minutes of retries at 30s+ spacing** — tighter pacing (15-20s) was tried
first and failed faster. Take "the token works" as meaning only that
specific call succeeded, not that the session is usable; budget for this
when a future task needs Figma mid-implementation.

This screen's structure (positions, copy, section/row hierarchy) came from
a cached page dump; **colors then came from a user-supplied reference
screenshot** (not Figma directly) once the token stayed blocked —
`profile_typography.dart` and the palette tokens under "Profile" are
screenshot-derived, flagged as such, and worth re-verifying against Figma
once it's reachable. **Icons are still Material stand-ins** — the
screenshot showed *that* icons exist (dark-teal circular discs, white
glyphs) and confirmed their color/shape, but not the actual glyphs
themselves; `profile_icons.dart` records the exact source node id for
each so exporting and swapping is mechanical.

## Services

The **Services** tab (`pages/services/`) replaced Performance in the bottom bar.
It lists what the support team can quote for (`GET /mobile/services/catalog`),
each with **Enquire now**. Flow: enquire → a *service request* (`SR-12`) is
created → member and admin chat → admin sends a **quote** → member pays through
Razorpay → request is `paid` → admin closes it → member rates once.
Contract: `service_module.md`.

**Performance moved to the community card** — an outlined 124x42 button beside
the CTA (`PerformanceButton`), pushing `/community/:id/performance`
(`PerformanceScreen` — see "Performance").

Layers follow the usual chain: `services_remote_datasource` →
`ServicesRepository` → 16 usecases in `domain/usecases/services/`. Chat, history
and mark-read are **socket-only** over the *same* `TicketsSocket` as tickets
(actions `service.message.send`, `service.history.get`, `service.read`; events
`service.created|message|updated|read`, which carry a top-level `requestId`).
One connection, one 30-frames/10s budget — don't open a second socket.

Blocs, one per responsibility (`bloc/services/`): `ServicesCatalogBloc`,
`ServicesFilterBloc`, `ServicesUnreadBloc` (all `@singleton`; the shell starts
and stops unread with the session) and the route-scoped `@injectable`
`ServiceEnquiryBloc`, `ServiceRequestsBloc`, `ServiceChatBloc`,
`ServicePaymentBloc`.

* **Enquire is immediate.** The card creates the request with a standard
  `needs` line and an `Idempotency-Key` per service; `409
  SERVICE_REQUEST_ALREADY_OPEN` finds the open one and the dialog says so.
* **Quotes live in the bloc, not the message.** A quote message carries only
  `quoteId`; `ServiceChatState.quotes` holds the live status (superseded,
  expired, paid, cancelled), so a card updates without a refetch. Only an
  `active` quote on an open request shows **Pay**.
* **Payment** — contract `quote-service.md`. Billing sheet → `POST
  /:id/quotes/:quoteId/pay` → Razorpay Checkout (`razorpay_flutter`, driven from
  the widget layer in `RazorpayCheckout`) → `POST /:id/payments/verify`.
  **Trust the server, not Checkout**; order `amount` is **paise**, everything
  else rupees, and the amount is never computed or edited in the app.
  * **Pay is offered only for an `active` quote on a `quote_sent` request**
    (`ServiceChatState.payableQuote` checks both); the card shows a live
    countdown (`QuoteCountdown`) but the *status* is always the server's.
  * **Billing sheet:** name ≤150, state required (from `/gst-states`, cached for
    the run in the datasource), GSTIN optional — 15 chars, valid pattern **and
    its first two digits must equal the state's code**, address ≤300. The last
    details are remembered locally (`StorageKeys.lastBilling`, cleared on
    logout) and pre-fill the sheet. A **422 reopens the sheet** with each message
    under its own field, because the sheet closes before `/pay`.
  * **`verify` decides the screen, not Checkout.** `ServicePaymentBloc._confirm`:
    network errors are **retried 1s/2s/4s/8s** (it is idempotent), then it keeps
    the proof and refetches the request (the server usually has it via Razorpay's
    webhook); a `PAYMENT_SIGNATURE_INVALID` is final — no retry, no proof kept.
    Only `status == paid` **and** an invoice is `done` (→ the "Payment received"
    sheet: amount, invoice number, **Download invoice**). Anything else is
    `underReview` — money arrived but wasn't applied (quote replaced/expired
    mid-payment) — shown as "We received your payment… you do not need to pay
    again"; **never offer a second payment**. A "Confirming your payment…" overlay
    covers `verifying`.
  * **Invoice:** `GET /:id/invoice` returns a *minutes-long* link, so it is
    requested on the tap, never cached. `ServicesRemoteDatasource.getInvoice`
    downloads the PDF at once (`ApiClient.downloadBytes`, no cookie) and
    `downloadInvoice` hands the bytes to `FilePicker.saveFile` — the device's
    save dialog, **not a browser** (same as the community invoice).
  * **Checkout options** follow the guide: `order_id` always passed, theme
    `#108B8B`, `retry {enabled, max_count: 3}`; cancel is `Razorpay
    .PAYMENT_CANCELLED` (code 2 in this plugin) → quiet idle, not an error.
  * The chat **refetches the request on foreground** (a payment confirmed while
    the app was away shows as paid) and the Razorpay proof is **redacted from
    logs** (`razorpaySignature`, `razorpayPaymentId`).
  * Tests: `service_payment_bloc_test`, `billing_sheet_test`,
    `billing_and_countdown_test`. Not covered (needs Razorpay test mode on a
    device): Checkout itself, UPI intents, killing the app mid-payment.
* Cancel is only before paying; the rating card is a single **Submit rating**
  and only for a `closed` + `completed` request (same call as tickets).
* **The Services bell is the same notification bell as Feed and Communities** —
  `NotificationsUnreadBloc`'s count, opening the inbox. It used to show the
  *services* unread count and open My requests, so the badge differed per tab.
  **My requests** (`/services/requests`) is now the `MyRequestsRow` at the top of
  the list, which carries `ServicesUnreadBloc`'s own count.
* **A service description renders `**bold**`** through `boldSpans`, like a
  community's (it showed the asterisks literally).

**Not in Figma** (built from the ticket chrome, flag for the designer): My
requests list, the chat/quote card, the billing sheet and the payment states.
**Figma fields with no API backing are omitted**: category line, price chips,
"What You Get". **Deviation:** the submitted dialog's "View in My Tickets"
reads "View request" — a service request is not a support ticket.

## Support tickets

Profile → **My tickets**: raise a ticket against one of your communities, chat
with support, rate it once resolved. Contract: `mobile-tickets-integration.md`
(REST under `/mobile/tickets`, chat over `wss://<host>/ws/tickets`). Design:
Figma file *FINSKOOL App*, page **`Final`** (`541:11936`) — **not** the page
named `tickets` (`531:261`), which is the *working* page: cream canvas, lime
accents, a dark-teal button. An earlier build was made from it and thrown
away. The final design is a white sheet over a short teal hero, `#108B8B`
actions and grey `#F6F6F6` cards. Eight frames: list · empty · raise ·
submitted · chat · chat + status popover (in progress) · same (resolved) ·
chat + rating card. Renders to compare against are in `build/figma_final/`
(`F1_list` … `F8_d`); `build/ticket_goldens/` has ours.

```
data/socket/            tickets_socket.dart (service), socket_frames.dart
data/datasource/        tickets_remote_datasource.dart   (REST)
domain/model/ticket/    plain models + enums
domain/usecases/tickets one class per operation
bloc/tickets/           unread/ list/ form/ chat/
pages/tickets/          list/ form/ submitted/ detail/ widgets/
```

**Chat is socket-only — there are no REST chat endpoints.** Send, history and
mark-read all go through `TicketsSocket`, so with it down the member can do
none of them; `TicketChatState.isReconnecting` exists to say so.

### Four blocs

`TicketsUnreadBloc` is the only `@singleton`: it owns the Profile badge and
*starts the socket*, which `DashboardShellScreen` triggers on `authenticated`
and stops on `unauthenticated` (the socket authenticates once, at upgrade — left
open across a logout it would stream the old account into the next one).
`TicketsListBloc`, `TicketFormBloc` and `TicketChatBloc` are `@injectable`
and route-scoped, like `FeedBloc` in a community.

### The socket rules (all from the spec §6.3, all load-bearing)

* **`IOWebSocketChannel.connect(headers:)`, never `WebSocketChannel.connect`** —
  only the IO one can set the `Cookie: mobile_session_id=…` the upgrade needs.
* **Close code 4401 means the session died, not "retry".** It routes into the
  existing `SessionExpiry`, which `AuthenticatorWatcherBloc` already turns into
  a trip to login. Reconnecting blindly would hammer a dead cookie forever.
* **Nothing is replayed after a disconnect.** Every reconnect refetches the
  list, the badge and the open conversation (`mergedWithLatest`).
* **A member's own message arrives twice** (the ack *and* a `ticket.message`
  event, either order). `TicketMessagePatch.withDelivered` is idempotent:
  matched by `clientMessageId`, then `id`. **A retry must reuse its
  `clientMessageId`** — the server stores each `(ticket, id)` once.
* **`Idempotency-Key` on `POST /`**: reused on a plain retry, **rotated by any
  edit** (an edited form is a different submission; reusing the key would hand
  back the first, stale ticket).
* The presigned PUT goes through `ApiClient.putBytes` on its **own `Dio`**. The
  shared one would attach our session cookie and send the app's credential to a
  third-party storage host.

### What the design promises that the backend does not (spec §10)

Decisions already made with the user — don't "restore" the design:

| Figma | Shipped | Why |
|---|---|---|
| "No, reopen ticket" / "Yes, close ticket" | one **Submit rating** button | no reopen, no member-side close; the rating is the only member action |
| "Replies are sent to your registered email" | "Replies appear under My tickets." | no email/push for replies |
| step 3 "Close it when sorted… or reopen it" | "Rate it when sorted" | same |
| Related subscription *(optional)* | required | `communityId` is mandatory |
| *(no Type field)* | **Type** dropdown added | `type` is mandatory; without it everything is an "issue" |
| Description counter /500 | /500 kept | stricter than the API's 2000, deliberately |
| "Need help?" (empty state) | routes to Help & support | no FAQ screen exists |
| avatar illustration beside the member's bubbles | the member's real `UserAvatar` | a chat showing another face as "you" is wrong; `TicketDetailScreen.memberAvatar` overrides it in tests |
| "Replies are sent… email" under the list's "Raise a new ticket" | "You will be notified here when support replies." | same no-email rule as the form |
| "View 3 earlier messages" | "View earlier messages" | the API gives no total |
| chat has two buttons in the rating card | one **Submit rating** (disabled until a star is chosen) | see first row; the ✕ dismisses the card, and a resolved, unrated ticket offers it again next visit |
| "Status changed to In progress" pill | shown **live only** | no status history (§10); can't be rebuilt for a conversation opened later. "Marked as resolved" *is* derived from `resolvedAt`. |
| Stepper "In progress — 05 Oct" | no date | only `createdAt`/`resolvedAt` exist |
| Filter chip counts | shown only once **every page** is loaded | no counts endpoint; a partial count would silently undercount |

The dropdown option sheet, the reconnecting banner, field errors and the
support-bubble attachment chip are **not drawn in Figma**; they are built from
the same tokens and flagged in their doc comments for the designer.

### Design fidelity

Read with figma-mcp-rust from the **Final** page, so tokens are exact rather
than screenshot-sampled (`AppPalette` "Support tickets" block,
`TicketTypography`, `context.ticketType`). Things the node data **cannot** tell
you, measured from Figma's render instead: per-corner radii (bubbles are
**18** with a **4** tail on the sender's side), the 12%-white file chip inside
a member's bubble, dashed borders (3.5 on / 3.5 off), and the hero.

**The hero is a raster, not a gradient**: `assets/images/ticket_hero_bg.png`
(750x270) was cut from Figma's own render, because this server doesn't
serialise gradients and `auth_header_bg.png` is a brighter teal. The status-bar
rows were rebuilt from clean rows (min-brightness anchors, linearly
interpolated) so no clock or battery is baked in. Regenerate it from a fresh
render if the design changes — don't paint over it.

**One page chrome, `TicketSheetPage`**: hero + white sheet (radius 16) whose
top is `MediaQuery.paddingOf(context).top + 61`, never a hardcoded 44, then a
`TicketHeader` (back arrow, title, subtitle) and the body. Each screen has its
own `TicketHeaderSpec` — Figma puts the title at a different y on every frame
(list 17, form 13, chat 15, submitted has none). The back arrow is the
exported `arrow-right` **mirrored**. `overlays:` take floating layers (the
status popover, the rating card) laid out in the page's own box.

Sections ("Ticket details", "Attachments", "Ticket Overview", "What happens
next") are `TicketSectionCard`: a 35px `#108B8B` header over a `#F6F6F6`
body, not the shared `TealSectionCard`, whose teal is `#1E9299`. Buttons span
the content width — Figma draws them 333/335/337 wide on different frames,
which is the design's own inconsistency, and the arrow gap differs per frame
(`arrowGap`: 7 on Submit ticket, 2 elsewhere).

**Overlay state is local, not bloc state**: which of the status popover and
the rating card is up, and how many stars are picked, live in the screen's
`State` (CLAUDE.md "Not everything is a bloc"). A child `Positioned` outside
its parent's box **cannot be tapped** — the ✕ on the rating card sits in an
outer `Stack` on the card's own bounds for that reason.

Three traps that each cost real debugging time:

* **`letterSpacing` leaks in from the ambient theme.** A bare `inter()` leaves
  it unset, so `Text` inherits 0.25 from Material's defaults — wide enough to
  wrap a 301pt line Figma fits on one. `TicketTypography` pins it to 0.
* **`isCollapsed: true` does not zero `contentPadding`.** The global input theme
  sets 16, and `applyDefaults` merges it back. Set `contentPadding: EdgeInsets.zero`.
* **`pushReplacement` orphans the awaited push.** go_router drops a replaced
  route's completer without completing it. My tickets runs the whole chain
  (raise → submitted → ticket) with pops that carry results.

### Tests

`test/ticket_*_test.dart` and `tickets_socket_test.dart`. The socket tests run
against a **real WebSocket server on localhost**, so the cookie header, ack
correlation, backoff and the 4401 rule are exercised on the actual
`IOWebSocketChannel`. Widget tests need `loadAppFonts()` (flutter_test falls
back to Ahem, ~1.5x wider than Inter, and reports overflows real text never
has) and must **create blocs inside `testWidgets`** — a bloc built in `setUp`
lives outside the fake-async zone and its streams never flush.
`SharedPreferenceHelper.init()` is `??=`, so seeding the mock store only works
for the first test; write the value explicitly.

`ticket_goldens_test.dart` (tag `golden`) renders all eight frames to
`build/ticket_goldens/` for side-by-side comparison with Figma exports in
`build/figma_final/`. Figma's frames are different heights (874–998) from the
test's 812, so compare from the top, and note the goldens carry no status bar. It is for eyeballing, not CI: `flutter test --update-goldens
test/ticket_goldens_test.dart`. flutter_test strips `BoxShadow` blur by default
(`debugDisableShadows`), which the helper turns off and restores.

### Figma bridge

figma-mcp-rust talks to a Figma plugin over **port 1994**. If a second
Claude Code session also loads the server, it can't bind the port, the plugin
stays attached to the *first* one, and every call answers "plugin not
connected" — or worse, answers from the other session's file. Check
`lsof -iTCP:1994 -sTCP:LISTEN` and make sure the file open in Figma is the one
you mean (`get_metadata` returns its name).

## Performance

`pages/dashboard/performance/` — pushed from the community card's Performance
button at `/community/:id/performance` (the route passes the community id in
the path and the name in `extra`). **Wired to the real API**
(`mobile-performance-integration.md`): `PerformanceRemoteDatasource` →
`PerformanceRepository` → `GetPerformanceBoards` / `GetPerformanceBoard` →
two blocs. The old `PerformanceDemoDatasource` / `PerformanceReport` are gone.

* **`PerformanceBoardsBloc`** (`@singleton`, `GET /mobile/performance/boards`):
  which communities have a board. Loaded by the shell on `authenticated`, reset
  in `_forgetSession`. `CommunitiesScreen` reads it, so **the Performance button
  appears on any card whose community has a board — subscribed or not**: a free
  member opens the preview. It used to show only on subscribed cards. A failed
  load is quiet (buttons stay hidden) and never blanks a list already held.
* **`PerformanceBloc`** (`@injectable`, route-scoped on `PerformanceScreen`, so
  one community's trades can't show under the next): one board's query —
  `load`, `segmentChanged`, `filterChanged`, `loadMore` — with a `_generation`
  guard that drops a slow answer for a list the member has left.
  **A month filter narrows the summary, the trades and `hiddenCount` together**
  (guide, 2026-11-04 revision — the first version said the month never changed
  the summary; it does). So `state.board` is the **first page of the current
  query** and **every filter change replaces it whole**: the cards and the list
  can never describe different months. `loadMore` only extends `items`. A failed
  filter puts the old filter back and keeps the board. A segment change replaces
  everything and clears the filter (each tab has its own `months`) — **but it does
  not rebuild the screen**: `_switchSegment` keeps the board (for the tab row) and
  sets `isSegmentLoading`, so the tabs stay put and only what is below them shows
  the skeleton; a failed switch returns to the tab being read with a snackbar.
  `INVALID_CURSOR` restarts from page one; `PERFORMANCE_BOARD_NOT_FOUND` is
  "nothing to show", not "try again".

Three kinds, one screen: `intraday` (`OverallPlCard`, the donut card, the note,
`IntradayTradeTile`), `swing` and `investor` (`SwingSummaryCard` with a
hit-rate card per period, `SwingTradeTile`). An `investor` board draws
`SegmentTabs` (Investor / Long Term / US Investment) — the summary, trades and
`hiddenCount` are all per segment. Both kinds share `TradeRow` (the expandable
chrome) and `TradeDetailsGrid`. The summary models are a sealed
`PerformanceSummary` (`IntradaySummary` / `SwingSummary`) and trades a sealed
`PerformanceTrade`; `PerformanceKind` / `PerformanceSegment` parse with a
nullable `from…` like `ReactionTypeX`, so an unknown kind drops that board
rather than failing the list (an unknown *summary* kind is an `ApiException`).

Rules worth not "fixing":

* **Free is not an error.** `access` decides the screen, never the app's own
  subscription list. A free member sees a short trade list, the **same summary**
  as a paid one, and — when `hiddenCount > 0` — the `UnlockSection` (Figma
  `Performance – Intraday (Free)` `1639:2820` / `– Swing Alpha (Free)` `1639:4211`):
  a blurred stand-in list (`LockedPreview` — neutral row shapes, **not** invented
  stock names; blur sigma 3.5 = Figma's 7px radius) under a vertical wash (white ~90% at the top → the page colour `feedBase` at the
  bottom, so the section has **no lower edge or rounded bottom** — it melts into the
  background, as in Figma), with a "Members only" card on top (badge, title, body, three perks, lime→teal
  *View plans →* pill). The words are `UnlockCopy.of(board, shown:)`: intraday
  sells *more trades* ("Unlock N more trades", total = shown + `hiddenCount`),
  swing/investor sell *live* trades. The free list header is the title over
  "Past trades" (swing) or "Showing N of M trades" (intraday) **instead of the
  count pill**, and its rows start collapsed (paid opens the first). *View plans*
  just pops: the plans are on the community's card in the list the screen was
  opened from. Figma's free layout also shows the date range as a dropdown inside
  the summary card; ours keeps the separate From/To row, unchanged.
* **The numbers are the server's.** Nothing is recomputed. The only app-side
  arithmetic is layout (`IntradaySummary.grossFraction`/`chargesFraction`, the
  bar widths) and the donut, which draws both server shares and leaves the rest
  a neutral track — a flat trade is neither profit nor loss, so the shares can
  sum to under 100 and the loss arc must not be "whatever profit isn't".
  `totalCharges` and a trade's `charges` are **positive costs** on the wire and
  are shown negated. With a filter on, `capitalDeployed` stays the same; with no
  trades in the months everything else is `0` and the donut is a bare track.
* **Swing "Target Met" is the exit date, never the CMP**; `cmp` is as of the
  admin's last upload, not live; a null return / CMP / holding days is a dash and
  a null exit date is "Open".
* **S.N. is the admin's.** Rows carry none, and the admin counts **oldest first**
  (guide §3), so for a paid member the first (newest) row is
  `summary.totalTrades` and each next is one less (`serialFor`, passed down by
  `TradeList.totalTrades`). A **free** member's list is a hand-picked subset, so
  nothing can be derived and **no `#` is shown**. With a **month filter** on,
  `totalTrades` is the filtered count, so the numbers restart from it — whether
  the admin renumbers a filtered view is unknown.
* **The Long Term and US Investment tabs are the client sheet, nothing more**
  (`PerformanceSegment.isSheetOnly`; S.N., Theme [/ Sector / Type on Long Term], Date,
  Company, code, Entry, CMP, Returns, Analysis): no summary card
  (period cards, Average Holding Days, Total Trades), and its rows (`SwingTradeTile
  .longTerm`) drop Target, Target Price, Exit Date, Holding Days and the Target Met
  badge — Returns always shows the return. **Theme / Sector / Type isn't in the API
  guide**: `SwingTrade` reads `theme`, `sector` and `type` if the backend sends them
  (joined `A / B / C`; labelled "Theme" on the US tab); until it does the cell is
nc  simply absent. The Investor tab is unchanged. **US prices are dollars** — Entry and CMP on that tab go through
  `formatUsd` (`$1,147.00`); every other board stays a bare number (rupees, no sign).
* **The count pill is the real total** (`summary.totalTrades` — the tab's, or the picked
  months' under a filter), not rows loaded so far (which read "20+" until every page
  arrived). Without a known total it falls back to the loaded rows ("3+" while more pages).
* **Each investor tab has the sheet's own heading** (`PerformanceSegment.dashboardTitle`):
  "<community> Dashboard", "Long Term Dashboard", "US Stocks Dashboard".
* **A period shown twice is shown once**: the admin allowed the same period to be
  added twice and the API sends both; `uniquePeriods` keeps the first per label.
  (The admin bug itself is the backend's to fix.)
* **P/L percentages are signed both ways** — `formatSignedPct`: `+1.23%`,
  `-14.79%`, and a bare `0.00%`. Plain shares (hit rate, the donut split) stay
  `formatPct`. Rupee amounts are unchanged (a profit has no `+`).
* The old "`#01` is the position in the loaded list" note is superseded by the
  S.N. above. Dates are calendar dates (`asDate` builds them from the
  parts, no zone).
* **The month filter is the API's, not a calendar.** `PerformanceMonthFilter`
  (`from`/`to`, `YYYY-MM`, inclusive; a single month is `from == to`) goes out as
  `month=` for one month and `fromMonth`+`toMonth` for a run — never both (422).
  The months offered are `board.months` ("months that have trades, newest first,
  whatever the filter and access"), so an empty month is never offered.
  **Intraday** gets one picker (`All months` or a month); **swing and investor**
  get From / To and a ✕. `MonthFilter` reports a range only once **both** ends
  are set, disables To months before From, and pulls To up if From moves past
  it; the half-chosen state is local widget state, and the screen keys it by
  segment so a tab change starts afresh. While a filter is on, the swing summary
  shows `summary.range` **instead of** the admin's `periods` cards (which never
  change with the filter), and back again when it clears. The cards stay up,
  dimmed, until the filtered answer replaces them.
* **Free + filter**: `hiddenCount` counts only the hidden trades inside the
  picked months, and the free limits are over the whole board, so an old month
  can be an **empty list with `hiddenCount > 0`** — correct; the banner shows.
* **Stock logos**: every row has `logoUrl` (null = the stock isn't in the
  server's table, normal). `StockLogo` keeps its 38px r12 footprint, draws the
  logo with `contain` on white, and shows the initials while it loads and if it
  fails (`CachedNetworkImage`, cached by URL). The guide says "round avatar";
  the intraday design's tile is r12, so that shape is kept for both.
* The margin chip ("5X margin") on the P/L card is **gone**: the API has no such
  field, only `noteText`, which is shown as the banner as sent.

**Not in Figma:** the swing/investor summary, the segment tabs, the month chips,
the free-member banner and the empty/error states are built from the intraday
screen's own tokens (`PerformanceTypography`, the `AppPalette` "Performance
screen" block). Flag them for the designer. The header raster
`assets/images/performance_header_bg.png` was cut from Figma's render and
cleaned; regenerate it the same way if the design changes.

Tests: `performance_models_test` (every payload shape in the guide, including
the filter, `months`, `range` and `logoUrl`), `performance_bloc_test` (paging,
a filter replacing the whole board, segment, stale answers, the cursor and
not-found failures, the boards list), `performance_screen_test` (the banner,
tabs, the intraday and From/To pickers, range card swap, disabled To months)
and `performance_goldens_test` (tag `golden`, renders an intraday and a filtered
free swing board to `build/performance_goldens/`; its pickers read "Select"
because the golden injects a filtered answer without the request that would set
them). The `TradesSummaryCard` also shows each side's trade *count* beside its %.

## Transaction history

Profile → **My Subscription** card, **last row** (Figma draws it there, under the
subscriptions; the card now always renders, so a member with none still reaches
it) → `/profile/transactions` (`TransactionsScreen`) → a row → `/profile/
transactions/:id` (`TransactionDetailScreen`, gets the model via `extra`; with none
it redirects to the list). Design: Figma Final page `Profile / Transaction History –
V1` (`1809:5414`) — the **My Tickets chrome** (`TicketSheetPage`, a new
`TicketHeaderSpec.transactions`: same positions as the list, but 69 tall because
Figma's body starts at 47 with 22 above the first card), a `TicketCard` per payment
(tile · title over "plan · date" · amount over a Paid/Failed/Under-review pill · rule ·
invoice number + Download chip, or what happened for a payment that is not simply paid).
Everything reuses the ticket palette; `TransactionTypography` (`context.transactionType`)
holds only the new styles. Assets: `txn_briefcase.svg`, `txn_download.svg`,
`txn_alert.svg`, `profile_receipt.svg`; the community glyph is the Profile's chart. A
**failed** tile is the teal at 45% (measured), the glyph stays white.

**Wired to the real API** (`GET /mobile/transactions`, `Api.transactions`):
`TransactionsRemoteDatasource` → `TransactionsRepository` → `GetTransactions(page)` →
`TransactionsBloc` (`@injectable`, route-scoped). The demo datasource is deleted. **The
screens show only fields the endpoint sends** — nothing is invented client-side.

* **Paged, 20 a time**, `loadMore` from a scroll listener in the list (`extentAfter <
  600`, `maxScrollExtent > 0`, plus the bloc's own `hasMore` / in-flight guard — the
  same trap as the feed). The API warns a new payment can **repeat a row on the next
  page**, so appending drops ids already held. `_generation` drops a "next page" that
  belongs to a list since reloaded; a failed next page keeps the rows and raises
  `message`. `isRefreshing` is what the pull-to-refresh spinner waits on. The `from`/`to`
  date params exist but no screen filters by date.
* **Three statuses.** `paid`; `failed` (nothing deducted — the backend's `failureReason`
  is shown **verbatim**, local wording only when it sent none); `flagged` = money
  received but not applied → pill **Under review** plus our own note ("…you do not need
  to pay again") — the API sends no text for it, and it must never invite a second
  payment. An unknown status is treated as `flagged`, not as success.
* **No product on the wire**, so the tile follows `kind` (community → chart, service →
  briefcase) and the subtitle is `planName` (or `planMonths` "12 months") for a community
  and `reference` ("SR-12 · Quote 1") for a service. The date goes through `formatIst`
  (`occurredAt` is UTC); the dot + date are no-break-joined so the date never splits.
* **Download** reuses `InvoiceDownloadBloc` / `InvoiceSaveListener`, but calls the
  row's own **`invoice.downloadPath`** as sent (`InvoiceDownloadEvent.requestedPath` →
  `DownloadInvoice.fromPath` → `InvoiceRemoteDatasource.downloadFromPath`) — a fresh
  signed link on every tap, then the PDF. The path already carries `/api/v1`, so
  `Api.fromHostRoot` makes it an absolute URL on the API's host instead of appending it
  to `baseUrl` (which would double the prefix; pinned in `transactions_test`). The
  community Subscription Detail still uses the id-based `requested`. `invoice` is null
  for failed and flagged rows, so they show no Download.
* **The detail screen is not in Figma** — built from the Subscription Detail chrome
  (`TealSheetScaffold`, `TealSectionCard` of `DetailCell`s, the teal Download bar).
  Flag it for the designer. Cells appear only when the API sent the field (Invoice,
  Paid/Attempted/Received on with the IST time, Request, Plan, Duration, Amount, Payment
  method, Payment ID). "Invoices are also sent to your registered email." is Figma's
  footnote, not an API fact — drop it if the backend does not email them. Pinned by
  `test/transactions_test.dart` (fixtures in `test/support/transaction_fixtures.dart`);
  `transactions_goldens_test.dart` (tag `golden`) renders to `build/transaction_goldens/`.

## Push notifications, the inbox and the in-app banner

Contract: `mobile-push-notifications-integration.md` (guide) +
`push_notifcation.md`. Design: Figma Final page `App Notifications – Push`
(`1629:2132`) — **it designs only the push itself and the in-app banner; there
is no inbox screen**. Three pieces work together and the inbox is the source of
truth (push and socket are nudges):

| Piece | Where | When |
|---|---|---|
| Push (FCM) | `data/push/push_service.dart` | app in background / killed |
| Live socket `/ws/notifications` | `data/socket/notifications_socket.dart` | app in foreground |
| Inbox REST `/notifications` | `NotificationsRepository` → `NotificationsInboxBloc` | always |

**`PushService`** (`@lazySingleton`, never throws): `init()` in `main()`
(Firebase, background handler, the Android channel — `flutter_local_notifications`
is kept *only* for creating that high-importance channel); the shell's
`authenticated` listener calls `register()` (permission → FCM token →
`PUT /mobile/push-token {token, platform}`; `DELETE` if the OS permission is
denied, `onTokenRefresh` re-sends) and `reset()` on sign-out. Sent on **every**
sign-in and launch because a login makes a new session with no token. The
classic `getToken` is kept despite the deprecation: `register()`/`onRegistered`
return a Firebase *Installation ID*, not the token the backend sends to.

* **One notification, never two.** The push is the only thing that draws a
  notification; the socket never does (see below). Don't add a socket-driven
  banner or toast — it would duplicate the push.
* **Tap routing is one function**, `data/push/push_route.dart::routeForPush`, shared
  by an OS banner, the in-app banner and an inbox row: `ticket`→chat,
  `service`→chat, `post`→`/community/<communityId>?post=<postId>` (the inbox row's own
  `communityId` if `data` has none — **never the post id**, which once opened the wrong
  feed; the screen titles itself from the loaded catalog, and `FocusedPostLoader` pages
  the feed until the post is found, `focusFirst` puts it on top),
  `subscription`→`/subscription-detail?id=<communityId>`, `feed`/`recommendation`
  →dashboard, **anything unknown → `/notifications`** (the guide's rule).
  `/subscription-detail` normally needs the whole `CommunityModel`; with only an
  id the route's `redirect` looks it up in the loaded `CommunitiesBloc` and
  falls back to `/community/<id>` if it isn't there (cold start). A tap that
  **cold-starts** the app waits in `PushService.takePending()` until the shell
  sees `authenticated`.
* **The one title the app rewrites:** a free-community post arrives as "New announcement
  in Free" (`data.type == 'feed'`); the inbox row shows "New announcement in the Feed"
  (`AppNotification.displayTitle`). The OS push is the server's text and still says
  "Free" until the backend changes it — the proper fix, and the only one for the push.
* **Two different `type`s.** The inbox row's own `type` (`ticket-update`,
  `post`…) is an open set — render from `title`/`message`; routing uses
  `data.type`. `data` is null on old rows → opens the inbox.

**`NotificationsSocket`** (receive-only, own service — separate from
`TicketsSocket`): cookie on the upgrade via `IOWebSocketChannel`; **close 4401 =
session ended, no reconnect** (→ `SessionExpiry`); other closes back off 1s→30s;
**closed in the background and reopened on return**; **events aren't replayed**,
so every return to `live` makes both blocs refetch. Frames carry the new row and
`unreadCount`. Pinned by `test/notifications_socket_test.dart` against a real
local WebSocket server.

**Blocs (one per responsibility):** `NotificationsUnreadBloc` (`@singleton`:
the bell badge, owns the socket's start/stop, exposes `incoming` for the
banner), `NotificationsInboxBloc` (`@injectable`, route-scoped: list, paging,
mark read — optimistic with rollback — mark all, upsert **by id** from the
socket so a reaction row re-sent as unread replaces rather than duplicates),
`PushSettingsBloc` (`@singleton`: the master switch). They never call each
other; `NotificationsScreen` combines them in the widget layer.

**There is no in-app banner** (it was built and then removed on request — only
real push notifications). `NotificationCard` and `NotificationTypography` remain
because the **inbox rows** use that card. While the app is open the system
notification is shown just as when it is closed: **iOS** by its foreground
presentation options (alert/badge/sound on); **Android** by `PushService`
posting a local notification (FCM draws none in the foreground), carrying the
`data` payload so a tap routes the same. The socket updates the inbox and bell
badge **silently** — it draws nothing, so a notification is never shown twice.
Figma's per-event action pills are not built.

**Settings — two different switches, and Figma draws one.** The Profile →
Settings "Notifications" switch is the **master** push switch
(`GET/PATCH /mobile/push-settings`; inbox/socket/email unaffected). The second,
"Post alerts" (`postNotificationsEnabled`, `PATCH /auth/me/notifications`), is
**not in Figma** but the backend has it and it is destructive-ish — when off the
member gets *no inbox row either* for posts/recommendations, and they don't
appear later if it's switched back on. It was previously local-only; it now
calls the server first and caches only on success.

**The inbox screen is not in Figma.** It is the banner's card stacked on the
Info screens' hero chrome (`InfoPage`, which gained `controller`/`action`/
`onRefresh`), reached from the Feed and Communities bells (the Services bell
still opens My requests). Flag it for the designer. It re-reads on open, on
pull-to-refresh and on every return to the foreground.

* **The Android status-bar icon is a white silhouette**, `res/drawable-*/
  ic_stat_finskool.png` (the logo's chart mark, cut from
  `ic_launcher_foreground.png`; 24dp canvas, 20dp glyph), with `default_notification_
  icon` / `default_notification_color` (`#1E9299`) in the manifest for FCM's own
  banners and the same drawable in `PushService` for local ones. Android masks a
  small icon by its **alpha**, so the launcher icon this used to point at —
  opaque, with a white background — drew as a blank square. A coloured logo
  can't be a small icon; to show it in colour use a `largeIcon` (not set).
* Android: `google-services` plugin, `POST_NOTIFICATIONS`, default channel meta
  and **core-library desugaring** (flutter_local_notifications). iOS: the plist
  is in `ios/Runner/`; **still needs** a paid Apple account for the Push
  Notifications + Background Modes capabilities and the APNs `.p8` key in
  Firebase — until then iPhones get no push (the socket and inbox still work).
* **`firebase_core ^4` / `firebase_messaging ^16`**, not 5/17: iOS builds with
  Swift Package Manager and firebase-ios-sdk 13 cannot resolve beside
  `google_sign_in_ios`. Retry the newer line when google_sign_in moves on.
* Tests: `notifications_blocs_test`, `notifications_socket_test`,
  `notification_widgets_test`, `relative_time_test`, `push_route_test`
  (fakes in `test/support/notification_fakes.dart`).

## Screenshot and recording protection

**Currently switched OFF** so testers can screenshot and screen-record bugs to
send back. The code is intact behind one switch per platform
(`MainActivity.blockCapture`, `SceneDelegate.blockCapture`) — **set both back to
`true` before any store release**: the app shows invoices, P&L and billing
details. When on, capture is blocked **always** (debug too) with no per-screen
exceptions.

* **Android** — `MainActivity` sets `FLAG_SECURE` before the first frame:
  screenshots are refused, recordings and casting go black, and the recents card
  is blank.
* **iOS** has **no API that forbids a screenshot**; `SceneDelegate` uses the
  banking-app technique — hosting the window's layer inside the container an
  `isSecureTextEntry` `UITextField` creates, which the system never captures
  (a screenshot or recording shows black while the app looks normal) — and covers
  the app-switcher snapshot with a blur while inactive. `blockCapture` is the
  one switch. **This is a well-known hack that was built but not run on a
  device**: after any iOS upgrade check that the app still renders and takes
  touches, and that a screenshot is black.
* Not the `screen_protector` package: it compiles on iOS but its Kotlin plugin
  class isn't built under this project's AGP 9 / built-in-Kotlin setup, which
  broke the Android build.
* Consequences to know: store screenshots and screen-share demos need the flag
  off; Flutter golden tests are unaffected (they render offscreen).

## Sign-out clears the account's state

The tab blocs (`FeedBloc`, `CommunitiesBloc`, `ServicesCatalogBloc`, the three
filter blocs, `CommunityPurchaseBloc`, `EditProfileBloc`, `LoginFormBloc`,
`KycBloc`, `ComplianceBloc`, `SocialAuthBloc`, `PerformanceBoardsBloc`) are
built once for the whole app, so **they outlive a logout**. Left alone they
handed the previous member's feed, subscriptions, services and profile to the
next login — and, because they already held data, skipped the load and its
skeleton entirely (`FeedScreen` loads only when `posts.isEmpty`;
`ServicesCatalogBloc` returns early when `isLoaded`). The shell's
`unauthenticated` listener now calls `_forgetSession`, which resets each of them
(`FeedEvent.reset`, `CommunitiesEvent.reset`, `ServicesCatalogEvent.reset`, the
filters' queries, `cleared`, `prefill(null)`, `LoginFormEvent.initial`, `KycEvent.reset`, `ComplianceEvent.initial`, `SocialAuthEvent.reset`, `PerformanceBoardsEvent.reset`). A load
still in flight at sign-out is dropped by a generation/epoch counter so it can't
repopulate the next session. **Any new app-lifetime bloc that holds
account data must be added there**; route-scoped blocs need nothing.
`test/session_reset_test.dart` pins it, including the "second login wouldn't
reload" case.

## Snackbars are at the top

`comman/widgets/app_snack.dart` — **`AppSnack.show(message, {actionLabel,
onAction})`** is the only way to show a transient message; don't call
`ScaffoldMessenger.showSnackBar` (Flutter's snackbar is bottom-only and sat
over the reply bars, CTAs and bottom nav). It draws in the root navigator's
overlay, so it floats above every screen, sheet and dialog, needs **no
`BuildContext`** (usable from a listener or after an `await`), shows one at a
time (a new one replaces the current), auto-hides (3 s, 6 s with an action) and
swipes up to dismiss. Colours come from the theme's `SnackBarThemeData`.
`AppSnack.overlayProvider` is the test seam. Dialogs and bottom sheets are
unchanged.

## Failed loads keep their skeleton for 2 s

`comman/min_skeleton.dart` — with the network off a request fails in
milliseconds, so a refresh / "Try again" went skeleton → error inside a frame
and looked as if nothing was tried. `holdSkeletonOnFailure(load)` holds a
**failed** load until `MinSkeleton.duration` (2 s) has passed; a success is
never delayed and a slow failure adds nothing. Applied to the first/blank loads
of Feed, Communities, Services catalog, My requests, My tickets, the inbox and
the Welcome Kit. `test/flutter_test_config.dart` sets it to zero for every test
file; `min_skeleton_test.dart` sets its own. Don't wrap loads that show no
skeleton (a silent background refresh).

## Success animation

`comman/widgets/success_animation.dart` (`SuccessAnimation`) is the one
"success" illustration for the whole app — password reset, signup, and
community purchase all use it, via the `lottie` package rendering
`assets/json/Success.json`. The file is self-contained: it already draws
its own opaque white backdrop plus a teal ring and an animated checkmark
stroke, so `SuccessAnimation` replaces a screen's ring/circle wrapper
entirely rather than sitting inside one. That only looks seamless because
every call site's `Scaffold.backgroundColor` is `colorScheme.surface`
(white) — check that before reusing it somewhere with a different
background, or the Lottie's white square will show a hard edge.

This replaced two things: a static `assets/images/password_success.png`
(shared, oddly, by both the password-reset and signup success screens —
now unused, left on disk) on the two auth screens, and a hand-rolled
`TweenAnimationBuilder` scale-in (`SuccessBadge`, now deleted) on the
community-purchase success screen, whose own comment said it existed only
to approximate a "subtle animation" Figma called for without a real
animation asset. `Success.json` is that asset, so the workaround is gone.

## Design system

Lives in `lib/src/utilities/theme/`. Import the barrel:

```dart
import 'package:finskool/src/utilities/theme/theme.dart';
```

```
theme.dart                barrel — the only file you import
app_theme.dart            AppTheme.light / AppTheme.dark
tokens/                   raw palette, font axes, radii + spacing
color_schemes/            light_scheme.dart, dark_scheme.dart
text/                     type scale + variable-font style builders
components/               one file per component-theme group
extensions/               AppGradients (ThemeExtension)
```

**Brightness lives only in the two `ColorScheme` files.** `AppTheme._build(cs)`
assembles everything from one scheme, so light and dark cannot drift apart.
Component themes are functions `(ColorScheme cs, TextTheme tt)`. To restyle a
component, edit its file in `components/` — never branch on brightness in a
widget.

### Brand

| Token | Value | Where |
|---|---|---|
| Primary | `#1E9299` | `colorScheme.primary` |
| Secondary | `#164544` | `colorScheme.secondary` |
| Feed base | `#E7F3F3` | `colorScheme.surfaceContainer` / `context.gradients.feedBase` |
| Brand gradient | secondary → primary | `context.gradients.brand` |

### Typography

Manrope for headings, Inter for body. Both are **variable fonts**, bundled as a
single file per family with no `weight:` key in pubspec.

This matters: **`fontWeight` alone does not move a variable font's axis.** Every
style must also pass `fontVariations`. Always build styles through
`manrope()` / `inter()` in `text/text_style_factory.dart`, which handle this —
do not hand-roll a `TextStyle` with a raw `fontFamily`.

Scale (anchored on the Figma guide: h1 28, headline 12–14, body 10):

- `headlineLarge` 28 — h1
- `titleMedium` 14 / `titleSmall` 12 — headline band
- `bodySmall` 10 — body
- Headings map to Manrope, `body*` and `label*` map to Inter.

### Contrast

`#1E9299` on white is 3.4:1 — below AA for normal text. Never use `primary`
as a text colour at `bodySmall`. Use `onSurface` (16:1) or `onSurfaceVariant`
(7.1:1). `ElevatedButton` uses the brand teal fill; `FilledButton` uses
`secondary` (11:1) when a stronger CTA is needed.

## Known gaps

Do not treat these as incidental bugs to fix while doing something else:

- **Firebase has been removed** (`firebase_auth`, `firebase_storage`, and all
  `FirebaseAuth`/`FirebaseStorage` call sites). Auth now runs against the real
  Finskool backend instead — see "Networking / API integration".
- Social sign-in is wired but **unverified on a device** (no real Google/Apple
  account was used) and lacks in-app account deletion — see
  "Sign in with Google / Apple". The production server answered
  `401 SOCIAL_PROVIDER_UNAVAILABLE` for both providers (its
  `GOOGLE_CLIENT_IDS` / `APPLE_BUNDLE_IDS` aren't set or it can't reach the key
  servers) — a backend config problem, not the app.
- `CommunityDetailScreen` (behind "Enter Community") is a routed
  placeholder — Figma has no design for the inside of a community, and the
  post model has no community field yet. The route works; the body doesn't.
- Payments are wired through the web checkout (see "Purchase flow"); only
  `requestPricing` remains local-only. **Not yet verified on a
  device with real Razorpay test payments.**
- `SelectCommunity` is only ever called automatically, when login returns
  exactly one community. A user in **two or more** communities never gets to
  choose (the backend falls back to "all my communities merged"); that picker
  UI doesn't exist yet.
- Most of `comman/routes.dart`'s ~64 route constants are still unrouted in
  `utilities/go_router.dart` — only the auth flows and `/dashboard` exist
  so far. Check `go_router.dart` before assuming a declared constant (e.g.
  `HOME_ROUTE_PATH`, `PROFILE_ROUTE_PATH`) actually has a `GoRoute`.
  `VERIFY_EMAIL_ROUTE_*` is unrouted **deliberately** — see "Signup
  verification flow" — not by omission.
- `comman/constant.dart`, `utilities/base_data_center.dart` and
  `extensions/sheet_open.dart` are entirely commented out.
- `comman/toast.dart` and `comman/enum_to_string.dart` are empty files.
- `utilities/secure_storage/` wraps `GetStorage`, which is **not** secure
  storage, and `GetStorage.init()` is never called in `main()`.
- Two extensions share the name `SizedBoxExt` (`date_time_extenstion.dart` on
  `int`, `sized_box_extension.dart` on `num`) — importing both in one file is
  ambiguous.
- `test/widget_test.dart` is the stock counter test and does not match `MyApp`.
  It **fails**, and did before the feed was wired up — don't read it as a
  regression.
- `flutter build apk` currently fails on `permission_handler_android`
  requiring `compileSdk 37`. Pre-existing Gradle config, unrelated to Dart.
- **The feed's reaction counts are approximate past 50 reactors**, and
  `myReaction` is unresolvable for a user past that point — both because
  `GET /mobile/posts` carries no reaction data. See "Feed / Dashboard".
- The spec at `https://community.finskool21.in/api/docs/` (Swagger UI; the
  OpenAPI document is embedded in its `swagger-ui-init.js`, so the page
  can't be read directly) now also documents endpoints that would close
  gaps listed here, **none of them wired yet**:
  `GET /mobile/communities` / `GET /communities/{id}/plans` /
  `POST /communities/{id}/plans/{planId}/orders` / `POST /payments/verify`
  (Razorpay), which would replace `CommunitiesMockDatasource` and
  `CommunityPurchaseBloc`'s fabricated transaction. Note
  `/auth/mobile/select-community` is in our `api.dart` but **not** in the
  current spec — confirm it still exists before relying on it.
