## Releases

If you're using [Maven](https://maven.apache.org/) (or any other build system that can use Maven's repositories) then getting Moxy is as simple as adding a few lines to your build file.

Add this to your POM:
 
```xml
<dependencies>
    <dependency>
        <groupId>com.roscopeco.moxy</groupId>
        <artifactId>moxy-core</artifactId>
        <version>0.92.1</version>
    </dependency>
</dependencies>
```

Or for Gradle:

```
dependencies {
    testCompile 'com.roscopeco.moxy:moxy-core:0.92.1'
}
```

To find the latest version or to use with other build systems see [this page](https://search.maven.org/#search%7Cgav%7C1%7Cg%3A%22com.roscopeco%22%20AND%20a%3A%22moxy%22)
to find the appropriate voodoo to add to your build script. 

## Snapshots

Whenever there are significant new features in develop that aren't released yet, we publish a snapshot to allow early-access to those features (and to get help with testing :wink:).

Add the following to your POM:

```xml
<repositories>
    <repository>
        <id>snapshots-repo</id>
        <url>https://oss.sonatype.org/content/repositories/snapshots</url>
        <releases><enabled>false</enabled></releases>
        <snapshots><enabled>true</enabled></snapshots>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>com.roscopeco.moxy</groupId>
        <artifactId>moxy-core</artifactId>
        <version>0.89.0-20180623.003844-1</version>
    </dependency>
</dependencies>
```

Snapshots can also be used with other build systems - consult your documentation for details of how to add the snapshot repository.

Naturally these snapshots will always build and pass the Moxy test suite, but they'll often contain new, experimental features which may only be lightly tested and are subject to change (and even removal) between releases.