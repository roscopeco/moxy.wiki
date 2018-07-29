> **Side note** Mocking of static methods, constructors, finals and so on are widely considered bad practice. Moxy, however, is non-opinionated, and so provides the tools to do whatever you want. The onus is on you to make sure you're doing the right thing, if that's something you care about.

As well as the standard mocking supported by the `Moxy.mock(...)` family of methods, Moxy also supports an altogether different style of mocking, in the form of _Class mocks_. 

When using class mocks, instead of mocking individual instances, the entire class is mocked. This means that when a class is mocked, all instances of that class (both pre-existing and future) become mocks.

Class mocking has the following key benefits when compared to 'standard' (what Moxy calls _classic_) mocks:

- Final classes and methods are mocked.
- Static methods are mocked.
- Constructors are mocked.

When using class mocks, the only difference is in how the mocks are created - the API for [[stubbing|Stubbing]] and [[verifying|Verifying]] remains the same (though there are a couple of limitations, which we'll come to later).

> **Note** There's one fairly serious caveat to class mocking, which you should know up-front: Out of the box, you can't class-mock _any_ of the Java runtime, including (but not limited to) `java.util`, `java.lang`, etc. This is due to class-loading issues, and isn't really a limitation of Moxy. In fact, if you need to class-mock those classes, you'll just need to ensure Moxy gets added to the boot classpath of the JVM. How this is done varies by JVM vendor and version, but if you check out the vendor documentation you should be able to make it work. 

## Mocking a class

To start working with class mocks, you need to call the `Moxy.mockClasses(...)` method, for example:

```java
Moxy.mockClasses(SystemUnderTest.class);
```

After this call, all instances of `SystemUnderTest` will be mocks. You can go ahead and create one:

```java
SystemUnderTest sut = new SystemUnderTest();
```

Behind the scenes, Moxy has done all the work necessary to make your new instance a mock. You can verify this by, for example, asserting on the constructor:

```java
Moxy.assertMock(() -> new SystemUnderTest()).wasCalledOnce();
```

You'll find that your new instance behaves like any other mock, and all of its methods return standard Moxy defaults (nulls, zeroes, etc). You can go ahead and [[stub|Stubbing]] and [[verify|Verifying]] as with any other mock.

## Stubbing/verifying static methods

This works in exactly the same way as for any other method. Observe:

```java
Moxy.mockClasses(SystemUnderTest.class);

Moxy.when(() -> SystemUnderTest.someStaticMethod()).thenReturn("Sneaky!");

String sneaky = SystemUnderTest.someStaticMethod();

Moxy.assertMock(() -> SystemUnderTest.someStaticMethod()).wasCalledOnce();
assertThat(SystemUnderTest.someStaticMethod()).isEqualTo("Sneaky!");
```

All types of stubbing are supported for statics.

## Stubbing/verifying constructors

This is where some of those limitations mentioned earlier come in to play. For constructors, you can't supply a return value for the method. This is because, under the covers, all constructors in the JVM have a `void` return type. It's also not possible to use `thenCallRealMethod()` with constructors, because Moxy does in fact already do that - in order to ensure the instances created with `new` are valid, it has to run the constructor (for example, to make sure an appropriate superclass constructor was called). So mock constructors actually add to the original constructor, rather than replacing it.

That just leaves us with `thenThrow` and `thenDo`, both of which can be applied to constructors, like so:

```java
Moxy.when(() -> new SystemUnderTest())
    .thenDo(args -> doSomethingAmazingWith(args))
    .thenThrow(new RuntimeException("Oops!"));
```

In terms of verifying, you can use any verifiers you use with any other method. Just do:

```java
Moxy.assertMock(() -> new SystemUnderTest()).wasCalledTwice();
```

for example.

## Cleaning up

Once you're done with a class mock, it's a good idea to put things back as they were. You can achieve this with the `Moxy.resetClassMocks(...)` call:

```java
Moxy.resetClassMocks(SystemUnderTest.class)
```

After that call, all mocked classes will be returned to their original state, and all will be right with the world. If you've mocked several classes and don't feel like listing them all, you can reset all mocked classes with:

```java
Moxy.resetAllClassMocks();
```

If you're using the JUnit 5 extension, all class mocks will be reset at the end of each test. You can use that like:

```java
@ExtendWith(MoxyResetBeforeEach.class)
public class TestSystemUnderTest {
  @Test
  public void someTest() {
    // ... some tests
  }
}
```

## What about pre-existing instances?

You're probably thinking that, if class mocking converts _all_ instances of a given class into mocks, what about the ones that existed prior to the mock call? If the class you're mocking is used elsewhere in the system, it's likely that other code outside your tests has instances of it, and that's going to stop working if those instances suddenly start returning nulls or zeroes, right?

For this reason, instances that existed prior to the `Moxy.mockClasses` call will be converted automatically into spies, and will by default pass all calls to their corresponding real methods. They'll still record invocations normally, and can still be stubbed and verified (assuming you can get hold of the instance, of course), but to other code, by default, they'll continue to behave exactly like they did before they were mocked.

This feature uses some pretty low-level (and hence nasty) code under the covers, and it may not always work - cases where a class in your inheritance hierarchy has native methods (keeping their state in native code) _may_ fail in interesting ways. If that happens, I'd really like to know about it, so please do file a bug if you come across anything like that.

> **Side note** This currently _doesn't_ apply to static methods, which _will_ suddenly start returning default values. If that turns out to be an issue, then the plan is to make all statics be spies by default, too. 