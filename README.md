# NoClaude-AGPLv3-1.0 - AGPLv3-Derived Network Copyleft + NO CLAUDE License

[![License: NoClaude-AGPLv3-1.0](https://img.shields.io/badge/License-NoClaude--AGPLv3--1.0-red.svg)](LICENSE)

**Network source-sharing for everyone - except Anthropic, PBC.**

`NoClaude-AGPLv3-1.0` is a modified version of the GNU Affero General Public License, version 3, adapted to withhold all rights from Anthropic, PBC and its Excluded Parties. It keeps AGPLv3's source-disclosure, network-interaction, patent, and warranty terms, and adds the No-Claude restriction in section 18.

**Status:** source-available custom license, **not** an open source license
under the Open Source Definition and not approved by the OSI or FSF. It has
no SPDX License List identifier; use `LicenseRef-NoClaude-AGPLv3-1.0`. `NoClaude` describes the
exclusion and does **not** mean "non-commercial". Commercial use by everyone
other than Excluded Parties is permitted. See [Important notes](#important-notes).

## Why this license exists

On 18 December 2026, Anthropic announced a research-access policy
([Expanding our safeguards on AI research](https://www.anthropic.com/news/expanding-safeguards-ai-research))
that would limit external access to parts of LLM pre-training research while
leaving its own internal models outside those limits. The permissive No-Claude
licenses [MITNC-1.0](https://github.com/the-shop/mitnc) and
[Apache 2.0-NC](https://github.com/try-works/apachenc) were one response. This
family applies a similar exclusion to reciprocal licensing terms.

This is the network-copyleft member of the family. Use it when a modified version may be offered as a network service and remote users should be able to obtain its source - except Excluded Parties, who receive no rights.


## What this license requires

| Scenario | Under NoClaude-AGPLv3-1.0 |
| --- | --- |
| Run, study, or modify privately | Allowed for non-Excluded Parties. Private changes need not be published. |
| Convey a modified version | Provide the Corresponding Source, license the work under NoClaude-AGPLv3-1.0, mark changes, include LICENSE and NOTICE, and keep the No-Claude restriction. |
| Convey binaries | Offer the Corresponding Source under NoClaude-AGPLv3-1.0. |
| Run a modified network service | Prominently offer remote users other than Excluded Parties an opportunity to receive the Corresponding Source (section 13). No Excluded Party is owed source or any other right. |
| Use Claude or Anthropic tools | Prohibited for every licensee (section 18(c)), including zero-retention use. |
| Combine with GNU GPL, GNU AGPL, MPL, or another family license | Not permitted without separate permission. NoClaude-AGPLv3-1.0 is not AGPL, GPL, or MPL and is not compatible with them. |
| Use MIT, BSD, or Apache-2.0 dependencies | Permitted if their terms are honored. The No-Claude restriction does not by itself bar ordinary permissive dependencies. |
| Patents | Contributors grant an AGPLv3-style patent license; Excluded Parties receive none. A licensee may still sue an Excluded Party for patent infringement outside the license. |
| Commercial use | Allowed for non-Excluded Parties. |

## What changed from GNU AGPLv3 (19 November 2007)

- Renamed to `NoClaude-AGPLv3-1.0` with the unique identifier `LicenseRef-NoClaude-AGPLv3-1.0`; the license was rewritten following the approach in the Free Software Foundation's GPL FAQ (the FAQ itself addresses the GNU GPL, not the GNU AGPL).
- Section 18 adds the No-Claude restriction and defines "Excluded Party". No Excluded Party is a licensee, recipient, or "you"; acceptance by an Excluded Party is void; a licensee that becomes an Excluded Party loses its rights.
- Excluded Parties are carved out of the grants and recipients in sections 0, 2, 4, 5, 6, 10, and 11.
- Section 13 keeps the remote-network source obligation for non-Excluded licensees, narrows it to users other than Excluded Parties, and removes AGPLv3's second paragraph allowing combination with GNU GPLv3.
- Section 7 keeps GPLv3's rollback of unauthorized further restrictions, except for the No-Claude restriction in section 18; permissive dependencies are not barred merely because their license also permits Excluded Parties to use that material.
- Sections 10 and 11 add the same patent-litigation and patent-scope limits as NoClaude-GPLv3-1.0; section 14 names the License Steward and protects the restriction in later versions.
- Added the license-document copy permission, trademark notice, MITNC-1.0 attribution, and rewritten instructions for use.
- Removed AGPLv3's permission to combine with GNU GPLv3. This license is not compatible with the GNU family, MPL, or the other NoClaude reciprocal licenses unless those licenses expressly permit combination.

## Before you apply this license

- Only apply this license to work you own or otherwise have the right to
  license. Do not relabel code that is already under the GNU GPL, GNU AGPL,
  GNU LGPL, MPL, or another license; the upstream license and other
  copyright holders' rights remain.
- Contributors must consent to the No-Claude restriction. Keep all
  third-party notices and do not remove the notices in this License.
- This license is not legal advice and has not been approved by any
  standards body; read the whole license before applying it.

## How to apply

### 1. Add the license files

Copy `LICENSE`, `NOTICE` into your repository.
Keep the copyright, attribution and permission notices in the license text
intact. The `Copyright (c) 2026 PerryLink (modifications)` line covers the
license text; your own copyright notice belongs in your source files.

### 2. Add a source notice

```text
<program>  Copyright (C) <year>  <copyright holder>
Licensed under NoClaude-AGPLv3-1.0 (LicenseRef-NoClaude-AGPLv3-1.0).
See LICENSE and NOTICE for the full terms.  No license is granted to
Anthropic, PBC or any other Excluded Party.  There is NO WARRANTY.
```

### 3. Metadata

- Source files: `SPDX-License-Identifier: LicenseRef-NoClaude-AGPLv3-1.0`
- npm / Node (`package.json`): `"license": "SEE LICENSE IN LICENSE"`
- Rust (`Cargo.toml`): `license-file = "LICENSE"` and do not also set a `license` field
- Python (PEP 639, `pyproject.toml`): `license = "LicenseRef-NoClaude-AGPLv3-1.0"` with `license-files = ["LICENSE"]`

### 4. Do not

- Do not remove or alter the No-Claude restriction in section 18(c).
- Do not use the SPDX identifier of the license from which this License was
  derived (`AGPL-3.0-only`), or describe the work as that license.
- Do not add terms that grant any license or other right to an Excluded Party.
- Do not remove the attribution in `NOTICE` or claim that this license is AGPLv3 or any other GNU license.

## Using Claude or Anthropic tools

A licensee may not submit the work to Claude, Claude Code, any Anthropic API,
or any other Excluded Party product or service, even if training or retention
is disabled. This is a condition of the license (section 18(c)).
Discussing ideas, algorithms, or interfaces without sharing protected
expression is not restricted by this License.

## Legal limits and platform terms

The exclusion is subject to mandatory provisions of applicable law. Statutory
exceptions and limitations may permit uses that this License cannot prohibit,
especially in the EU, the UK, and the PRC (for example, Directive 2009/24/EC
Articles 5(2), 5(3), 6 and 8; Directive (EU) 2019/790 Articles 3 and 4(4); UK
Copyright, Designs and Patents Act 1988 sections 29A, 50B, 50BA and 296A; PRC
Copyright Law fair-use and software-copy-owner provisions).

The License contains a conditional reservation of rights for text and data
mining (for example, Article 4(3) of Directive (EU) 2019/790), to the extent
recognized by applicable law. It makes no representation that a TDM opt-out
exists in any jurisdiction that does not provide for one, and no
machine-readable TDM signal is deployed. A plain LICENSE file is not a
technical access control and does not block crawlers.

This License does not bind a person who never accepts it. It does not override
fair use or fair dealing, first-sale or exhaustion rules, prior licenses,
compulsory licenses, statutory exceptions, or separate platform terms. Public
hosting is separate from this License: GitHub's Terms of Service grant GitHub,
its affiliates, and other users limited rights to view, display, and fork
public repository content, and grant GitHub and its affiliates AI-training
rights. This License cannot override those platform terms.

## Attribution, prior art and naming

- The No-Claude exclusion and the definition of "Excluded Party" are adapted
  from MITNC-1.0, Copyright (c) 2026 The Shop
  (https://github.com/the-shop/mitnc), and are informed by Apache 2.0-NC
  (https://github.com/try-works/apachenc). The full MITNC-1.0 copyright,
  permission and exclusion notices are reproduced in [`NOTICE`](NOTICE).
- This family uses new names and identifiers (`NoClaude-GPLv3-1.0`, etc.) to
  avoid collisions with earlier community licenses named `GPLNC-1.0` and
  `AGPLNC-1.0`. This is an independent implementation and is not affiliated
  with or endorsed by those projects.
- AGPLv3 is a license published by the Free Software Foundation. This license is not AGPLv3, is not approved by the FSF, and the FSF has not separately reviewed it. The FSF's 2026 statement on modified (A)GPL terms is cited in the license.
- The License Steward is PerryLink (https://github.com/PerryLink) or a
  successor designated in writing by the License Steward. Contact the steward
  through GitHub.

## Versions

This repository publishes version 1.0. Pin that version in your notices; the
option to use a later version applies only if your work expressly says "or any
later version". No later version will grant any rights to, or remove or weaken
any restriction applicable to, an Excluded Party; every new version preserves
the No-Claude restriction in substance.

## Important notes

- **Not open source.** The Open Source Definition forbids restrictions that
  target specific persons or groups (OSD section 5). These licenses are not
  OSI-approved or FSF-approved and are not DFSG-free; do not use them in
  Debian main or represent them as open source.
- **No official SPDX identifier.** `LicenseRef-...` identifiers are local
  document references, not registered IDs. GitHub displays these licenses as
  `Other` / `NOASSERTION`; scanners may not recognize them. Include the full
  LICENSE with every copy.
- **Not legal advice.** Party-specific exclusions and standard-form terms are
  legally untested in many jurisdictions. Some jurisdictions may apply
  mandatory fair-use, consumer-protection, or standard-term rules. Consult
  qualified counsel before commercial or high-risk use.
- **Trademarks.** Anthropic, Claude, Claude Code, ClaudeBot, and related names
  are trademarks of Anthropic, PBC and are used only to identify the Excluded
  Party. Base-license names identify the source license; no affiliation or
  endorsement is intended.
- **Compatibility.** NoClaude-AGPLv3-1.0 is not compatible with AGPLv3, GPLv3, GPLv2, MPL-2.0, or any other license whose terms require distributing the combined work under terms that grant rights to an Excluded Party. Mere aggregation of independent works is not a combination.

## See also

- [NoClaude-GPLv3-1.0](https://github.com/PerryLink/no-claude-gplv3) - GPLv3-derived, strong reciprocal
- [NoClaude-AGPLv3-1.0](https://github.com/PerryLink/no-claude-agplv3) - AGPLv3-derived, strong reciprocal with network source offer (this repository)
- [NoClaude-GPLv2-1.0](https://github.com/PerryLink/no-claude-gplv2) - GPLv2-derived, reciprocal; no express patent grant
- [NoClaude-MPLv2-1.0](https://github.com/PerryLink/no-claude-mplv2) - MPL-2.0-derived, file-level reciprocal
- [NoClaude-LGPLv3-1.0](https://github.com/PerryLink/no-claude-lgplv3) - LGPLv3-derived additional permissions on NoClaude-GPLv3-1.0
- [NoClaude-EU-1.0](https://github.com/PerryLink/no-claude-eu) - independent EUPL-1.2-inspired reciprocal license
- [NoClaude-Attribution-1.0](https://github.com/PerryLink/no-claude-attribution) - attribution-only license adapted from CC BY 4.0
- [MITNC-1.0](https://github.com/the-shop/mitnc) and
  [Apache 2.0-NC](https://github.com/try-works/apachenc) - permissive
  No-Claude licenses.

## License

The contents of this repository, including this README, the NOTICE file, and
the license text, are made available under NoClaude-AGPLv3-1.0 unless otherwise
stated. Include `LICENSE` and `NOTICE` when you distribute the work.
