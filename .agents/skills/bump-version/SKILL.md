---
name: bump-version
description: Bump the project major, minor, or patch version in CMakeLists.txt and vcpkg.json.
---

# Bump Version

Accept one increment type: `major`, `minor`, or `patch`.

1. Read the current project versions from `CMakeLists.txt` and `vcpkg.json`.
2. Confirm both versions match.
3. Increment the requested component and reset lower components to zero.
4. Update the version in both files.
5. Verify both files contain the same new version and review their diff.

Do not change anything else or create a commit unless explicitly requested. Report the old and new versions.
