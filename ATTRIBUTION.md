# Attribution

## Source and exact commit

This standalone Kimi plugin is a conversion of the `pydicom` skill from K-Dense Scientific Agent Skills.

- Upstream project: K-Dense Scientific Agent Skills
- Upstream author: K-Dense Inc.
- Source skill: `skills/pydicom`
- Exact source commit: `4c84072e38c381581b8217a314211d24cc20a4d3`
- Source at that commit: https://github.com/K-Dense-AI/scientific-agent-skills/tree/4c84072e38c381581b8217a314211d24cc20a4d3/skills/pydicom
- Skill-content copyright: Copyright (c) 2025 K-Dense Inc.

The read-only source snapshot supplied for this conversion does not contain Git metadata. The exact commit above is the conversion input identifier and is recorded verbatim; it could not be independently confirmed with a local `git rev-parse` operation.

## License boundaries

The K-Dense-authored skill content, including its instructions, helper scripts, and references, is provided under the MIT License, copyright 2025 K-Dense Inc. The complete, unmodified K-Dense MIT license text is in this plugin's `LICENSE` file.

The underlying pydicom runtime is a separate work that is also MIT licensed. Its own copyright holders and license notices apply to the runtime package. The matching SPDX identifier does not merge the two works or replace the notices distributed with pydicom.

Optional codecs and pixel plugins, including pylibjpeg, pylibjpeg-libjpeg, pylibjpeg-openjpeg, pylibjpeg-rle, pyjpegls, python-gdcm, NumPy, and Pillow, may have different licenses, notices, binary distributions, and platform support. Review the exact artifacts selected for deployment. No license for optional codecs is inferred from the K-Dense skill-content license.

## Kimi conversion modifications

- Generated a standalone Kimi `skill-only` manifest and localization structure for `pydicom`.
- Copied the complete upstream `scripts/` and `references/` trees. No helper algorithm or technical reference was intentionally changed beyond portable invocation guidance.
- Added `${KIMI_SKILL_DIR}` path guidance and updated helper examples to use Python 3 and skill-relative invocation from that directory.
- Added this attribution, the standalone README, the full K-Dense MIT `LICENSE`, and a fully translated `locales/zh-CN.json` including prompts and skill overrides.
- Preserved the authorized-local-data boundary, identifier-protection rules, recursive pseudonymization guidance, secret-handling requirements, non-diagnostic scope, compliance limitations, bounded-resource checks, and cautious optional-codec guidance.
- Added an explicit user-approval gate before dependency changes; documented installer commands are for a user-managed isolated environment and are not run automatically.
- Excluded non-portable host restrictions and APIs, event automation, installer scripts, linked files, and machine-specific installation paths.

No registration, installation, publishing, commit, or dependency installation was performed as part of the conversion.
