# Encryption

Needs `Skapi("<Project ID>", encryption = EncryptionOptions(...))`. No extra dependency: it uses the platform's `javax.crypto`. See [Encrypting Private Data](/database/encryption). Every method that talks to the server is a `suspend` function and throws [`SkapiException`](/introduction/errors).

## EncryptionOptions

::: code-group

```kotlin [Kotlin]
public class EncryptionOptions(
    public val iterations: Int = 600000,
    public val trustPolicy: String = "tofu",
    public val withheld: String = "null",
    public val recovery: String = "code",
    public val table: String = "__skapi__keyring",
    public val persistDevice: Boolean = true,
    public val deviceKeyStore: DeviceKeyStore? = null,
)
```

```java [Java]
EncryptionOptions encryption = new EncryptionOptionsBuilder()
    .iterations(600000)
    .trustPolicy("tofu")
    .withheld("null")
    .recovery("code")
    .table("__skapi__keyring")
    .persistDevice(true)
    .deviceKeyStore(null)
    .build();  // starts from these defaults: set only the ones you change
```

:::

| property | default | |
|---|---|---|
| `iterations` | `600000` | PBKDF2 rounds for new password wraps; at least `100000` |
| `trustPolicy` | `"tofu"` | `"strict"`: only pinned keys are used for sharing |
| `withheld` | `"null"` | `"sentinel"`: undecryptable `data` is `{"__skapi_no_access__": true, "reason": ...}` |
| `recovery` | `"code"` | `"none"`: no encryption recovery codes |
| `table` | `"__skapi__keyring"` | the table that holds keyrings |
| `persistDevice` | `true` | keep the master key in `deviceKeyStore` (when one is given), so a restored session stays unlocked |
| `deviceKeyStore` | `null` | where to keep it; on Android, `AndroidKeystoreDeviceKeyStore(context)` from skapi-android. See [Remember this device](/database/encryption#remember-this-device). |

Any other value of `trustPolicy`, `withheld` or `recovery` is read as the default.

| code | message |
|---|---|
| `INVALID_PARAMETER` | `"encryption.iterations" must be at least 100000.` |

## DeviceKeyStore

::: code-group

```kotlin [Kotlin]
public interface DeviceKeyStore {
    public fun save(entry: String, masterKey: ByteArray, keyringRecordId: String)
    public fun load(entry: String): DeviceKey?
    public fun delete(entry: String)
}

public class DeviceKey(public val masterKey: ByteArray, public val keyringRecordId: String)
```

```java [Java]
public interface DeviceKeyStore {
    void save(String entry, byte[] masterKey, String keyringRecordId);
    DeviceKey load(String entry);  // or null
    void delete(String entry);
}

public final class DeviceKey {
    public DeviceKey(byte[] masterKey, String keyringRecordId)
    public byte[] getMasterKey()
    public String getKeyringRecordId()
}
```

:::

A store for the encryption master key: "remember this device". Entries are named `"<service>/<owner>#<user_id>"`. The core library has none on purpose, since a plain file would put the key on disk in the clear; skapi-android provides `AndroidKeystoreDeviceKeyStore`, which seals it with a key that never leaves the Android Keystore. An exception thrown by `save` or `delete` is logged, not passed on.

## getEncryptionStatus

::: code-group

```kotlin [Kotlin]
suspend fun getEncryptionStatus(): JsonObject
```

```java [Java]
CompletableFuture<Map<String, Object>> getEncryptionStatus()
```

:::

```json
{"status": "disabled"}
{"status": "locked", "reason": "NO_SESSION_KEY", "user_id"?: ..., "fingerprint"?: ...}
{"status": "unlocked", "user_id": "...", "fingerprint": "..."}
```

`fingerprint` is the user's own public key fingerprint, for others to pin. A session restored from storage is first unlocked from the device key store, when there is one.

## unlockEncryption

::: code-group

```kotlin [Kotlin]
suspend fun unlockEncryption(password: String): JsonObject
```

```java [Java]
CompletableFuture<Map<String, Object>> unlockEncryption(String password)
```

:::

Opens the keyring with the password. Returns `{"status": "unlocked"}`. It never sets encryption up: that happens at the first login with the password, or for an OpenID account at its first `openIdLogin()` with `encryption`, so an account that has never signed in either way gets `NOT_EXISTS`. With a device key store, the key is kept there too. After a password account that already had encryption set up is merged with OpenID, in the session [openIdLogin](/api-reference/authentication#openidlogin) just started, the account's old password opens it here, and the keyring is also set up for OpenID sign-in, so later `openIdLogin()` calls on any device open it by themselves. That setup happens only in a session `openIdLogin()` signed in that still holds its sign-in password: not in a session restored after the app restarts, nor after any other sign-in. It is best effort: if writing it fails, the unlock still succeeds and the next `openIdLogin()` stays locked (see [When the recovery code is needed](/database/encryption#when-the-recovery-code-is-needed)).

| code | message |
|---|---|
| `INVALID_REQUEST` | `Encryption is not enabled for this instance.` |
| `INVALID_REQUEST` | `User login is required.` |
| `INVALID_PARAMETER` | `"password" is required.` |
| `NOT_EXISTS` | `Encryption has not been set up for this account yet. It is set up at the first login with the password: log in with the password to start using it.` |
| `ENCRYPTION_BAD_PASSWORD` | `Incorrect password: the encryption keyring could not be opened.` |
| `ENCRYPTION_KEYRING_CORRUPT` | `The encryption keyring does not belong to this user.` / `The keyring has no password wrap.` |
| `ENCRYPTION_LOCKED` | `Encryption could not be unlocked: <reason>` |

## lockEncryption

::: code-group

```kotlin [Kotlin]
suspend fun lockEncryption(forgetDevice: Boolean = false): JsonObject
```

```java [Java]
CompletableFuture<Map<String, Object>> lockEncryption(boolean forgetDevice)
// also lockEncryption()
```

:::

Forgets the keys in memory. Returns `{"status": "locked"}`, or `{"status": "disabled"}`. An encryption recovery code not collected yet is kept: the next `getConnectionInfo()` still returns it, once.

| argument | |
|---|---|
| `forgetDevice` | `true` also removes the key kept by the `DeviceKeyStore`, so the next restored session stays locked until [unlockEncryption](#unlockencryption). Left `false`, the stored key stays and the next restored session unlocks again. |

[logout](/api-reference/authentication#logout) forgets the keys and removes the stored key as well.

## isWithheld

::: code-group

```kotlin [Kotlin]
fun isWithheld(value: JsonElement?): Boolean
```

```java [Java]
boolean isWithheld(Object value)  // a plain Java value, such as a record's "data"
```

:::

`true` for the `"sentinel"` placeholder of undecryptable data. Not a `suspend` function.

## Encryption recovery code

Shown once, in [getConnectionInfo](/api-reference/connection#getconnectioninfo) as `"encryption_recovery"`, after the user's first sign-in with encryption on, with a password or with OpenID. Skapi never stores it. Every [unlockEncryptionWithRecoveryCode](#unlockencryptionwithrecoverycode) and [regenerateEncryptionRecoveryCode](#regenerateencryptionrecoverycode) returns the next one. See [Encryption recovery codes](/database/encryption#encryption-recovery-codes) and [When the recovery code is needed](/database/encryption#when-the-recovery-code-is-needed).

## unlockEncryptionWithRecoveryCode

::: code-group

```kotlin [Kotlin]
suspend fun unlockEncryptionWithRecoveryCode(code: String, password: String? = null): JsonObject
```

```java [Java]
CompletableFuture<Map<String, Object>> unlockEncryptionWithRecoveryCode(String code, String password)
// also unlockEncryptionWithRecoveryCode(code)
```

:::

Unlocks encryption with the user's saved encryption recovery code and returns a new code in `"encryptionRecoveryCode"` (`null` with `recovery = "none"`): show it to the user, the code just used stops working. Call it right after the sign-in, when `getEncryptionStatus()` returns `"status": "locked"`. It is needed once, in these cases:

- **After a forgotten-password reset.** Sign in with `login()` and the new password, then call it with the code and the new password. The keyring opens with that password from now on and the old password's wraps are removed (`"repaired": true`). `password` must be the account's current password: it is checked with the sign-in service before anything changes, and the session is left alone.
- **After a password account is merged with OpenID**, in an app with encryption on, when the account already had encryption set up (it had signed in with its password while encryption was on). Otherwise the merge sign-in sets encryption up and no code is needed. Sign in with [openIdLogin](/api-reference/authentication#openidlogin), then call it with the code only. [unlockEncryption](#unlockencryption) with the old password also works.
- **OpenID accounts, rare: after the project's OpenID logger is deleted and registered again**, and once after each change of the server key Skapi uses for OpenID sign-in. Sign in with `openIdLogin()`, then call it with the code only.

In a session `openIdLogin()` signed in, `password` is not checked, since the app never had the account's password, so pass the code only. Called in the session `openIdLogin()` just started, it also sets the keyring up for OpenID sign-in: every later `openIdLogin()` on any device opens it without the code. A normal sign-in, `changePassword()`, and turning encryption off and on never need it. See [When the recovery code is needed](/database/encryption#when-the-recovery-code-is-needed).

```json
{"status": "unlocked", "repaired": <boolean>, "encryptionRecoveryCode": "<new code>" | null}
```

| code | message |
|---|---|
| `INVALID_REQUEST` | `Encryption is not enabled for this instance.` |
| `INVALID_REQUEST` | `User login is required. Reset the password and log in first, then use the encryption recovery code.` |
| `INVALID_PARAMETER` | `"code" is required.` |
| `INCORRECT_USERNAME_OR_PASSWORD` | `The password is not this account's current password.` (nothing changed) |
| `REQUEST_EXCEED` | `Too many attempts. Please try again later.` |
| `NOT_EXISTS` | `This account has no encryption keyring, so there is nothing to recover.` |
| `ENCRYPTION_BAD_RECOVERY_CODE` | `That does not look like an encryption recovery code: expected 28 characters, got <n>.` / `... "<c>" is not a valid character.` / `That encryption recovery code has a typo in it: the check characters do not match.` / `That encryption recovery code did not open the keyring. ...` |

## regenerateEncryptionRecoveryCode

::: code-group

```kotlin [Kotlin]
suspend fun regenerateEncryptionRecoveryCode(): JsonObject
```

```java [Java]
CompletableFuture<Map<String, Object>> regenerateEncryptionRecoveryCode()
```

:::

A new encryption recovery code, `{"encryptionRecoveryCode": "..."}`; the old one stops working. Needs encryption unlocked.

| code | message |
|---|---|
| `INVALID_REQUEST` | `Encryption is not enabled for this instance.` |
| `ENCRYPTION_LOCKED` | `Encryption must be unlocked to issue an encryption recovery code. ...` |
| `INVALID_REQUEST` | `Encryption recovery codes are turned off for this instance ("encryption.recovery" is "none").` |

## pinPeerKey

::: code-group

```kotlin [Kotlin]
suspend fun pinPeerKey(userId: String, fingerprint: String): Unit
```

```java [Java]
CompletableFuture<Void> pinPeerKey(String userId, String fingerprint)  // completes with null
```

:::

Trusts `fingerprint` as `userId`'s key for sharing, saved in the keyring. Throws `ENCRYPTION_LOCKED` (`Encryption is locked.`) when not unlocked.

## Errors from other methods

With encryption on, these can come from [postRecord](/api-reference/database#postrecord), [postRecords](/api-reference/database#postrecords), [getFile](/api-reference/database#getfile) (and the other download methods), [grantPrivateRecordAccess](/api-reference/database#grantprivaterecordaccess), [removePrivateRecordAccess](/api-reference/database#removeprivaterecordaccess) and [changePassword](/api-reference/authentication#changepassword):

| code | when |
|---|---|
| `ENCRYPTION_LOCKED` | writing a private record, changing the password, or opening an encrypted file while locked |
| `ENCRYPTION_NOT_RECORD_OWNER` | writing another user's encrypted record |
| `ENCRYPTION_CANNOT_REWRITE_WITHHELD` | writing back a withheld placeholder |
| `ENCRYPTED_DATA_TOO_LARGE` | the encrypted data is over 2 MB |
| `ENCRYPTION_GRANT_REQUIRES_OWNER` | sharing or removing access on a record you do not own |
| `ENCRYPTION_RECIPIENT_HAS_NO_KEY` | the user never signed in with encryption on |
| `ENCRYPTION_PEER_KEY_CHANGED` / `ENCRYPTION_PEER_NOT_PINNED` | see [Sharing](/database/encryption#sharing-a-record) |
| `ENCRYPTION_DATA_UNAVAILABLE` | the record's data could not be read while changing its sharing |
| `ENCRYPTION_FILE_CORRUPT` / `ENCRYPTION_FILE_STALE_KEY` | an encrypted file does not open with the record's key |
| `INVALID_PARAMETER` | `"__skapi_enc__" is a reserved key in record data.` / `"__skenc__" is reserved in an upload form key.` |
