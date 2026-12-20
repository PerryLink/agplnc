# AGPLNC-1.0 - Network Copyleft + NO CLAUDE License

[![License: AGPLNC-1.0](https://img.shields.io/badge/License-AGPLNC--1.0-red.svg)](LICENSE)

**Network copyleft for everyone - except Anthropic, PBC.**

`AGPLNC-1.0` is a network copyleft license derived from the [GNU Affero
General Public License, version 3](https://www.gnu.org/licenses/agpl-3.0.html).
It keeps AGPLv3's source-disclosure, same-license, network-interaction,
patent, and warranty terms, and adds an explicit exclusion and reservation of
rights against **Anthropic, PBC** (its affiliates, personnel acting on its
behalf, crawlers, training/evaluation pipelines, products, and internal
research models).

AGPLNC-1.0 is a **source-available custom license**. It is not approved by
the Open Source Initiative or the Free Software Foundation, it has no
official SPDX identifier, and GitHub will show it as `Other` / custom.
"NC" means **No Claude**, not "non-commercial".

## Why this exists

On December 18, 2026, Anthropic announced ([*Expanding our safeguards on AI
research*](https://www.anthropic.com/news/expanding-safeguards-ai-research))
that its next Opus model would block public users from conducting LLM
pretraining research (pretraining data, tokenizers, model architectures,
optimizers, and scaling, at all model sizes) and cap released models' AI R&D
capabilities - while keeping its own internal research models uncapped.

Permissive No-Claude licenses such as
[MITNC-1.0](https://github.com/the-shop/mitnc) and
[Apache 2.0-NC](https://github.com/try-works/apachenc) cover permissive
projects. AGPLNC-1.0 covers projects whose code runs as a network service:
the people who interact with a modified version remotely must be able to get
its source - except that Anthropic and its affiliates receive no rights to
the work at all.

## What AGPLNC-1.0 requires

| Scenario | Under AGPLNC-1.0 |
| --- | --- |
| Run, study, or modify privately | Allowed for non-Excluded Parties. Private changes need not be published. |
| Convey a modified version | Make the Corresponding Source available, license the work under AGPLNC-1.0, mark changes, include the license and notices, and keep the No-Claude restriction intact. |
| Convey binaries | Offer the Corresponding Source under AGPLNC-1.0. |
| Run a modified network service | Prominently offer all remote users an opportunity to receive the Corresponding Source of your version (section 13). This obligation applies only to non-Excluded Parties. |
| Send the code to Claude, or let Anthropic use it | No license or other right is granted to any Excluded Party. No pass-through. |
| Combine with GPL, AGPL, MPL, or another OSI copyleft license | Not permitted. The No-Claude exclusion makes AGPLNC-1.0 incompatible with those licenses. |

If you only need source-sharing when you distribute copies and not when you
run a network service, use [GPLNC-1.0](https://github.com/PerryLink/gplnc).

## What changed from GNU AGPLv3

- Renamed to `AGPLNC-1.0`; the GNU AGPL preamble was removed and the
  instructions for use were rewritten.
- The No-Claude restriction in section 18 defines "Excluded Party" and
  reserves all rights against it. No Excluded Party is "you", a licensee, or
  a recipient, and no license or other right is granted to any Excluded Party.
- Section 7's permission to remove "further restrictions" from a program was
  removed; added terms may not grant or purport to grant any right to an
  Excluded Party.
- Section 10's automatic downstream grants and section 11's patent grants do
  not extend to Excluded Parties.
- Section 13 keeps the AGPL remote-network source obligation. Its second
  paragraph (permission to combine with GNU GPLv3) was removed, because it
  conflicts with the No-Claude restriction.
- Section 14 now names the license steward instead of the Free Software
  Foundation.
- The remaining AGPLv3 terms - definitions, source and object-code
  distribution, the anti-circumvention and patent provisions, warranty
  disclaimers, and limitation of liability - are preserved.

## How to apply AGPLNC-1.0

### 1. Add `LICENSE`

Copy [`LICENSE`](LICENSE) into the root of your repository. Keep the license
text intact, including the attribution at the top. Your program's own
copyright notice belongs in your source files, not in a rewrite of the
license's attribution.

### 2. Add a notice to your source files

```text
<one line to give the program's name and a brief idea of what it does.>
Copyright (C) <year>  <name of author>

This program is licensed under AGPLNC-1.0.  You may redistribute it and/or
modify it under the terms of AGPLNC-1.0.

No Excluded Party (as defined in AGPLNC-1.0) receives any license, permission,
or other right under AGPLNC-1.0.

This program is distributed in the hope that it will be useful, but WITHOUT
ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS
FOR A PARTICULAR PURPOSE.  See AGPLNC-1.0 for more details.

You should have received a copy of AGPLNC-1.0 along with this program.  If
not, see <https://github.com/PerryLink/agplnc/blob/main/LICENSE>.
```

For machine-readable metadata, use the custom identifier
`LicenseRef-AGPLNC-1.0` (not `AGPL-3.0-only`, `AGPL-3.0-or-later`, or a bare
`AGPLNC-1.0`):

```text
SPDX-License-Identifier: LicenseRef-AGPLNC-1.0
```

### 3. Update package metadata

- **npm / Node / TypeScript (`package.json`)**: `"license": "SEE LICENSE IN LICENSE"`
- **Rust (`Cargo.toml`)**: use `license-file = "LICENSE"` and do not also set `license = "..."`
- **Python (PEP 639, `pyproject.toml`)**: `license = "LicenseRef-AGPLNC-1.0"` with `license-files = ["LICENSE"]`

### 4. Do not

- Do not remove or alter the No-Claude restriction in section 18.
- Do not use AGPL-3.0 identifiers or describe the work as AGPL-licensed.
- Do not combine AGPLNC-1.0 code with code licensed only under the GNU AGPL,
  GNU GPL, MPL, or another license that does not permit the No-Claude
  restriction.

## Important notes

- **Source-available, not open source.** The Open Source Definition forbids
  restrictions that target specific persons or groups (OSD section 5).
  AGPLNC-1.0 is therefore not approved by the OSI or the FSF.
- **Not legal advice.** Party-specific source-license exclusions are legally
  untested in many jurisdictions. Consult counsel before relying on
  AGPLNC-1.0 for a commercial or high-risk project.
- **Not compatible with the GNU GPL family.** The exclusion is an added
  restriction, and AGPLNC-1.0 does not permit relicensing under the GNU GPL
  or any other license that lacks the same exclusion.
- Anthropic, Claude, Claude Code, and related names are trademarks of
  Anthropic, PBC. They are used here only to identify the excluded party.

## See also

- [GPLNC-1.0](https://github.com/PerryLink/gplnc) - the same exclusion with
  GPLv3 strong copyleft.
- [MPLNC-1.0](https://github.com/PerryLink/mplnc) - the same exclusion with
  MPL-2.0 file-level copyleft.
- [MITNC-1.0](https://github.com/the-shop/mitnc) and
  [Apache 2.0-NC](https://github.com/try-works/apachenc) - permissive
  No-Claude licenses.
