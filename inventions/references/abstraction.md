# The Abstraction Principle

A disclosure pinned to one specific implementation describes a *product*, not an *invention*. The contribution worth capturing is the underlying technical approach — the thing a competitor could implement differently and still be practicing. So every finding is characterized at the level of the inventive concept, while keeping a concrete code reference so the disclosure stays grounded and supports enablement.

## The test

- If a description could only ever apply to *this exact code*, it is too narrow — abstract up one level.
- If a competitor could build it differently and still be doing the same essential thing, the description is at about the right level.

Abstract up *one* level, not into vagueness. "A method for improving software" is useless. The target is the specific technical mechanism, stated independently of the particular library, language, or framework that happens to implement it here.

## Abstract the mechanism, keep the reference

For every finding, record both:

- **abstract_mechanism** — the contribution stated at the inventive-concept level.
- **concrete_reference** — the specific code (file and line range) that implements it.

Keeping both is what preserves enablement: the abstraction defines the contribution's reach, while the concrete reference shows it actually works and how. Disclosures and claim angles should foreground the abstraction; the concrete reference travels alongside as support.

## Worked translations

| Implementation detail (too narrow on its own) | Abstracted mechanism (foreground this) |
| --- | --- |
| "calls `bcrypt.compare()`" | "applies a one-way cryptographic transformation to verify a credential" |
| "stores rows in PostgreSQL" | "persists state to durable transactional storage" |
| "uses Redis with a 30s TTL" | "maintains transient shared state in an in-memory store with time-bounded validity" |
| "sends an HTTP POST to the pricing service" | "transmits a request to a remote pricing component over a network protocol" |
| "sorts with a custom comparator then dedupes" | "orders candidates by a composite priority function and collapses equivalents in a single pass" |

Notice the pattern: drop the proper noun (the library/product), keep the *function it performs* and *how*. The concrete reference (`auth/verify.go:45`) rides along so nothing is lost.

## Why it also helps the attorney

Framing at the inventive-concept level surfaces the genus the attorney may want to claim, makes the problem/solution/benefit legible, and flags where the contribution is broad versus where it is tied to specifics. It is the difference between handing counsel "we used library X" and handing them "we solve problem P by mechanism M, demonstrated at file:line." The second is draftable; the first is not.
