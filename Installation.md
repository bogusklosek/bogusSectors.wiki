## Gradle

The api is published through [JitPack](https://jitpack.io/#bogusklosek/bogusSectors). There are no release tags yet, so use `master-SNAPSHOT` or a commit hash. Pin a tag once there is one.

```kotlin
repositories {
    maven("https://repo.papermc.io/repository/maven-public/")
    maven("https://jitpack.io")
}

dependencies {
    compileOnly("io.papermc.paper:paper-api:26.3.build.273-stable")
    compileOnly("com.github.bogusklosek.bogusSectors:api:master-SNAPSHOT")
}
```

Keep it `compileOnly` and don't shade it. The Sectors plugin already loads these classes. A second copy in your jar is a different `Sectors` class as far as the server is concerned, and `Sectors.get()` won't find the service.

## plugin.yml

```yaml
depend: [Sectors]
```

With a `paper-plugin.yml` the dependency also has to join the classpath:

```yaml
dependencies:
  server:
    Sectors:
      load: BEFORE
      required: true
      join-classpath: true
```

## Getting the service

```java
@Override
public void onEnable() {
    Sectors sectors = Sectors.get();
}
```

`Sectors.get()` throws `IllegalStateException` when the Sectors plugin isn't enabled, so call it in `onEnable` or later. Register your player data, arrival actions and channels there too, on every sector your plugin runs on.

Unless a method says otherwise, call it on the server thread.
