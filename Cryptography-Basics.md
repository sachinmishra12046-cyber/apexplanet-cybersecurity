# Cryptography Basics

| Concept | Meaning |
|---|---|
| Symmetric encryption | The same secret key is used for encryption and decryption. AES is an example. |
| Asymmetric encryption | Uses a public/private key pair. |
| Hashing | Produces a fixed-length digest of data. |
| Digital certificate | Binds an identity to a public key. |
| TLS | Protects network communication in transit. |

## File hashing

I calculated the MD5 and SHA-256 digests of a sample text file. MD5 produces a 128-bit digest and SHA-256 a 256-bit digest. MD5 is not suitable for security-sensitive integrity checks.

## OpenSSL exercise

The AES file encryption/decryption exercise demonstrates how a temporary password can derive an encryption key. Comparing the decrypted file with the original checks whether the data was recovered. CBC mode by itself does not authenticate data; authenticated encryption is preferable in production.

Certificate inspection covers the subject, issuer, TLS version and cipher. Validating the certificate chain and hostname is essential when trusting a server.

The report includes the actual original hashing output. Separate encryption/decryption and certificate screenshots were not available for the report.
