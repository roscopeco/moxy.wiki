Moxy is a fairly lightweight mock/spy framework for use in testing Java code. If the concept of mocks is completely new to you, go ahead and Google around a bit. The rest of this document assumes you're at least aware of mocking, and the whys and hows of using it. If you've used other mocking frameworks (e.g. Mockito) before, you'll be off and running in no time.

```java
@Test
public void testSomethingDependingOnEnormousService() {
  EnormousService mockService = mock(EnormousService.class);
  ServiceUser serviceUser = new ServiceUser(mockService);

  serviceUser.doStuffWithService();

  assertMock(() -> mockService.calledByServiceUser(any(), eq("doStuff")))
    .wasCalledOnce();
}
```

## How to get it

### Maven 

Moxy releases are available in Maven Central. You can pull Moxy in with the following dependency in your POM (See the [README](https://github.com/roscopeco/moxy/blob/master/README.md) for the latest available version to use:

```xml
<dependency>
	<groupId>com.roscopeco.moxy</groupId>
	<artifactId>moxy-core</artifactId>
	<version>0.94.0</version>
</dependency>
```

Development snapshots are sometimes made available in Maven via some extra configuration. See [this wiki page](https://github.com/roscopeco/moxy/wiki/Maven-Coordinates) for more information.

Note that, depending on where we are in the release cycle, it is possible for the latest snapshot to be _behind_ the current release. Check version numbers before using a snapshot.

### Gradle

Something like the following should have you set up:

```groovy
repositories {
    mavenCentral()
}

dependencies {
    testCompile 'com.roscopeco.moxy:moxy-core:0.94.0'
}
```

## How to use it

The documentation has been migrated from the (far too long) README into this wiki - use the table of contents on the right to navigate.

The Javadoc for the latest release can be found [here](https://roscopeco.github.io/moxy/overview-summary.html)

## _Another_ mock framework??

In using other frameworks, I found myself constantly looking for something
extra, or for a different API, or chasing down weird errors that would pop
up sometimes hundreds of lines later, in completely different tests 
(admittedly usually because I was using the framework incorrectly, although why
was often non-obvious, and differed from other, similar use-cases). 

I wanted to understand mocking from the inside out, to get to grips with
how and why the existing frameworks worked the way they do, and had the
limitations that they had. So, I decided to write my own simple mocking
framework to help me along. That way, I'd get a better understanding of
the issues, and also I'd end up with something that had an API that 
I personally wanted to use - win/win!

That simple framework grew a bit, and became Moxy. Do we need another 
framework? I don't know. There's a lot of good code already in the wild.
What Moxy does differently is that it _always_ tries to work the same way,
regardless of how your mock was created, or what you've done with it before.
The API for stubbing and verification aims for consistency, and will always fail
fast, and predictably, and wherever possible with a very descriptive error
message that will tell you exactly what went wrong, and suggest what you
might to to fix it.