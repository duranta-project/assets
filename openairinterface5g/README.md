<!-- SPDX-License-Identifier: CC-BY-4.0 -->

<h1 align="center">
    <a href="https://lfnetworking.org/projects/duranta/"><img src="https://raw.githubusercontent.com/duranta-project/governance/main/logos/Duranta-Logo-Color.png" alt="Duranta OAI" width="550"></a>
</h1>

# RAN and UE

This directory will contain shared assets and documentation translations
related to the RAN and UE sub-project of [Duranta](https://lfnetworking.org/projects/duranta/).

## Project Repository

[openairinterface5g](https://github.com/duranta-project/openairinterface5g)

## Directory Structure

### Images

Images are stored under `images/`, mirroring their original paths in the `openairinterface5g`
repository, without an additional inner `images/` directory.

This structure centralizes image assets while preserving their original directory hierarchy.
It makes images easier to trace back to their upstream locations and avoids unnecessary nested `images/` directories.

For example:

- `doc/RRC/ho.png` is stored as `images/doc/RRC/ho.png`.
- `doc/images/nr-ue-threads.svg` is stored as `images/doc/nr-ue-threads.svg`.

Place new images in the directory corresponding to the document that uses them.
For example, an image used by `doc/RUNMODEM.md` should be placed in `images/doc/`.
