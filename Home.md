# Welcome to the UltimateColorLibrary wiki!

## Installation

The latest version is `0.0.8-alpha-SNAPSHOT`

<details>
<summary> Gradle Groovy </summary>

```groovy
repositories {
    maven {
        url = "https://s01.oss.sonatype.org/content/repositories/snapshots/"
    }
}

dependencies {
    implementation("app.moreo:ultimate-color-library-core:CURRENT_VERSION")
}
```
</details>

<details>
<summary> Gradle Kotlin</summary>

```kotlin
repositories {
    maven("https://s01.oss.sonatype.org/content/repositories/snapshots/")
}

dependencies {
    implementation("app.moreo:ultimate-color-library:CURRENT_VERSION")
}
```
</details>