When the time comes that matching methods based on simple immediate arguments just isn't enough, you'll want to take a look at _argument matchers_. 

Simply put, matchers are used in [when()](https://roscopeco.github.io/moxy/com.roscopeco.moxy.core/com/roscopeco/moxy/Moxy.html#when(com.roscopeco.moxy.api.InvocationSupplier)), [assertMock()](https://roscopeco.github.io/moxy/com.roscopeco.moxy.core/com/roscopeco/moxy/Moxy.html#assertMock(com.roscopeco.moxy.api.InvocationRunnable)) and [assertMocks()](https://roscopeco.github.io/moxy/com.roscopeco.moxy.core/com/roscopeco/moxy/Moxy.html#assertMocks(com.roscopeco.moxy.api.InvocationRunnable))calls to
allow you to specify variable arguments based on some condition. 

For example, say you want your `connectDatabase` method to _always_ return `"OK"`, regardless of the string that's passed to it. Moxy has your back:

```java
when(() -> mock.connectDatabase(any())).thenReturn("OK");
```

That [any()](https://roscopeco.github.io/moxy/com.roscopeco.moxy.core/com/roscopeco/moxy/matchers/Matchers.html#any()) right there is a special argument that signals to Moxy that
it shouldn't care what argument is passed - it should just always return 
`"OK"`. [any()](https://roscopeco.github.io/moxy/com.roscopeco.moxy.core/com/roscopeco/moxy/matchers/Matchers.html#any()) is probably the simplest _argument matcher_ Moxy has, and also one that you'll probably use quite a lot.

Argument matchers work using some dark magic under the hood, and that means there are a couple of caveats to using them:

* For a given invocation, once you pass one argument a matcher, you **must** pass the rest with matchers too (see below).
* You **must not** use any of the argument matchers outside of a [when()](https://roscopeco.github.io/moxy/com.roscopeco.moxy.core/com/roscopeco/moxy/Moxy.html#when(com.roscopeco.moxy.api.InvocationSupplier)), [assertMock()](https://roscopeco.github.io/moxy/com.roscopeco.moxy.core/com/roscopeco/moxy/Moxy.html#assertMock(com.roscopeco.moxy.api.InvocationRunnable)) or [assertMocks()](https://roscopeco.github.io/moxy/com.roscopeco.moxy.core/com/roscopeco/moxy/Moxy.html#assertMocks(com.roscopeco.moxy.api.InvocationRunnable)) call. Although there really isn't any reason you'd want to anyway.

If you fail to heed these warnings, you'll be rewarded for your efforts with an [InconsistentMatchersException](https://roscopeco.github.io/moxy/com.roscopeco.moxy.core/com/roscopeco/moxy/matchers/InconsistentMatchersException.html) or [MatcherUsageError](https://roscopeco.github.io/moxy/com.roscopeco.moxy.core/com/roscopeco/moxy/matchers/MatcherUsageError.html) (or even, occasionally, [PossibleMatcherUsageError](https://roscopeco.github.io/moxy/com.roscopeco.moxy.core/com/roscopeco/moxy/matchers/PossibleMatcherUsageError.html), which means it appears you _may_ have ignored the warnings, but it could also be that something else went wrong).

## Passing all arguments as matchers

So you've used a matcher for one of the arguments to a method, let's call it 
`mock.hasThreeArguments(String, String, String)`, but you want to pass
the rest of the arguments as exact arguments. How do you do that with matchers?
Once again, we've got you covered:

```java
when(() -> mock.hasThreeArguments(any(), eq("exact"), eq("arguments")))
```

[eq()](https://roscopeco.github.io/moxy/com.roscopeco.moxy.core/com/roscopeco/moxy/matchers/Matchers.html#eq(T)) is another matcher that's custom designed for this very purpose. Using 
it, you can pass exact arguments as matchers.

## Matcher-based assertions

Matchers work exactly the same way in [assertMock()](https://roscopeco.github.io/moxy/com.roscopeco.moxy.core/com/roscopeco/moxy/Moxy.html#assertMock(com.roscopeco.moxy.api.InvocationRunnable)) as they do in [when()](https://roscopeco.github.io/moxy/com.roscopeco.moxy.core/com/roscopeco/moxy/Moxy.html#when(com.roscopeco.moxy.api.InvocationSupplier)), except instead of stubbing a return or throws value, they match invocations to be asserted against. So:

```java
assertMock(() -> mock.method(any())).wasCalledOnce();
```

is simply saying "Assert that mock.method was called once, with any arguments". Simples!

## Primitive matchers

Ahh, good old primitives. They've not overcomplicated the matcher API at all...

Most of the matchers provided by Moxy support primitive arguments as well as reference types.
However, it's important that you make sure you use the appropriate primitive variants
of the matcher methods when creating your matchers. So, e.g. for an `int`, you'd use
[anyInt()](https://roscopeco.github.io/moxy/com.roscopeco.moxy.core/com/roscopeco/moxy/matchers/Matchers.html#anyInt()) rather than plain [any()](https://roscopeco.github.io/moxy/com.roscopeco.moxy.core/com/roscopeco/moxy/matchers/Matchers.html#any()). 

Sadly, due to the ~~stupid~~ way Java generics and autoboxing are implemented, the
compiler won't catch you if you forget this rule, and get you'll get an exception
at runtime with a helpful error message telling you that it appears you may have forgotten
to use a primitive matcher (this is where the aforementioned [PossibleMatcherUsageError](https://roscopeco.github.io/moxy/com.roscopeco.moxy.core/com/roscopeco/moxy/matchers/PossibleMatcherUsageError.html) usually pops up).

So if you do get that exception, and you're using matchers, check carefully
that you're using primitive matchers as appropriate. A common vector for getting this 
wrong seems to be when using primitive _and_ (e.g. [andInt()](https://roscopeco.github.io/moxy/com.roscopeco.moxy.core/com/roscopeco/moxy/matchers/Matchers.html#andInt(java.lang.Integer...))) and _or_ (e.g. [orInt()](https://roscopeco.github.io/moxy/com.roscopeco.moxy.core/com/roscopeco/moxy/matchers/Matchers.html#orInt(java.lang.Integer...))) matchers - the matchers that are being and'ed and or'ed _also_ need to be primitive. So, e.g., instead of:

```java
mock.method(andLong(gt(5), lt(10)))
```

you want:

```java
mock.method(andLong(gtLong(5), ltLong(10)))
```

The proper suffixes for the primitive variants of the matcher methods are:

* `Byte` - byte
* `Char` - char
* `Short` - short
* `Int` - int
* `Long` - long
* `Float` - float
* `Double` - double
* `Bool` - boolean
