# CachyOS source signing keys

These are public keys, pinned to the three fingerprints listed in the official
`CachyOS/linux-cachyos` server PKGBUILD. The updater accepts no other signer and
does not retrieve keys automatically.

| File | Primary fingerprint | Publisher |
| --- | --- | --- |
| `ptr1337.asc` | `E8B9AA39F054E30E8290D492C3C4820857F654FE` | Peter Jung (`admin@ptr1337.dev`) |
| `ptr1337-cachyos.asc` | `FA8F4EED8E0A3C02E087A18E886DC30D41BCA90F` | Peter Jung (`ptr1337@cachyos.org`) |
| `naim.asc` | `E18447AC260021D31F3FF6C4C8A2A4774B8B63C4` | Eric Naim (`dnaim@cachyos.org`) |

The key material was retrieved from
`https://keys.openpgp.org/vks/v1/by-fingerprint/<fingerprint>` (`ptr1337.asc` and
`naim.asc` on 2026-10-19; `ptr1337-cachyos.asc` on 2026-12-17) and checked against
the fingerprints above. Refreshing an expired key or changing an approved signer
is an explicit repository change. Never work around a verification failure by
disabling signature verification.
