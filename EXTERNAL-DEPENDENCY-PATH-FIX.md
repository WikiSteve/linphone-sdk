# Compute external dependency paths on directory boundaries

Linphone SDK computes paths from the build directory to the source directory for dav1d and OpenH264. The current helper compares characters, so when a source directory and a build directory share a partial directory name it can drop part of the source path.

For example, on Linux it returns `..//ne` for `/lab/linphone` relative to `/lab/linphone-build`. The correct result is `../linphone`.

Use CMake's path calculation. It returns a relative path on the same Windows drive and preserves the absolute source path across drives. Normalize equal paths to `.`. Quote the source and working directory in the dav1d Meson configure template.

## Verification

The native Linux path test ran the actual helper from each Git revision in CMake 3.28.3. Upstream failed six of seven cases. The candidate passed all seven, including shared-prefix directories, nested directories and equal paths.

The Windows x86-64 CMake 3.28.3 probe ran in an isolated Wine 9.0 prefix. It generated the SDK's dav1d configure and OpenH264 build and install scripts. All nine checks passed. Both dependencies resolved to existing input files for same-drive, mixed-case drive-letter and both cross-drive combinations. Equal paths returned `.`. Spaces remained quoted in the generated arguments.

The Linux integration test runs the SDK's actual native ExternalProject recipes for pinned dav1d and OpenH264, with shared-prefix source and build directory names. On upstream master, Meson could not find dav1d's build file and Make could not find OpenH264's Makefile. The candidate built and installed both dependencies. A program linked against the resulting static archives reported dav1d 1.4.3 and OpenH264 2.2.0.

Full Android and Windows SDK builds were outside these checks.

- Upstream master `82843597f920f0ecee9ddcb727929aae9d701191`
- Candidate `a0eff6debd66a08b56b4716fff7b91ba89f25850`
