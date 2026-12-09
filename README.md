# kexuejin Maven Repository

Public static Maven repository hosted via GitHub Pages for `io.github.kexuejin:*` Kotlin Multiplatform libraries (`luciola`, `hearth`, etc.).

No authentication token is required. Official milestone releases are also synced to Maven Central under the same coordinates; add this repository after `mavenCentral()` and scope it to `io.github.kexuejin`.

## Gradle (Kotlin DSL)

```kotlin
repositories {
    mavenCentral()
    maven("https://kexuejin.github.io/maven-repo") {
        content {
            includeGroup("io.github.kexuejin")
        }
    }
}
```
