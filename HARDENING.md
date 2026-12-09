<!-- markdownlint-disable -->

# Hardening Report: 417-72KI--danger-swiftlint/v6.3

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **417-72KI--danger-swiftlint/v6.3** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action points to its image by a mutable tag, not a SHA256 digest: `image: 'docker://41772ki/danger-swiftlint:6.3'`. Whoever controls that tag can change the image it points to, so every user of the action would pull the new contents. Fix: pin the image by digest, e.g. `docker://41772ki/danger-swiftlint@sha256:<digest> # 6.3`.

Locations:

- `action.yml:10`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index c266e72..3adaec7 100644
--- a/action.yml
+++ b/action.yml
@@ -7,7 +7,7 @@ inputs:
     required: false
 runs:
   using: 'docker'
-  image: 'docker://41772ki/danger-swiftlint:6.3'
+  image: 'docker://41772ki/danger-swiftlint:6.3@sha256:cb813baec3083dc3eb56b7444d86fff2b3eea97751147a7ca7a578584e60e791'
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

Pinned runs.image in action.yml by digest. The docker:// scheme and the 6.3 tag stay inline: docker://41772ki/danger-swiftlint:6.3@sha256:9fa68211952dd8f74100121bb703cc8230b13fd60e5daf36666f710f0a671127. This is the same change the previous harden made, but the digest is different. The previous patch used sha256:cb813bae…; looking up the tag in the registry now returns sha256:9fa68211…. The 6.3 tag has probably been moved to a new image since then, or the two digests may refer to different kinds of entry for the same image (a multi-platform list versus one platform's manifest). I used the digest the registry returns now rather than reusing the old one.

