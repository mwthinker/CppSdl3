---
name: bump-vcpkg
description: Bump the Microsoft vcpkg registry baseline in vcpkg-configuration.json. Use when asked to update the vcpkg baseline.
---

# Bump vcpkg

From the repository root, fetch the registry's latest default-branch commit:

```bash
git ls-remote --exit-code https://github.com/microsoft/vcpkg HEAD
```

Use the result's full 40-character hash as the `baseline` in `vcpkg-configuration.json`. Change nothing else.

Verify the file is valid JSON and contains the fetched hash. Report the old and new hashes. If lookup fails, do not edit the file.
