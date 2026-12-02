# mpvRx CI Updates

This is the official CI update feed for the sideload editions of [mpvRx](https://github.com/Riteshp2001/mpvRx). The [latest CI build](https://github.com/Riteshp2001/mpvRx-updates/releases/latest) contains signed Standard, FongMi, and No Vulkan APKs and their SHA-256 checksums. For production use, choose a [stable release](https://github.com/Riteshp2001/mpvRx/releases/latest) instead. Google Play updates are not distributed here.

In mpvRx, enable **Settings → About → Updates → Beta Update** to follow this feed. Tap **Download** in the update notification to download the signed APK and start installation. Android may still ask for approval. CI builds may contain regressions. A rollback is an older source commit rebuilt with a higher Android version code; it is not the original, lower-code APK. Back up your settings before changing versions.

## Publishing

After a successful `master` CI build in mpvRx, the source workflow verifies and stages the signed APKs in a temporary prerelease, then pushes a `delivery.json` record to this repository using its dedicated deploy key. This repository verifies the SHA-256 checksums and publishes all seven APKs together. The source workflow removes the temporary transfer after publication. No Android signing key is stored here.

Maintainers can dispatch **CI/CD Build** on `master` in mpvRx with `rollback_sha` set to the full SHA of a compatible earlier commit. The resulting build must be installed manually. A failed transfer can be retried by dispatching **Publish mpvRx CI build** here while its temporary release is still available.

The GitHub Actions templates used here follow GitHub's [workflow event documentation](https://docs.github.com/actions/reference/workflows-and-actions/events-that-trigger-workflows#push) and [GitHub CLI release publishing](https://cli.github.com/manual/gh_release_create).
