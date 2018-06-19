Moxy is a fairly lightweight mock/spy framework for use in testing 
Java code. Its purpose is to allow lightweight mock implementations of 
interfaces and classes to be easily created and used within tests, 
allowing the class under test's dependencies to be fulfilled without
spinning up servers, talking to databases, and all that other stuff
that slows things down and gets in the way.

```java
@Test
public void testSomethingDependingOnEnormousService() {
  EnormousService service = mock(EnormousService.class);
  ServiceUser serviceUser = new ServiceUser(mock);

  serviceUser.doStuffWithService();

  assertMock(() -> mock.calledByServiceUser(any(), eq("doStuff")))
    .wasCalledOnce();
}
```

If the concept of mocks is completely new to you, go ahead and Google
around a bit. There's a wealth of information (as well as other mock
frameworks) out there. The rest of this document assumes you're at
least aware of mocking, and the whys and hows of using it.

## Wiki contents


## _Another_ mock framework??

In using other frameworks, I found myself constantly looking for something
extra, or for a different API, or chasing down weird errors that would pop
up sometimes hundreds of lines later, in completely different tests 
(admittedly usually because I was using the framework incorrectly). 

I wanted to understand mocking from the inside out, to get to grips with
how and why the existing frameworks worked the way they do, and had the
limitations that they had. So, I decided to write my own simple mocking
framework to help me along. That way, I'd get a better understanding of
the issues, and also I'd end up with something that had an API that 
I personally wanted to use - win/win!

That simple framework grew a bit, and became Moxy. Do we need another 
framework? I don't know. There's a lot of good code already in the wild. 
But because this scratched my itch, there's a chance it might scratch 
yours too, so I decided to release it under the [MIT license](https://github.com/roscopeco/moxy/blob/master/LICENSE).