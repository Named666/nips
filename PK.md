# NIP-PK

## Discoverable passkey recovery and local wallet unlock

`draft` `optional` `client`

PK is a working identifier. Kind 33666 is proposed and already used by
Keksas. Neither identifier implies an assignment by the NIPs maintainers.
This wallet profile complements [NIP-XX: Scruple Tips](https://github.com/nostr-protocol/nips/pull/2579),
which uses kind 9322 for tips and relies on the Scruple eCash protocol
described in [SIP-0002](https://github.com/scruple-money/sips/blob/master/sip-0002.md).
The tip protocol and wallet backup are separate event and recovery layers.

## Abstract

A discoverable WebAuthn credential identifies a signed, encrypted wallet
backup on Nostr relays. On the browser where it was enrolled, Keksas saves
the credential ID with the local encrypted wallet record and can request
the PRF output directly for a one-prompt unlock. On another browser, the
user discovers the credential and backup through WebAuthn and relays.

This draft specifies the Scruple profile. Other wallet formats
need distinct profile identifiers and a defined recovery payload.

Kind 33666 carries the encrypted recovery material. The browser storage
formats below document the Keksas implementation. Other clients can
interoperate with the relay protocol without adopting those formats.

| Method | What it opens | Relay access |
| --- | --- | --- |
| Wallet password | Existing encrypted wallet snapshots | None |
| Discoverable passkey with a matching local record | Encrypted copy of the wallet password | None for unlock |
| Discoverable passkey with a relay backup | Recovery words and enrollment signing key | Required to retrieve the event |
| Key file with its matching browser record | Encrypted copy of the wallet password | None |

## Event

Use a [NIP-01](https://github.com/nostr-protocol/nips/blob/master/01.md)
addressable event. The address is `33666:<author>:<credential-id>`.
The following is schematic. Angle brackets denote substitutions.

```json
{
  "kind": 33666,
  "pubkey": "<author>",
  "created_at": 1760000000,
  "tags": [["d", "<credential-id>"]],
  "content": "{\"v\":1,\"salt\":\"<salt>\",\"iv\":\"<iv>\",\"data\":\"<ciphertext-and-tag>\"}",
  "id": "<NIP-01 event id>",
  "sig": "<NIP-01 signature>"
}
```

The author is the lowercase hex x-only public key of a fresh secp256k1
signing key generated for this enrollment. It is independent of both the
user's social identity and the wallet's native public key. The latter may
have any length. The sole `d` value is the unpadded base64url encoding of
WebAuthn `rawId`. Salt, IV and data use the same encoding.

## Enrollment

1. Unlock the wallet with its password and obtain explicit consent to publish the encrypted
   backup. Generate the signing key locally with a cryptographic RNG.
2. Register a discoverable credential with `residentKey: "required"`,
   `userVerification: "required"`, the PRF input from step 3 in
   `extensions.prf.eval.first` and the 32 raw
   author bytes as `user.id`. Use the site's effective domain as RP ID.
   Use a fresh random 32-byte challenge for every ceremony.
3. Request a verified assertion restricted to the new credential, with
   `prf.eval.first` set to the UTF-8 bytes of `scruple.testnet.passkey.v1`.
   Require the requested credential ID and a 32-byte
   `getClientExtensionResults().prf.results.first`. Require this result
   from the targeted assertion even if registration returned a PRF result.
   If absent, leave the existing enrollment intact and publish nothing.
4. Encrypt the payload as specified below. Sign the event with the new
   signing key. Save the local unlock records before sending
   `["EVENT", event]` to the configured relays. Keksas also attempts to
   cache the signed event at `scruple.testnet.passkey.v1.pending` in
   local storage so an interrupted publication can be retried.
5. Track each relay independently. A positive `OK` for this event ID
   indicates acceptance. A negative `OK` indicates rejection. A timeout
   leaves the outcome unknown. Request the exact ID from each relay,
   including relays that rejected or did not confirm publication, and verify
   the returned event ID, signature, kind, author and credential identifier.
   Report acceptance and verified retrieval separately. If no copy is
   verified, retain the signed ciphertext for retry
   and tell the user that relay recovery is unconfirmed. Retry the same
   signed event after checking its signature, kind, author and credential ID
   against the local enrollment. Clear the pending record after successful
   readback. Local unlock can work even when publication is unconfirmed.
   An acknowledgment does not guarantee future retention.

## Encryption

Let `profile` be `scruple.testnet.passkey.v1`. Define context as UTF-8
encoding of this compact JSON array, substituting the actual strings,
without whitespace, BOM or final newline.

```text
["scruple.testnet.passkey.v1","recovery","<author>","<credential-id>"]
```

Use [HKDF-SHA256](https://www.rfc-editor.org/rfc/rfc5869) with the WebAuthn
PRF output as input key material, a fresh random 32-byte salt, context as
info and 32 output bytes. Use the result as an AES-256-GCM key, with a fresh
random 12-byte IV, context as additional authenticated data and a 128-bit
tag. Encode ciphertext followed by the tag in `data`.

Plaintext is UTF-8 JSON of the form
`{"words":"<24 space-separated recovery words>","sk":"<64 lowercase hex digits>"}`.
The secret key is the enrollment signing key. It allows an authenticated
holder to update the same address. The wallet password, PRF result and
derived encryption key and local key file MUST NOT be published.

## Discovery and recovery

1. When a valid local enrollment record exists, use its saved author and
   credential ID for a targeted assertion with required user verification
   and `prf.eval.first`. This local unlock path can use one WebAuthn prompt.
   The record locates the credential but does not prove it is still
   available. If the assertion fails, offer password unlock and discovery.
2. For discovery or recovery on another browser, initiate WebAuthn on user
   request with an empty `allowCredentials`, required user verification and
   no PRF extension.
   Require a 32-byte user handle and a nonempty credential ID. Encode the
   handle as author hex and the ID as above. Browser capability and cached
   enrollment records alone do not establish credential availability.
3. Match both author and credential ID against the local enrollment or
   retrieve the relay backup with this filter from the user's chosen relays.

   ```json
   {"kinds":[33666],"authors":["<author>"],"#d":["<credential-id>"]}
   ```

4. Verify the event ID, signature, kind, author and identifier. Apply
   NIP-01 addressable event ordering when relays disagree. Reject unknown
   versions and malformed envelopes.
5. Request the targeted PRF assertion with `prf.eval.first`. Reconstruct
   the context and key and authenticate the ciphertext before parsing.
   Verify that the recovered signing key derives the selected author and
   validate the mnemonic with the wallet implementation.
6. On a fresh device choose a local password and restore with the original
   mint. On a device with an existing wallet, require a matching local
   unlock envelope or password verification and mnemonic comparison before
   linking. Never overwrite a different wallet during discovery.

## Browser implementation

The wallet exposes **Unlock with passkey** when a local enrollment is
available. Choosing it uses the saved credential ID immediately. The
**Find a wallet passkey** action explicitly starts discoverable credential
selection, which is useful on a new browser or to select another credential.
Password and key-file unlock remain available. During enrollment, the wallet
creates the discoverable credential, checks PRF availability with a targeted
assertion, saves local unlock records, then publishes the signed backup.

The relay report records per-relay publication acknowledgment and read-back
verification independently. It checks for the event even if publication was
rejected or unconfirmed, and retains the signed event for retry until a copy
is verified. The report can expand to show the complete signed kind 33666
event, including encrypted content, tags and signature. A saved report may
show only the event ID when the event itself is unavailable locally.

The wallet worker opens password-encrypted snapshots in the origin
private file system (OPFS). Both alternative unlock methods recover the
same password in memory and pass it to the worker. Each method works
independently. Enabling one does not require using it alongside the
password and does not rotate the wallet encryption key.

### Local passkey records

[wallet-passkey.js](../frontend/src/wallet-passkey.js) uses the same
`{v,salt,iv,data}` envelope and HKDF and AES-GCM parameters as the relay
backup, with fresh salt and IV for each encryption. The plaintext for
both local records is the UTF-8 encoding of the **JSON string** containing
the password. The context arrays below use the same compact JSON encoding
as the relay context. Substitute the value of each variable before encoding.

| Storage | HKDF input | Context for HKDF info and AES-GCM additional data |
| --- | --- | --- |
| Local storage entry named by `profile`, containing `{author,id,local}` | Credential PRF output | `[profile,"local",author,id]` |
| OPFS file named by `profile`, containing the envelope directly | UTF-8 bytes of trimmed recovery words | `[profile,"snapshot",location.origin,profile]` |

Here `id` is the credential ID and `local` is the encrypted envelope.
If the local record is missing or belongs to another credential, the
client can use the words from a verified, decrypted relay backup to open
the OPFS envelope. If that fails, the user can unlock with the password
and link the passkey after the recovered words match the wallet's words.
Fresh restoration saves local records only when the restored words match
the passkey backup.

### Optional 256-bit key file

[wallet-keyfile.js](../frontend/src/wallet-keyfile.js) implements a local
possession-based unlock method that works without WebAuthn or PRF. It
neither creates nor queries a kind 33666 event.

1. In a secure browser context, unlock with the password and confirm it
   again before generating a file. Generate 32 random key bytes and a
   separate 12-byte random IV with `crypto.getRandomValues`.
2. Import the key bytes directly as an AES-256-GCM key. Encrypt the raw
   UTF-8 password bytes without JSON quoting. Use a 128-bit tag and the
   UTF-8 encoding of `JSON.stringify(["scruple.testnet.keyfile.v1",location.origin])`
   as additional authenticated data.
3. Download the 32 raw bytes as `scruple-<iv>.walletkey`. The filename
   uses the unpadded base64url IV. The file has no header or metadata.
   Keep the candidate envelope in memory until the user selects the file.
4. Require exactly 32 bytes and successfully decrypt the candidate
   envelope before replacing the active local storage entry at
   `scruple.testnet.keyfile.v1`. Its JSON value is
   `{"iv":"<iv>","data":"<ciphertext-and-tag>"}`, with both values encoded
   as unpadded base64url. The storage name carries the version.
5. On unlock, read the IV from the stored record and authenticate the
   ciphertext with the selected file. Reject a wrong file or modified
   record. The filename plays no role in verification.
6. Disabling this method requires password confirmation and removes the
   local entry. Replacement and removal cannot invalidate copied pairs
   of old files and envelopes.

Keep the file separate from browser data. Anyone with the file and its
matching record can recover the wallet password. A file alone cannot
restore a wallet after site data is cleared. Keep the recovery words offline.

## Security and deployment

### Quantum resistance

The key-file path relies on a uniformly random 256-bit symmetric key and
AES-256-GCM. It does not use a public-key signature or perform remote
authentication. The strength of this path does not extend to every way
of opening the wallet. An attacker with a snapshot can still attack the
password directly. The relay event uses secp256k1 Schnorr signatures,
and the client does not require a post-quantum WebAuthn algorithm.
This profile provides no end-to-end post-quantum authentication guarantee.

### Passkey recovery

The [WebAuthn PRF extension](https://www.w3.org/TR/webauthn-3/#prf-extension)
is required for the passkey path. A signature alone cannot substitute for
the PRF. Relay recovery
requires access to the original RP ID, a compatible credential provider,
and at least one relay retaining the event. The client must know which
relays to query. No relay changes or global credential directory are needed.

The author, credential ID, timestamp and ciphertext length are public.
Queries can correlate a user with this backup. A compromised RP can access
secrets during use. Replacing a passkey or deleting a relay event cannot
revoke copies of an old backup. Protect the credential and keep an offline
mnemonic. This event backs up recovery material only. Pending payments,
undelivered tokens and mint history may require separate recovery.
