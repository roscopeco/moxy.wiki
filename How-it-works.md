Moxy has two basic modes of operation, _Classic Mocking_, and _Class Mocking_. We'll look at them separately.

## Classic Mocking
 
In a nutshell, classic mocking works by dynamically generating subclasses of your classes and 
interfaces at runtime (this means it can't handle `final` classes, static methods, and the like). 
This generation is done with the excellent ASM library, and you can see the code that does most
of the work in the `generatePreamble` and `generateReturn` methods of the [AbstractMoxyMockMethodVisitor](https://github.com/roscopeco/moxy/blob/develop/core/src/main/java/com/roscopeco/moxy/impl/asm/visitors/AbstractMoxyMockMethodVisitor.java) class in the (default) ASM engine implementation. 

These subclasses override all your public methods, and use some internal magic to 
get them to record their arguments, their throws and returns, and some other information,
and then return or throw whatever they've been asked to return or throw.

Other parts of the library then pick up these recorded invocations, and massage them
a bit, put them into lists, sort them, lose them, find them again, and that kind of
thing, ready for the stubbers and verifiers to come along and either tell the mock
what it should do when its called, or ask it what its been up to.

More dark magic and questionable code then take over to turn all these internal things
into friendly external things that are suitable for human consumption.

If you're interested, you take a look around the [com.roscopeco.moxy.impl.asm](https://github.com/roscopeco/moxy/tree/develop/core/src/main/java/com/roscopeco/moxy/impl/asm) package (start with [com.roscopeco.moxy.impl.asm.ASMMoxyEngine](https://github.com/roscopeco/moxy/blob/develop/core/src/main/java/com/roscopeco/moxy/impl/asm/ASMMoxyEngine.java)) to see what's going
on. Internally, the top-level `Moxy` class forwards all its calls to this engine
which then fires off whatever it needs to to get the job done.

You can also see the decompiled bytecode for your mocks in a sort-of user-friendly
format by passing a `PrintStream` to the mock method, e.g.:

```java
MyClass mock = mock(MyClass.class, System.out);
```

will dump the generated class to System.out just prior to defining it in the `ClassLoader`.
