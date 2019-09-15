In addition to stubbing your mocks or setting them up as spies, you can also have them execute arbitrary actions using the [thenDo()](https://roscopeco.github.io/moxy/com.roscopeco.moxy.core/com/roscopeco/moxy/api/MoxyStubber.html#thenDo(java.util.function.Consumer)) method which accepts a lambda (or anonymous class if they're more your thing), like so:

```java
Moxy.when(() -> mock.something("arg"))
    .thenDo(args -> System.out.println("mock.something called"))
    .thenDo(args -> customRecorder.record("something", args));
```

And of course you can still use stubbing/spying in the usual way:

```java
Moxy.when(() -> mock.something("arg"))
    .thenDo(args -> System.out.println("mock.something called"))
    .thenCallRealMethod();
```

There's one case where you'll want to be a bit careful when using actions, specifically when using them with matchers. For more details, check out the [JavaDoc](https://roscopeco.github.io/moxy/com.roscopeco.moxy.core/com/roscopeco/moxy/api/MoxyStubber.html#thenDo(java.util.function.Consumer)).
