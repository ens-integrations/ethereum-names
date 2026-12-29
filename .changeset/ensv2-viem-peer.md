---
"@1001-digital/ethereum-names": minor
---

Require `viem` `^2.35.0` as a peer dependency. Earlier versions resolve ENS names through the old Universal Resolver, which does not support ENSv2.

Migration: upgrade `viem`. If you pass a `client` or `chain` that sets its own `ensUniversalResolver` address, update that address in the same step. With an older address, `viem` 2.35.0 and later either fail every ENS lookup or keep returning answers without ENSv2 support, depending on the contract. On mainnet the current address is `0xeeeeeeee14d718c2b47d9923deab1335e144eeee`. The `mainnet` chain from `viem/chains` already uses it.
