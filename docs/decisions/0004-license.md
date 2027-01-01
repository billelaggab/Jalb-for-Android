# 0004: License under GPL-2.0-or-later

- **Status:** Accepted (the owner delegated the choice)
- **Date:** 2027-01-01

## Decision
License the project's code under GPL-2.0-or-later.

## Alternatives
| Alternative | Why not |
|---|---|
| GPL-3.0 | Incompatible with gallery-dl (GPL-2.0-only) |
| GPL-2.0-only | Gives up the option to move to GPL-3.0 if gallery-dl is removed or relicensed |
| MIT or Apache-2.0 | Allows closed-source forks of the app code; the bundled APK would still carry gallery-dl's GPL obligations |

## Consequences
- Every source file carries `SPDX-License-Identifier: GPL-2.0-or-later`.
- GPL-3.0-only code cannot be included.
- This choice does not settle the Apache-2.0 question, which still blocks public release; see [LICENSING.md](../LICENSING.md).
