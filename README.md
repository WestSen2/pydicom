# pydicom DICOM Research Tools

A standalone Kimi plugin for privacy-conscious, local DICOM inspection and research workflows. It includes the complete upstream helper scripts and both technical references. It performs no PACS, DIMSE, DICOMweb, or authenticated-service operations.

## Requirements

- Python 3.12 or newer for the reviewed pixel stack. pydicom 3.0.2 alone supports Python 3.10 or newer.
- pydicom 3.0.2 for the reviewed workflows.
- NumPy 2.5.3 and Pillow 12.3.0 for the reviewed uncompressed-pixel and rendering stack.
- Install only required dependencies in an isolated environment. The core command is `uv pip install "pydicom==3.0.2"`; the reviewed pixel stack is documented in `skills/pydicom/SKILL.md`.

Optional transfer-syntax codecs and plugins, including pylibjpeg components, pyjpegls, and python-gdcm, are not installed by this plugin. Their licenses, binary wheels, platform support, and native memory-safety exposure can differ. Resolve and verify them through a controlled deployment process. Plugin availability does not validate a particular codestream, and decoded or rendered output requires independent technical checking.

## Mandatory privacy and scientific boundaries

Use only local data you are authorized to access. DICOM identifiers can occur in metadata, filenames, private elements, sequences, overlays, structured content, and pixels. Do not print complete datasets or export full metadata by default.

Pseudonymization is not guaranteed anonymization or regulatory de-identification. A tag-removal script cannot establish DICOM PS3.15, HIPAA, GDPR, or other compliance. Preserve originals, audit derivatives, protect deterministic keys and UID maps as re-identification secrets, and obtain qualified privacy and DICOM review for the intended purpose and recipient.

pydicom and these helpers are not diagnostic tools. Pixel previews, metadata checks, conversions, and codec results do not establish diagnostic validity or regulatory suitability. Set explicit file, frame, decoded-byte, and output limits before parsing untrusted or unusually large input.

## Install as a skill

Copy this plugin's complete `skills/pydicom/` directory, including `scripts/` and `references/`, into one supported skill location:

- Kimi Code user skills: `~/.kimi-code/skills/`
- Portable user skills: `~/.agents/skills/`
- Project Kimi Code skills: `.kimi-code/skills/`
- Project portable skills: `.agents/skills/`

For example, a user-level Kimi Code installation must contain `~/.kimi-code/skills/pydicom/SKILL.md` and the adjacent resource directories. Copying only `SKILL.md` is insufficient.

Invoke the skill manually with `/skill:pydicom`, or ask for an authorized local DICOM inspection or pseudonymization audit in natural language.

## Helper paths

Examples in the skill use `${KIMI_SKILL_DIR}` for the directory containing `SKILL.md`. Resolve it from the loaded skill location and set it to that absolute directory if it is not already defined. After `cd "${KIMI_SKILL_DIR}"`, the documented `scripts/` and `references/` paths work without depending on the previous working directory.

Run `python3 scripts/extract_metadata.py --help` after changing to that directory to inspect the redacted aggregate-metadata helper. All helper `--help` paths are dependency-free.

## Licensing

The K-Dense skill content is MIT licensed, copyright 2025 K-Dense Inc. The underlying pydicom runtime is also MIT licensed, but it is a separate work with its own copyright and license notices. Optional codecs and plugins may use different licenses. See `ATTRIBUTION.md` and the complete K-Dense `LICENSE` file.
