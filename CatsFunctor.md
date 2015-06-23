#Functors in Cats
The `core` module in Cats contains a `functor` package with several different Functor typeclasses; since the core `Functor` typeclass extends `functor.Invariant`, we'll start by examining it, and then we'll look into the other variants.  The `cats.functor.Invariant` typeclass is parameterized on a single-argument type constructor (`F[_]`), and defines a single abstract method:

```scala
def imap[A,B](fa: F[A])(f: A => B)(g: B =>A): F[B]
```


###Additional Resources
* [Functors and Things Using Scala](http://tonymorris.github.io/blog/posts/functors-and-things-using-scala/index.html): Blog post by Tony Morris discussing various types of Functors (as well as Applicatives, Monads, etc).