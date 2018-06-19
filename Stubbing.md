By default, Moxy will mock all public methods of the class, and make them
all return sensible defaults (think zeroes, nulls, falseys). If you want to
make a given method return something else, you would _stub_ it, 
using the one of the [thenReturn()](https://roscopeco.github.io/moxy/com/roscopeco/moxy/api/MoxyStubber.html#thenReturn-T-), [thenAnswer()](https://roscopeco.github.io/moxy/com/roscopeco/moxy/api/MoxyStubber.html#thenAnswer-com.roscopeco.moxy.api.AnswerProvider-) or [thenThrow()](https://roscopeco.github.io/moxy/com/roscopeco/moxy/api/MoxyStubber.html#thenThrow-java.lang.Throwable-) methods like so:

```java
// Given 'String AmazingButSlowDatabaseService.connect(String)'...
when(() -> mock.connectDatabase("mydatabase")).thenReturn("OK");
```

Now, whenever you call `connect` with `"mydatabase"` as the argument, it'll return "OK". That argument part is kind of important - if you call it with anything other than `"mydatabase"`, it'll still return `null`. 

If you need it to be more general than that, you'll want to use [matchers](https://github.com/roscopeco/moxy/wiki/Argument-matchers), which you can read about by clicking the link.

As well as giving it a pre-set value to return, you can also compute the return in a lambda, using `thenAnswer`:

```java
when(() -> mock.connectDatabase("theArg")).thenAnswer(args -> "Connected to " + args.get(0).toLowerCase);
```

which is a bit useless (and contrived) here, but can be really useful in certain situations, especially when used with matchers.

You can also stub it to throw an exception. Behold:

```java
when(() -> mock.connectDatabase("invalid")).thenThrow(new Exception());
```

The same applies regarding the arguments - here, it will only throw if it's called with `"invalid"` as the argument.

Of course, there's no reason you can't combine the two. You can stub the same method for different arguments as many times as you like, implementing a combination of (potentially different) returns and throws as you need.

**Side note**
> Incidentally, Moxy is smart enough to know if you're stubbing a void method,
in which case you won't have the option to [thenReturn()](https://roscopeco.github.io/moxy/com/roscopeco/moxy/api/MoxyStubber.html#thenReturn-T-) or
[thenAnswer()](https://roscopeco.github.io/moxy/com/roscopeco/moxy/api/MoxyStubber.html#thenAnswer-com.roscopeco.moxy.api.AnswerProvider-), because stubbing a return value for a void method would be, well, pointless.

Once you're done stubbing, you can go ahead and pass your mock to the class you're testing (or to whoever else needs it really). If you've stubbed appropriately, the clients will never know they're not talking to the real deal and you can test with impunity.

Instead of stubbing, you can turn your mock into a partial spy by having it call the real method, like so:

```java
when(() -> mock.connectDatabase("invalid")).thenCallRealMethod();
```

### Partial spies with `thenCallRealMethod()`

Instead of stubbing, you can turn your mock into a partial spy by having it call the real method, like so:

```java
when(() -> mock.connectDatabase("invalid")).thenCallRealMethod();
```

Obviously this only applies if your mock isn't based on an Interface and the real method isn't `abstract`. If either of those conditions are true, you'll receive a helpful exception when the would-be spy is called.

When using [thenCallRealMethod()](https://roscopeco.github.io/moxy/com/roscopeco/moxy/api/MoxyStubber.html#thenCallRealMethod--), you still get all the usual verificatio goodness that Moxy provides, so you can still use matchers, for example, or check how many times it was called and make sure it didn't throw exceptions.

**Note** that it's often required to call a constructor on the class when using 
[thenCallRealMethod()](https://roscopeco.github.io/moxy/com/roscopeco/moxy/api/MoxyStubber.html#thenCallRealMethod--)
as real implementations may rely on state initialised in a constructor.

For this reason, it's recommended to use the [Moxy.constructMock()](https://roscopeco.github.io/moxy/com/roscopeco/moxy/Moxy.html#constructMock-java.lang.Class-java.lang.Object...-) family of methods to create such mocks, which will allow you to call an appropriate constructor.
