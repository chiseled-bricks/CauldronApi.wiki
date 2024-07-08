Add the following to your `build.gradle`:

```groovy
repositories {
    maven { url 'https://jitpack.io' }
}

dependencies {
    modImplementation "com.github.AdaptorMC:CauldronApi:${project.cauldronapi_version}"
}
```
In your `gradle.properties`, set:
```groovy
cauldronapi_version = [version] // without [ ] 'bracket' cauldronapi_version = 0.1.1

```
Version : [![](https://jitpack.io/v/AdaptorMC/CauldronApi.svg)](https://jitpack.io/#AdaptorMC/CauldronApi)

Replace [version] with the appropriate version of CauldronApi you want to use.

