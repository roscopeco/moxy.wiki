For convenience, the [Moxy](https://roscopeco.github.io/moxy/com.roscopeco.moxy.core/com/roscopeco/moxy/Moxy.html)
class provides a number of [spy(...)](https://roscopeco.github.io/moxy/com.roscopeco.moxy.core/com/roscopeco/moxy/Moxy.html#spy(java.lang.Class))  and [constructSpy(...)](https://roscopeco.github.io/moxy/com.roscopeco.moxy.core/com/roscopeco/moxy/Moxy.html#constructSpy(java.lang.Class,java.lang.Object...)) methods that can be used to generate spies from classes or existing mocks (creating spies backed by existing real objects is on the roadmap for the next release).

```java
SecretPlans undergroundLair = spy(SecretPlans.class);
```

When spying it's generally recommended that the [constructSpy(...)](https://roscopeco.github.io/moxy/com.roscopeco.moxy.core/com/roscopeco/moxy/Moxy.html#constructSpy(java.lang.Class,java.lang.Object...)) family of methods are used, since these allow an appropriate constructor to be called on the spy, initialising any state that may be required by the real method implementations.

```java
SecretPlans undergroundLair = constructSpy(SecretPlans.class, Clearance.TOP_SECRET, Features.LASER_SHARKS, 10);
```

If you're sure the class you're spying doesn't initialise any such state, you can of course call the _spy()_ methods, which do not call any constructor. This may also be useful where the spied class performs heavyweight initialisation in 
its constructor, and you can initialise state in some other way (e.g. setter methods).

Under the hood, spies are just mocks with all methods set to use [thenCallRealMethod()](https://roscopeco.github.io/moxy/com.roscopeco.moxy.core/com/roscopeco/moxy/api/MoxyStubber.html#thenCallRealMethod()),
so you still have access to all the usual stubbing and verification supported by mocks, and still use exactly the same API.
