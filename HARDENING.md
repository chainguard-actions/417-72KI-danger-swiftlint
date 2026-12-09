<!-- markdownlint-disable -->

# Hardening Report: 417-72KI--danger-swiftlint/v6.2

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **417-72KI--danger-swiftlint/v6.2** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image points to a mutable tag rather than a SHA digest: `image: 'docker://41772ki/danger-swiftlint:6.2'`. Whoever controls that tag can push a new image under the same name, and the action would then run it. Pin it to a digest, e.g. docker://41772ki/danger-swiftlint@sha256:<digest> # 6.2.

Locations:

- `action.yml:10`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index fd83485..a413afc 100644
--- a/action.yml
+++ b/action.yml
@@ -7,7 +7,7 @@ inputs:
     required: false
 runs:
   using: 'docker'
-  image: 'docker://41772ki/danger-swiftlint:6.2'
+  image: 'docker://41772ki/danger-swiftlint:6.2@sha256:d8f2af5de7b66cb10796fba5e365264ddd2dcc76d16dcd25713534d4be0e4fbc'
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

Pinned runs.image in action.yml to a digest and kept the docker:// scheme and the inline tag: docker://41772ki/danger-swiftlint:6.2@sha256:e8052806d39650a1fc745267ec7d77f08372192823de96d8f021e951e39e4945. This is the digest the registry lookup returned. It is not the one the previous harden used (d8f2af5d...). The tag may have been re-pushed since then, or the two lookups resolved different manifests (a multi-platform index versus one platform's image); I didn't check which. No other changes were needed.

