# Two-Step Login (MFA)

Users can protect their account with an authenticator app. Once it is on, logging in takes the password and then a 6 digit code from the app. Someone who learns the password still cannot log in without the phone.

Each user turns it on for their own account. Any app that shows 6 digit codes changing every 30 seconds works. Codes are never sent by SMS.

`setupMfa()`, `enableMfa()`, `getMfaStatus()` and `disableMfa()` need a signed-in user (`INVALID_REQUEST`: `User login is required.`) and refuse [anonymous accounts](/authentication/anonymous).

## Turning it on

### Step 1: show the key

[`setupMfa()`](/api-reference/authentication#setupmfa) returns a `JsonObject` with:

- `uri`: an `otpauth://` link. Show it as a QR code (any QR code library can draw one, such as ZXing on Android) for the user to scan.
- `secret`: the same key as text, for users who type it into the app.

::: code-group

```kotlin [Kotlin]
import com.skapi.Skapi
import com.skapi.SkapiException
import kotlinx.serialization.json.jsonPrimitive

val skapi = Skapi("<Project ID>")
skapi.login("user@example.com", "password")

val mfa = skapi.setupMfa()
println(mfa["secret"]!!.jsonPrimitive.content)  // type this into the authenticator app
val uri = mfa["uri"]!!.jsonPrimitive.content     // show this as a QR code
```

```java [Java]
import com.skapi.java.SkapiJava;
import java.util.Map;

SkapiJava skapi = new SkapiJava("<Project ID>");
skapi.login("user@example.com", "password").get();

Map<String, Object> mfa = skapi.setupMfa().get();
System.out.println(mfa.get("secret"));  // type this into the authenticator app
String uri = (String) mfa.get("uri");    // show this as a QR code
```

:::

The app lists the account under your project name and the user's e-mail. Pass `issuer` and `accountName` to show other names: `skapi.setupMfa(issuer = "My App", accountName = "ana")`.

On a phone, the user can also tap a link instead of scanning: opening `uri` with an `ACTION_VIEW` intent hands it to an installed authenticator app.

### Step 2: confirm a code

The user enters the code the app now shows. [`enableMfa()`](/api-reference/authentication#enablemfa) checks it and turns two-step login on.

::: code-group

```kotlin [Kotlin]
println(skapi.enableMfa("123456"))  // SUCCESS: MFA has been enabled.
```

```java [Java]
System.out.println(skapi.enableMfa("123456").get());  // SUCCESS: MFA has been enabled.
```

:::

A wrong code throws `INVALID_CODE` and changes nothing, so the user can try the next code. Calling `enableMfa()` before `setupMfa()` throws `INVALID_REQUEST` (`Call setupMfa() first.`).

On the screen that asks for the code, you can also ask for the password, labelled for example "Password (signs you out on every other device)", and pass it as below.

### Signing out other devices

Turning two-step login on is a good moment to make sure nobody else is still logged in: a phone or computer that was signed in before can still be. Pass the account's `password` with the code, and `enableMfa()` signs the account out on every other device while this one stays logged in:

::: code-group

```kotlin [Kotlin]
skapi.enableMfa("123456", password = "the account password")
```

```java [Java]
skapi.enableMfa("123456", "the account password").get();
```

:::

- The password is checked first. A wrong password throws `INCORRECT_USERNAME_OR_PASSWORD` (`The password is not this account's current password.`) and nothing changes.
- Other devices can no longer renew their login: they are logged out the next time the app is opened there, or when their current login runs out.
- This device stays logged in with a new login for the same user: the `Skapi` object signs in again by itself and stores the new tokens.
- Without `password`, other devices stay logged in.
- A session signed in with `openIdLogin()` has no password of the account to give: turn two-step login on without `password` (with one, it throws `INVALID_REQUEST`).
- An account that already has two-step login on (setting up a new phone, for example) keeps its other devices logged in.
- In the rare case that this device cannot sign in again after the others were signed out, it is signed out too and `enableMfa()` throws `INVALID_REQUEST` (`Every session was signed out, but this one could not sign in again. MFA is still off: sign in and turn it on again.`).

## Logging in with a code

When two-step login is on, [`login()`](/api-reference/authentication#login) checks the password and throws `MFA_REQUIRED`. The user is not signed in yet. Pass the code to [`verifyMfa()`](/api-reference/authentication#verifymfa), which finishes the login and returns the profile like `login()` does.

::: code-group

```kotlin [Kotlin]
suspend fun logIn(email: String, password: String): JsonObject =
    try {
        skapi.login(email, password)
    } catch (err: SkapiException) {
        if (err.code != "MFA_REQUIRED") throw err
        val code = askForCode()  // your screen: "Code from your authenticator app"
        skapi.verifyMfa(code)
    }
```

```java [Java]
import com.skapi.SkapiException;
import java.util.Map;
import java.util.concurrent.ExecutionException;

Map<String, Object> logIn(String email, String password) throws Exception {
    try {
        return skapi.login(email, password).get();
    } catch (ExecutionException e) {
        SkapiException err = (SkapiException) e.getCause();
        if (!"MFA_REQUIRED".equals(err.getCode())) throw err;
        String code = askForCode();  // your screen: "Code from your authenticator app"
        return skapi.verifyMfa(code).get();
    }
}
```

:::

- **3 minutes.** Call `verifyMfa()` within 3 minutes of `login()`. After that it throws `INVALID_REQUEST` (`The sign-in has expired. Call login() again.`).
- **Same object.** The waiting login is kept in memory on this `Skapi` object only, never in `storage`. A new object, or an app process that was restarted, must call `login()` again.
- **Wrong code.** `INVALID_CODE` (`Incorrect authenticator code.`) can be retried with the next code. A code that was already used throws `INVALID_CODE` too: wait for the app to show a new one.
- [`openIdLogin()`](/authentication/openid#two-step-login) works the same way. `verifyMfa()` then returns the profile alone, without the `openid` values. An account that has both a password of its own and two-step login cannot sign in with OpenID: `openIdLogin()` throws `INVALID_REQUEST` (`This account signs in with its password and an authenticator app code. Sign in with the password.`). A [merge with an OpenID login](/authentication/openid#merging-with-an-existing-account), or an OpenID sign-in on an account that was not proven to belong to the user, turns two-step login off; the user can turn it on again once signed in. An existing OpenID account's first OpenID sign-in from 2.8.0 keeps it on: it only signs the account out on its other devices once (see [Existing accounts](/authentication/openid#existing-accounts)).

## Checking and turning it off

[`getMfaStatus()`](/api-reference/authentication#getmfastatus) tells whether the signed-in user has it on, for example to show the right button on a settings screen.

[`disableMfa()`](/api-reference/authentication#disablemfa) turns it off. The next login takes the password alone.

Turning it off needs proof, so that a phone or computer left signed in cannot switch the second step off: give a current code from the authenticator app (`code`) or the account's password (`password`).

::: code-group

```kotlin [Kotlin]
println(skapi.getMfaStatus())  // {"enabled":true}

// With a code from the app:
println(skapi.disableMfa(code = "123456"))  // SUCCESS: MFA has been disabled.

// Or with the password:
skapi.disableMfa(password = "the account password")
```

```java [Java]
System.out.println(skapi.getMfaStatus().get());  // {enabled=true}

// With a code from the app:
System.out.println(skapi.disableMfa("123456").get());  // SUCCESS: MFA has been disabled.

// Or with the password:
skapi.disableMfa(null, "the account password").get();
```

:::

- A wrong code throws `INVALID_CODE` (`Incorrect authenticator code.`) and a wrong password `INCORRECT_USERNAME_OR_PASSWORD` (`The password is not this account's current password.`). Two-step login stays on, and the user can try again.
- Neither given: `INVALID_PARAMETER`. When both are given, the code is used.
- The password is checked without touching the current login: the user stays signed in, and the session is not replaced.
- In a session signed in with `openIdLogin()` the app has no password of the account to give, so the user gives a code. A password there is refused, with `INVALID_REQUEST` or `INCORRECT_USERNAME_OR_PASSWORD`.
- An account that has two-step login off already returns `SUCCESS: MFA has been disabled.` without a check.

## Two-step login and OpenID accounts

An OpenID account (one that signs in with [`openIdLogin()`](/authentication/openid), for example with Google) can use two-step login too. The OpenID provider already checks that sign-in, so if your app signs users in only through a provider, offering it to those accounts is optional. When it is on, this is what happens:

| The account | What `openIdLogin()` does |
|---|---|
| No authenticator app | Signs the user in. No code is asked for. |
| Authenticator app on, no password of its own | Throws `MFA_REQUIRED`. Ask for the code and call [`verifyMfa()`](/api-reference/authentication#verifymfa), which finishes the sign-in and returns the profile alone, without the `openid` values. |
| Authenticator app on and a password of its own | Throws `INVALID_REQUEST` (`This account signs in with its password and an authenticator app code. Sign in with the password.`). The user signs in with [`login()`](/api-reference/authentication#login), the password and the code. |

Why the code is asked for: from SDK 2.8.0, `openIdLogin()` signs in without a password (see [How it works](/authentication/openid#how-it-works)), and that sign-in never asks for a code. For an account with an authenticator app, Skapi keeps the previous sign-in, where the code is asked for.

More cases:

- **A password of its own.** An OpenID account gets one with a password reset (see [A password of their own](/authentication/openid#a-password-of-their-own)). From then on, while its authenticator app is on, it signs in with the password and the code, not with `openIdLogin()` (the last row above).
- **Record encryption.** In an app created with `encryption = EncryptionOptions()`, `openIdLogin()` always uses the previous sign-in, so an account with an authenticator app is asked for the code as in the second row.
- **Merging.** A [merge](/authentication/openid#merging-with-an-existing-account) from SDK 2.8.0 into an account that has an authenticator app signs that account out everywhere and turns its authenticator app off, unless the account was already proven to belong to this OpenID user. The user can set one up again once signed in. With record encryption on, or with an SDK older than 2.8.0, the app stays on and `openIdLogin()` asks for the code.
- **Moving to the 2.8.0 sign-in.** An existing OpenID account's first sign-in from SDK 2.8.0 keeps its authenticator app on. It only signs the account out on its other devices once (see [Existing accounts](/authentication/openid#existing-accounts)).
- **Turning it off.** In a session `openIdLogin()` signed in, [`disableMfa()`](/api-reference/authentication#disablemfa) takes a code from the app, not a password.
- **Staying signed in.** Renewing a login (the SDK does it by itself) never asks for a code, for any account.
- **Lost phone.** The same as for any account: see below.

## Lost phone

[Resetting the password](/authentication/password#forgot-password) does not turn two-step login off, so a user who lost their phone cannot log in on their own. An admin of your project can turn it off for them. The user then logs in with their password and can set it up again.
