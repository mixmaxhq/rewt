## Changelog
* 3.1.0 Upgrade `jsonwebtoken` from ^8.3.0 to ^9.0.3 (closes CVE-2022-23539, CVE-2022-23540, CVE-2022-23541 and, through `jws` ^4.0.1, CVE-2025-65945). `jsonwebtoken` 9 needs Node.js >= 12. rewt signs and verifies with HS256 and a string secret, which `jsonwebtoken` 9 handles the same way as 8, so tokens stay compatible across versions.
* 3.0.0 Drop `node-redis-scripty`; the secret is read with `redisConn.eval` directly (entry added afterwards; published to npm on 2024-12-11).
* 2.0.0 BREAKING CHANGE: move to async/await instead of callbacks
* 1.1.0 Provide a redis connection instead of a redis URI to the constructor.
* 1.0.1 Use async versions of jsonwebtoken
* 1.0.0 Initial release
