<!--
  Copyright (c) 2026 ZombieTech LLC. All rights reserved.

  SPDX-License-Identifier: PolyForm-Strict-1.0.0
  See LICENSE in the project root for the full terms.

  Licensing inquiries: license@zombietech.biz
-->

## File Headers

Every new source file must begin with the copyright/license header for its language. Copy the appropriate template verbatim as the first block of the file — do not paraphrase or abbreviate it.

| Language                | Template                        |
|-------------------------|---------------------------------|
| Python                  | `Headers/FileHeader_Python.txt` |
| JavaScript / TypeScript | `Headers/FileHeader_JS.txt`     |
| Java                    | `Headers/FileHeader_Java.txt`   |
| HTML                    | `Headers/FileHeader_HTML.txt`   |
| Markdown                | `Headers/FileHeader.MD.txt`     |

AI prompt files (`.prompt`) get no header: their whole text is sent to the model as the
instruction, so a copyright block would only add noise to it. JSON files get none either, because
JSON has no comment syntax. To add headers to every file in an existing project at once, give an
agent the instructions in `Headers/FileHeader_Prompt.txt`.

The default templates above don't contain the license terms themselves. They carry
`SPDX-License-Identifier: PolyForm-Strict-1.0.0` and point to the project's root `LICENSE` file,
so any project using them **must** have a root `LICENSE` holding a
`Copyright (c) <year> ZombieTech LLC` line followed by the unmodified PolyForm Strict 1.0.0 text
(https://polyformproject.org/licenses/strict/1.0.0). Without that file, the header references
terms that don't exist in the repo. To change a project's license later (e.g. to PolyForm
Noncommercial), replace `LICENSE` and the SPDX identifier together.

A project that is
itself a commercial ZombieTech LLC product (sold or operated as a paid product/service, not merely
used personally) uses the proprietary variants instead — same copyright holder, license terms
swapped to proprietary/all-rights-reserved: `Headers/FileHeader_Python_Proprietary.txt` and
`Headers/FileHeader_JS_Proprietary.txt`. A project's `AGENTS.md`/`CLAUDE.md` states explicitly which
pair applies; do not assume the default. Proprietary projects also ship a root `LICENSE` restating the
proprietary header's terms (see `BizMan/LICENSE`), so the repo never shows "No license."
