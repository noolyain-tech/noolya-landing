# Noolya landing page

Author: [Uday Damerla](https://github.com/udaydamerla)

Standalone early-access landing page and three-phase business vision. No dependencies, build step or signup form.

Open index.html locally. GitHub Pages serves main from the repository root:
https://noolyain-tech.github.io/noolya-landing/

Custom domain: https://noolya.in. Pages serves the main branch from the repository root.

The web app link opens https://noolya-testing.onrender.com. The Android link points to the release asset noolya-android-early-access.apk under tag android-early-access-1.2.1 in this public repository. Publish that asset before deploying the page. Keep APKs in GitHub Releases; GitHub blocks individual Git files larger than 100 MiB, and binaries grow repository history on every update.

When updating Android, upload the verified APK and SHA256SUMS to a new release, then update the download URL and version in index.html. Preserve the app signing identity so existing installations can update. The early-access app uses the test backend.
