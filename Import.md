##In your root build.gradle
```groovy
repositories {
    maven {
        url  "http://dl.bintray.com/florent37/maven"
    }
}
```

##In your wear module [![Download](https://api.bintray.com/packages/florent37/maven/DaVinci/images/download.svg)](https://bintray.com/florent37/maven/DaVinci/_latestVersion)
```groovy
compile ('com.github.florent37:davinci:1.0.2@aar'){
    transitive = true
}
```

##In your smartphone module  [![Download](https://api.bintray.com/packages/florent37/maven/DaVinciDaemon/images/download.svg)](https://bintray.com/florent37/maven/DaVinciDaemon/_latestVersion)
```groovy
compile ('com.github.florent37:davincidaemon:1.0.2@aar'){
     transitive = true
}
```