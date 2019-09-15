You can implement your own matchers in one of two ways:

* For simple matchers, the [custom()](https://roscopeco.github.io/moxy/com.roscopeco.moxy.core/com/roscopeco/moxy/matchers/Matchers.html#custom(com.roscopeco.moxy.api.MoxyMatcher)) matcher accepts a lambda or method reference which receives the actual argument and is expected to return a boolean indicating whether it matches or not. E.g:

```java
assertMock(() -> mock.method(custom((arg) -> arg instanceof String))).wasCalled();
```

* For more complicated matchers, you can create your own implementation of 
[MoxyMatcher](https://roscopeco.github.io/moxy/com.roscopeco.moxy.core/com/roscopeco/moxy/api/MoxyMatcher.html)
and pass that to the [custom()](https://roscopeco.github.io/moxy/com.roscopeco.moxy.core/com/roscopeco/moxy/matchers/Matchers.html#custom(com.roscopeco.moxy.api.MoxyMatcher)) method instead of a lambda. You will need to do this, for example, if your matcher has more complex requirements and needs to manipulate the matcher stack. E.g.

```java
class MyMatcher<T> implements MoxyMatcher<T> {
  @Override
  public boolean matches(T arg) {
    // ... convoluted logic ... 
  }
  
  @Override
  public void addToStack(Deque<MoxyMatcher<?>> stack) {
    // ... more convoluted logic ... 
  }
}
  
// ... Later ... 
  
assertMock(() -> mock.method(custom(new MyMatcher<String>()))).wasCalled();
```

Note that a `default` implementation of [addToStack()](https://roscopeco.github.io/moxy/com.roscopeco.moxy.core/com/roscopeco/moxy/api/MoxyMatcher.html#addToStack(java.util.Deque))
is provided by the interface, so if you're implementing the interface because your 
matcher is too long for a readable lambda then you don't _have_ to implement it, as 
long as your matcher only needs to be pushed to the stack (like 90% of all matchers do).

**Side note**
> The _matcher stack_? Yup, this is an advanced topic. See the documentation on the [MoxyMatcher](https://roscopeco.github.io/moxy/com.roscopeco.moxy.core/com/roscopeco/moxy/api/MoxyMatcher.html) class for more details.

As a final note on matchers, and custom matchers in particular, if you find you're using
a particular custom matcher a lot and feel that others may benefit from it too, please
do suggest it for inclusion into the core Moxy distribution. GitHub pull requests are the 
preferred format for such suggestions, but if you don't have time for that feel free to submit
a bug/feature request instead.
