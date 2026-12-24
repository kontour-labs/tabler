# Tabler icons for Compose

Every [Tabler icon](https://tabler.io/icons), outline and filled, as a Compose `ImageVector`. They work in Compose
Multiplatform projects for Android, iOS, desktop and the web, and in Android apps that use Jetpack Compose.

```kotlin
import io.kontour.icons.tabler.Tabler
import io.kontour.icons.tabler.outline.Bell

Icon(Tabler.Outline.Bell, contentDescription = "Notifications")
```

Your app only includes the icons it uses, if its release build removes unused code. iOS and web builds do this by
default. On Android, turn on R8.

## Install

You need Compose 1.12.1 or newer. On Android, set `minSdk` to at least 29.

The icons come from Kontour's Maven repository. It's public, so you don't need a token.

```kotlin
// settings.gradle.kts
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        exclusiveContent {
            forRepository { maven("https://maven.kontour.io") }
            filter { includeGroup("io.kontour") }
        }
    }
}
```

In a multiplatform project, add the icons to `commonMain`. In an Android app, add the same lines to `dependencies`.

```kotlin
// build.gradle.kts
kotlin {
    sourceSets {
        commonMain.dependencies {
            implementation("io.kontour:tabler-icons-outline:3.57.0")
            // Only if you use filled icons.
            implementation("io.kontour:tabler-icons-filled:3.57.0")
        }
    }
}
```

Every icon has an outline version, and about a quarter of them also have a filled one.

## Names

An icon's name is Tabler's, without the hyphens and with each word capitalised. `arrow-big-up` is
`Tabler.Outline.ArrowBigUp`, and `a-b-2` is `Tabler.Outline.AB2`. You can search the icons at
[tabler.io/icons](https://tabler.io/icons).

A name that starts with a digit has an underscore in front, because a Kotlin name can't start with a digit. `12-hours` is
`Tabler.Outline._12Hours`.

A filled icon has the same name in another package. If a file uses both versions, rename one as you import it:

```kotlin
import io.kontour.icons.tabler.filled.Star as FilledStar
import io.kontour.icons.tabler.outline.Star
```

## Versions

The version is Tabler's own, so 3.57.0 has the icons of Tabler 3.57.0. A fourth number, as in 3.51.0.1, is the same
icons with a fix from us. We check for a new Tabler release every Monday.

Tabler sometimes renames or removes an icon. The [release notes](https://github.com/kontour-labs/tabler/releases) list
the icons that were added, redrawn and removed.

## Move from compose-icons

If your app uses the Tabler icons from Composables'
[compose-icons](https://github.com/composablehorizons/compose-icons), only the dependencies and the imports change:

1. Replace `com.composables:icons-tabler-outline-cmp` with `io.kontour:tabler-icons-outline`, and
   `com.composables:icons-tabler-filled-cmp` with `io.kontour:tabler-icons-filled`.
2. Replace `com.composables.icons.tabler` with `io.kontour.icons.tabler` in your imports.

If an import doesn't compile, Tabler has renamed or removed that icon.

## Contributing

[`CONTRIBUTING.md`](CONTRIBUTING.md) explains how the icons are generated, checked and released.

## Licence

[MIT](LICENSE). The icons are by [Paweł Kuna](https://tabler.io), who makes Tabler. Kontour Labs generates the Compose
version.
