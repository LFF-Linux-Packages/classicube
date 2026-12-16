# ClassiCube for LPM

This repository packages the latest stable Linux 64-bit ClassiCube release. GitHub Actions checks upstream's latest release, checks out that exact tag, compiles its Linux client, builds a `.lpm` archive with LPM, and publishes the archive on this repository's matching `vVERSION` release.

Install the published version with `lpm install classicube VERSION`. The package adds the `classicube` command and installs runtime libraries with the detected host package manager.

To build locally from an LPM package source directory, use `lpm build DIRECTORY VERSION`. The directory must contain the matching `lpm.toml` and the compiled `ClassiCube` executable.
