Creating mocks is easy, and should be familar if you've used other popular mock frameworks. The standard idiom is firstly, static import the appropriate methods:

```java
import static com.roscopeco.moxy.Moxy.*;
import static com.roscopeco.moxy.matchers.Matchers.*;
```

The first line gives you the basic mock functionality, while the second gives you access to _argument matchers_, which are so cool they get [their own section later on](https://github.com/roscopeco/moxy/wiki/Argument-matchers). 

With this, you can create mocks. Let's imagine for a moment that you have an interface `AmazingButSlowDatabaseService` that the class you're testing uses to talk to a database. You'd simply mock it like so:

```java
AmazingButSlowDatabaseService mock = mock(AmazingButSlowDatabaseService.class);
```

**Side note**
> In this case, we said it was an interface, but it could just as easily be a class (abstract or concrete) - the API is exactly the same regardless.

It's important to note that Moxy mocks are complete mocks - not only do they mock out all method behaviour, they also do not call any superclass constructor. 

This is generally a good thing, however there are caveats if you're planning to utilise [thenCallRealMethod()](https://roscopeco.github.io/moxy/com.roscopeco.moxy.core/com/roscopeco/moxy/api/MoxyStubber.html#thenCallRealMethod()) or convert your mocks into spies, see the next paragraph, as well as [the section on spies](https://github.com/roscopeco/moxy/wiki/Creating-spies).

## `constructMock`
For those times when you want to call a constructor on your mock, Moxy provides the [constructMock()](https://roscopeco.github.io/moxy/com.roscopeco.moxy.core/com/roscopeco/moxy/Moxy.html#constructSpy(java.lang.Class,java.lang.Object...)) family of methods, which will select a best-fit constructor based on the arguments you supply:

```java
NeedsConstruction mock = constructMock(AmazingButSlowDatabaseService.class, "something", 2);
```

[constructMock()](https://roscopeco.github.io/moxy/com.roscopeco.moxy.core/com/roscopeco/moxy/Moxy.html#constructSpy(java.lang.Class,java.lang.Object...)) (and the associated [constructSpy()](https://roscopeco.github.io/moxy/com.roscopeco.moxy.core/com/roscopeco/moxy/Moxy.html#constructSpy(java.lang.Class,java.lang.Object...)) family) all support primitive arguments using standard Java auto boxing/unboxing.
