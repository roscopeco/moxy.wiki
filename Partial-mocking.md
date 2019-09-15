### Note
> This section has largely been superseded by the [constructMock()](https://github.com/roscopeco/moxy/wiki/Creating-mocks#constructMock) family of methods
and the functionality provided by [thenCallRealMethod()](https://roscopeco.github.io/moxy/com.roscopeco.moxy.core/com/roscopeco/moxy/api/MoxyStubber.html#thenCallRealMethod()).
It may however remain useful in some more advanced scenarios, and so has been retained
in the documentation. 

In addition to the standard behaviour of mocking all public methods, Moxy also supports
_partial mocking_, where only _some_ of the methods in a given class are mocked, leaving
the rest with their original implementation.

Partial mocking is inherently trickier than straight-up complete mocking, mostly because
by default, **Moxy doesn't call constructors**. This means that, if the methods you don't
mock require any state that is set in a constructor, they're likely to fail miserably.

For this reason, the usual static [Moxy.mock(...)](https://roscopeco.github.io/moxy/com.roscopeco.moxy.core/com/roscopeco/moxy/Moxy.html#mock(java.lang.Class)) API doesn't support partial mocking -
you'll have to get a little deeper into the API and call a constructor yourself.
This is a deliberate design decision, to ensure that mocks remain type-safe and 
don't suddenly break if you decide later that you need to initialise something in
your constructor.

**Side note**
> Why doesn't Moxy call constructors? Because it can't intelligently choose which constructor
it should be calling, or what arguments it might pass in. These decisions are best left 
to you. Read on to find out how to do it once you've made your decision!

In order to make this work, you'll have to generate the mock `Class` rather than 
directly creating an instance out of thin-air as you've done before. Don't worry,
it's not that much more work:

Given that you have a constructor that looks like:

```java
public MyClass(String arg1, int arg2) { ... }
```

You simply need to generate the class, and then instantiate it with reflection.
The only thing to note is that the mock class will have an extra constructor 
argument, prepended to the normal constructor arguments, into which you'll 
pass the [MoxyEngine](https://roscopeco.github.io/moxy/com.roscopeco.moxy.core/com/roscopeco/moxy/api/MoxyEngine.html) that created the class. So the generated constructor
will look like:

```java
public MyClass(MoxyEngine engine, String arg1, int arg2) { ... }
```

If you're mocking a single method `myMethod`, the whole generation-and-instantiation
piece looks like:

```java
Class<? extends MyClass> mockClass = 
    Moxy.getMoxyEngine().getMockClass(MyClass.class,
        Collections.singleton(
            SimpleAbstractClass.class.getMethod("myMethod")));

MyClass mock = mockClass
    .getConstructor(MoxyEngine.class, String.class, int.class)
    .newInstance(Moxy.getMoxyEngine(), "Some string", 42);
```

**Side note**
> Much of this has been superseded by the [constructMock()](https://github.com/roscopeco/moxy/wiki/Creating-mocks#constructMock) family of
methods, so unless you have advanced requirements you should probably
use those instead of generating the class manually.

Those few extra lines might seem like a bit of a pain, but think of the extra work as a reminder that partial mocking is a little bit dangerous.

Alternatively, if you're looking to create a spy that needs a constructor call, you'd generally mock _all_ the methods, and then pass the resulting mock to the [Moxy.spy(Object)](https://roscopeco.github.io/moxy/com.roscopeco.moxy.core/com/roscopeco/moxy/Moxy.html#spy(T)) method. There is a convenient constant you can use to achieve that. The following example demonstrates a typical snippet used to generate a spy where a constructor call is needed:

```java
Class<? extends MyClass> mockClass = 
    Moxy.getMoxyEngine().getMockClass(MyClass.class, MoxyEngine.ALL_METHODS);

MyClass mock = mockClass
    .getConstructor(MoxyEngine.class, String.class, int.class)
    .newInstance(Moxy.getMoxyEngine(), "Some string", 42);

MyClass spy = Moxy.spy(mock);
```

**Side Note**
> This too has been superseded, and you can now use the [constructSpy()](https://roscopeco.github.io/moxy/com.roscopeco.moxy.core/com/roscopeco/moxy/Moxy.html#constructSpy(java.lang.Class,java.lang.Object...)) family of methods to achieve the same result, in 99% of cases, in one line of code.
