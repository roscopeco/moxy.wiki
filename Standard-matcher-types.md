The following matcher types are supported out-of-the-box:

* [and(matcher1, matcher2, ..., matcherN)](https://roscopeco.github.io/moxy/com/roscopeco/moxy/matchers/Matchers.html#and-T...-) - Matches only if all nested matchers match.
* [any()](https://roscopeco.github.io/moxy/com/roscopeco/moxy/matchers/Matchers.html#any--) - Matches anything
* [any(Class)](https://roscopeco.github.io/moxy/com/roscopeco/moxy/matchers/Matchers.html#any-java.lang.Class-) - Matches any instance of the given class. Alias for [instanceOf(Class)](https://roscopeco.github.io/moxy/com/roscopeco/moxy/matchers/Matchers.html#instanceOf-java.lang.Class-).
* [anyOf(Object1, Object2, ..., ObjectN)](https://roscopeco.github.io/moxy/com/roscopeco/moxy/matchers/Matchers.html#anyOf-T...-) - Matches if the argument is in the list.
* [endsWith(String)](https://roscopeco.github.io/moxy/com/roscopeco/moxy/matchers/Matchers.html#endsWith-java.lang.String-) - Matches if the `String` argument ends with the given string. **&#x2731;**
* [eq(Object)](https://roscopeco.github.io/moxy/com/roscopeco/moxy/matchers/Matchers.html#eq-T-) - Matches if the argument `.equals()` the given object. Supports null.
* [gt(Object)](https://roscopeco.github.io/moxy/com/roscopeco/moxy/matchers/Matchers.html#gt-T-) - Matches if the `Comparable` argument is greater-than the given object.
* [instanceOf(Class)](https://roscopeco.github.io/moxy/com/roscopeco/moxy/matchers/Matchers.html#instanceOf-java.lang.Class-) - Matches if the argument is an `instanceof` the specified class.<br>For convenience, this is also aliased as [any(Class)](https://roscopeco.github.io/moxy/com/roscopeco/moxy/matchers/Matchers.html#any-java.lang.Class-).
* [lt(Object)](https://roscopeco.github.io/moxy/com/roscopeco/moxy/matchers/Matchers.html#gt-T-) - Matches if the `Comparable` argument is less-than the given object.
* [neq(Object)](https://roscopeco.github.io/moxy/com/roscopeco/moxy/matchers/Matchers.html#neq-T-) - Matches if the argument doesn't `.equals()` the given object. Supports null.
* [not(matcher)](https://roscopeco.github.io/moxy/com/roscopeco/moxy/matchers/Matchers.html#not-T-) - Negates the given matcher. Note the difference between this and [neq()](https://roscopeco.github.io/moxy/com/roscopeco/moxy/matchers/Matchers.html#neq-T-).
* [or(matcher1, matcher2, ..., matcherN)](https://roscopeco.github.io/moxy/com/roscopeco/moxy/matchers/Matchers.html#or-T...-) - Matches if any of the nested matchers match.
* [regexMatch(String)](https://roscopeco.github.io/moxy/com/roscopeco/moxy/matchers/Matchers.html#regexMatch-java.lang.String-) - Matches if the String argument matches the supplied regular expression. **&#x2731;**
* [startsWith(String)](https://roscopeco.github.io/moxy/com/roscopeco/moxy/matchers/Matchers.html#startsWith-java.lang.String-) - Matches if the `String` argument starts with the given string. **&#x2731;**

 **&#x2731;** _These matchers have no primitive equivalent._
 
There are more matcher types planned, so take a look at the [Matchers](https://roscopeco.github.io/moxy/com/roscopeco/moxy/matchers/Matchers.html) class documentation for up-to-the minute matcher type support. It's also a good place to find full details for all the matchers.
