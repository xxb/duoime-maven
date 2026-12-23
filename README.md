# DuoIME Maven Repository

Public static Maven repository hosting verified `dev.duoime` SDK artifacts published from `xxb/DuoIME`.

```kotlin
repositories {
    maven {
        url = uri("https://xxb.github.io/duoime-maven")
        content {
            includeGroup("dev.duoime")
        }
    }
}
```
