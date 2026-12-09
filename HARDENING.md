<!-- markdownlint-disable -->

# Hardening Report: 417-72KI--danger-swiftlint/v6.4

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **417-72KI--danger-swiftlint/v6.4** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image points to a mutable tag instead of a SHA digest: `image: 'docker://41772ki/danger-swiftlint:6.4'`. Pin it as docker://41772ki/danger-swiftlint@sha256:<digest> # 6.4.

Locations:

- `action.yml:10`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 79d3ddc..9b1ba90 100644
--- a/action.yml
+++ b/action.yml
@@ -7,7 +7,7 @@ inputs:
     required: false
 runs:
   using: 'docker'
-  image: 'docker://41772ki/danger-swiftlint:6.4'
+  image: 'docker://41772ki/danger-swiftlint:6.4@sha256:c23bb7c31f726d4d3795bdcdb952e922d460fb3097bc5f7b38854e00f3e7c9c9'
 branding:
   icon: 'alert-circle'
   color: 'purple'

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image to docker://41772ki/danger-swiftlint:6.4@sha256:2b867a256cfa54c5df2e834d0a7e12dc78b55028b1c3e8ab0dc1943b47a9c2a0, keeping the docker:// scheme and the tag inline. The digest came from a fresh registry lookup. It differs from the one the previous harden used (c23bb7c3...). Either the 6.4 tag was re-pushed upstream, or one of the two digests is for the multi-arch index and the other for a single-platform manifest.

