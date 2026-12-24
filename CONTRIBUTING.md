# Releases and development

How the icons are generated, checked and published. To use them, see the [README](README.md).

## How releases happen

[`release.yml`](.github/workflows/release.yml) runs on Monday mornings (UTC)
and asks npm for Tabler's latest release. If that release is already tagged here,
the job ends after about ten seconds. If it isn't, the workflow does this:

1. Pins it in [`gradle.properties`](gradle.properties): `tabler.version`, and
   `tabler.integrity`, npm's checksum of the tarball. Puts the version in the
   README's install lines too. Commits both files and tags the commit
   `v<version>`, locally for now.
2. Runs the [visual check](#the-visual-check) on the icons Tabler added
   or redrew since the last release. If the code that draws the icons has changed
   since then, it checks every icon instead. If any icon doesn't look like
   Tabler's, the release stops here and nothing is pushed or published. The
   contact sheet is uploaded as the run's `visual-check` artifact.
3. Pushes the commit to `main` as `github-actions[bot]`, along with the tag.
4. Builds all six targets and publishes them to `maven.kontour.io`, an R2
   bucket served in public, refusing a version that is already there. They
   resolve as soon as the upload finishes.
5. Creates a GitHub release that lists the icons added, redrawn and removed.
   Removals are breaking, and they're flagged as such.

Unit tests run in [`ci.yml`](.github/workflows/ci.yml) when the code that
generates the icons changes, not on every Tabler release. The generator fails
the build on anything in Tabler's data it doesn't understand, so a format change
stops a release instead of shipping broken icons.

A week with nothing new costs one ten-second check. A release costs one build, and a set
Tabler left alone comes out of the Gradle build cache instead of being compiled
again. The visual check adds a minute or two when it only checks the new icons,
and six to eight minutes when the code changed and it checks all of them.

### Release by hand

Go to Actions → Release → Run workflow. Leave the version blank for the latest,
or enter one. Tick "dry run" to build without committing, tagging or uploading
anything.

### Release a generator fix

The icons stay the same, so the version gets a fourth number. Merge the fix, then push
a tag: `git tag v3.48.0.1 && git push origin v3.48.0.1`. The build refuses a tag that doesn't match `tabler.version`.

### If `main` is protected

The bot can't push its commit. Either let GitHub Actions bypass the rule, or give the checkout in `release.yml` a deploy key
that's allowed to push.

## Development

```sh
./gradlew :buildSrc:test                                        # the generator
./gradlew :tabler-icons-outline:generateTablerIcons             # outline/build/generated/tabler/kotlin
./gradlew :tabler-icons-outline:jvmTest :tabler-icons-filled:jvmTest   # every icon against Compose's parser
./gradlew publishToMavenLocal                                   # all six targets; needs an Android SDK
```

The generator is in [`buildSrc/src/main/kotlin/tabler/`](buildSrc/src/main/kotlin/tabler):

- `GenerateTablerIcons` downloads and verifies the npm tarball.
- `Icon` reads Tabler's normalised `tabler-nodes-<set>.json`.
- `PathData` parses SVG path data into `PathBuilder` calls.
- `IconFile` writes each file with KotlinPoet.

Nothing generated is committed. The icons are built from the pinned release
every time, into `build/`.

### The visual check

```sh
visual-check/run.sh              # every icon, about five minutes
visual-check/run.sh icons.txt    # only these: one `outline/bell` or `filled/star` per line
# needs Node with Playwright: npm i -g playwright && npx playwright install chromium
```

This draws each icon twice: Tabler's SVG in Chromium, and our `ImageVector` in
Compose Desktop. Then it compares the pixels.

An icon fails if more than 0.2% of its pixels are wrong. A pixel counts as wrong
when it's more than 25% off every pixel within one pixel of it in the other
drawing. That tolerance absorbs edges that two renderers place half a pixel
apart, but a spike or a missing cap is several pixels long, so it still counts.
The check also fails if a deliberately wrong drawing (a different icon, or a
thinner stroke) gets through.

It writes a score for every icon to `visual-check/build/report.tsv` and a
contact sheet to `visual-check/build/contact-sheet.png`.

Every release runs it, as described above. It doesn't run on ordinary pushes.
For a full check of a branch, go to Actions → CI → Run workflow and tick
"visual".

The check found a bug in Compose Multiplatform. On desktop, iOS and the web,
Compose's Skia renderer ignores `StrokeJoin.Round` and draws a miter join
instead, so the corners of 297 outline icons came out as spikes. Composables'
icons have the same problem. To work around it, each icon with a stroke
starts with one path that draws nothing and uses a miter join. After that, the
round joins reach Skia. `IconFile` explains how. Android's renderer doesn't have
the bug, and the extra path costs nothing there.
