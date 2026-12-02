# AES-GCM for the encrypt and decrypt operators

* Status: accepted
* Deciders: maroonedai maintainers
* Date: 2026-11-26

## Context and Problem Statement

The anonymizer's `encrypt` operator replaces a detected value with ciphertext, and `decrypt` restores it during deanonymization. Upstream Presidio (`aes_cipher.py`) uses AES-CBC with PKCS7 padding and a random 16-byte IV. That output is unauthenticated: an attacker can flip ciphertext bits to change the decrypted value without knowing the key (CBC is malleable), and nothing detects the change. Redacta does not need to decrypt Python Presidio output (see ADR-0001). In addition, `System.Security.Cryptography` AES throws `PlatformNotSupportedException` in Blazor WASM. Which cipher should Redacta use, and where does it run?

## Decision Drivers

* Tampered ciphertext must be detected on decrypt, not silently turned into a different value.
* No Python compatibility requirement, so upstream's mode is not binding.
* Use .NET primitives only. No hand-rolled cryptography.
* Encryption keys stay in server configuration and are never sent by clients.
* AES is not available in Blazor WASM.

## Considered Options

* AES-GCM (authenticated encryption, `System.Security.Cryptography.AesGcm`)
* AES-CBC with HMAC-SHA256 (encrypt-then-MAC)
* AES-CBC with PKCS7 and a random IV, as upstream (unauthenticated)

## Decision Outcome

Chosen option: "AES-GCM", because it is the only option that authenticates the ciphertext with a single .NET primitive and no MAC composition of our own.

Rules:

1. The `encrypt` operator MUST use AES-GCM. Redacta MUST NOT offer AES-CBC.
2. Each encryption MUST use a fresh random 96-bit nonce and a 128-bit tag, and the nonce and tag MUST travel with the ciphertext so `decrypt` needs only the key. The cipher MUST be created with `new AesGcm(key, tagSizeInBytes: 16)`; the `AesGcm(key)` constructor is obsolete since .NET 8 (SYSLIB0053) (corrected 2026-12-01).
3. `decrypt` MUST fail with an exception when tag verification fails. It MUST NOT return unauthenticated plaintext.
4. Keys MUST be 128, 192 or 256 bits, the sizes `AesGcm` accepts.
5. For `/anonymize` and deanonymization over HTTP, the key MUST come from server configuration only. Requests MUST NOT carry a key.
6. Encrypt and decrypt requested from Blazor WASM MUST run on the server through MapRedacta (see ADR-0008, ADR-0009), with the server-side key.
7. Keys MUST be raw 128-, 192- or 256-bit byte values, stored Base64-encoded in configuration. There MUST NOT be a string-to-key conversion or KDF (upstream accepts a string key as raw UTF-8 bytes; Redacta does not). The encrypted value MUST be `Base64Url(nonce[12] ‖ ciphertext ‖ tag[16])`.
8. Clients MUST decrypt through `POST /redacta/v1/deanonymize` (see ADR-0008). `Redacta.Client` implements `IDeanonymizer` over that route, and the server uses its configured key.

### Positive Consequences

* Tampering is detected on decrypt.
* No padding, so no padding-oracle exposure.
* Keys never leave the server for client-originated calls.

### Negative Consequences

* Redacta ciphertext does not decrypt in Python Presidio, and Presidio ciphertext does not decrypt in Redacta.
* Blazor WASM apps cannot encrypt or decrypt offline. Those calls need the server.
* Random 96-bit nonces limit how many values one key should encrypt before rotation; documentation must say so.
* In-process use on any platform where `AesGcm.IsSupported` is false fails at run time. `AesGcm.IsSupported` on MAUI iOS and Android is checked by a Phase 1 verification task.

## Pros and Cons of the Options

### AES-GCM

* Good, because confidentiality and integrity come from one standard primitive.
* Good, because there is no padding to handle.
* Bad, because nonce reuse under the same key breaks both confidentiality and integrity.
* Bad, because it is unavailable in Blazor WASM.

### AES-CBC with HMAC-SHA256

* Good, because it authenticates the ciphertext.
* Bad, because we would compose the MAC ourselves (key separation, MAC over IV and ciphertext, constant-time compare), which is easy to get wrong.
* Bad, because it is also unavailable in Blazor WASM.

### AES-CBC as upstream

* Good, because it is the same scheme as upstream.
* Bad, because it is unauthenticated and malleable: modified ciphertext decrypts to a different value without detection.
* Bad, because matching upstream gives no benefit when Python compatibility is out of scope.

## Links

* https://learn.microsoft.com/en-us/dotnet/core/compatibility/cryptography/5.0/cryptography-apis-not-supported-on-blazor-webassembly
* Refines ADR-0001
* Related: ADR-0008, ADR-0009
