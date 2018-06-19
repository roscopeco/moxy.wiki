So you passed in your mocks, and you appear to have gotten away with it -
nothing went bang and your code _seems_ to have done what it should. 
But how can you be sure it called the methods you expected it to on 
the service? The short (and in fact only) answer is, you _verify_, like so:

```java
assertMock(() -> mock.connectDatabase("mydatabase")).wasCalledOnce();
```

I'm sure you get the gist - this uses the [assertMock()](https://roscopeco.github.io/moxy/com/roscopeco/moxy/Moxy.html#assertMock-com.roscopeco.moxy.api.InvocationRunnable-) method to assert that the given method was called,
with the given arguments, once. There are a variety of other assertions 
you can make. Here are just a few:

```java
assertMock(() -> /* mock method call... */).wasCalledTwice();              // twice
assertMock(() -> /* mock method call... */).wasCalled(5);                  // 5 times
assertMock(() -> /* mock method call... */).wasCalledAtLeast(2);           // >= twice
```

And you can chain them:

```java
assertMock(() -> /* mock method call... */)
		.wasCalledAtLeast(2)                                       // >= twice
		.wasCalledAtMost(5)                                        // and <= 5
```

For a full list of the available asserts, take a look at the
[MoxyVerifier](https://roscopeco.github.io/moxy/com/roscopeco/moxy/api/MoxyVerifier.html) class.
 