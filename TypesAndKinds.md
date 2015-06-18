# Types, Type Constructors, and Higher-Kinded Types

## Scala's Type System
Scala's type system is powerful, expressive, and [vast](http://ktoso.github.io/scala-types-of-types/).  We aren't going to discuss every type of type, but we will go over a few kinds of types, including the difference between types and kinds.

### (Proper) Types and Scala's Unified Type System
Those of us coming from a Java background are generally only used to making a distinction between 2 kinds of types:  [primitive types](https://docs.oracle.com/javase/specs/jls/se7/html/jls-4.html#jls-4.2) and [reference types](https://docs.oracle.com/javase/specs/jls/se7/html/jls-4.html#jls-4.3).  [Autoboxing](http://docs.oracle.com/javase/8/docs/technotes/guides/language/autoboxing.html) (introduced in Java 1.5) eliminated the need for explicitly casting/converting between primitive types (like `int`) and their corresponding ('wrapper') reference types (e.g, `java.lang.Integer`), but there is still an underlying bifurcation of Java's type system-- there is no 'top type' which unifies this split in the type system between primitive and reference types.

Scala, though, does have a [unified type system](http://ktoso.github.io/scala-types-of-types/#unified-type-system-any-anyref-anyval)-- there is still a distinction made between value and reference types, but the "top" class, `Any`, provides a root between these two branches in the type hierarchy.  We can see this unification in the following diagram (from [Scala's Types of Types](http://ktoso.github.io/scala-types-of-types/)):

![Scala's Unified Type System](http://ktoso.github.io/scala-types-of-types/assets/img/scala-types.png)


---
**Proper Types**:  Most of the types you are used to dealing with in Scala-- e.g, `String`, `Int`, `Double`, `(Int, Int)`, `List[Int]`, `Map[String -> Int]`, including functions:  `(Int) => String`, `(List[Int], Int) => List[Int]`-- are all known as _proper types_.  Proper types are generally "any type that can applied to an expression in our programming language." (Michael Pilquist)  Another way to think about proper types is that they are any type that doesn't require a type parameter (e.g, `String`), or a parameterized type to which a proper type has been applied (e.g, `List[Int]`).

**Type Constructors**: But what kind of type is `List` itself?  Unlike Java, Scala does not have raw types (i.e, in Java, a List without a type parameter would evaluate to a `List<Object>`, making it a proper type).  In Scala (and similar functional language, like Haskell), we refer to these types-- types that require a type parameter in order to "construct" a proper type, as _first-order-kinded types_, or _type constructors_.  For example, `List[_]` is not a type, but a type constructor.  When a type is supplied to the List, it can be seen as "creating" a new type; e.g:  `List[String]` is a proper type, as is `List[Int]`.

**Higher Kinded Types**: Now we're getting to some of the most advanced (and powerful) features of the Scala types system.  Higher Kinded Types provide the ability to generalize across type constructors.  Most of the types we will be dealing with as we delve into functional programming patterns and structures in Scala will be higher kinded types.  They provide a higher level of abstraction that what you are probably normally used to, and allow ad hoc polymorphic behavior _without_ the need to be a part of some existing type hierarchy.  We'll look at some examples of Higher Kinded Types shortly, but first, the following diagram (from [Scala - Types of a Higher Kind](http://blogs.atlassian.com/2013/09/scala-types-of-a-higher-kind/)) provides a useful distinction between proper types, type constructors (first-order kinds), and higher-order kinds:

![Types and Kinds in Scala](http://i.stack.imgur.com/K0dwL.jpg)

---
**Functor**:  In a moment we'll see how the Scala REPL can be used to obtain the kind of any type (using the `:k -v` or `:kind -v` commands), but first let's look at a simple higher order type.  A `Functor` is a type that takes a type constructor and provides the ability to `map` over that type constructor.  Let's take a look as some code:

```scala
    trait Functor[F[_]] {
      def map[A, B](fa: F[A])(f: A => B): F[B]
    }
```
At it's simplest form, that's it.  A Functor takes any type constructor, such as `List` or `Option` (we'll refer to this as the 'context' of the kind), and adds the ability to `map` over the value contained within the context.  In order to use Functor, we need to specify some instances for particular types, which we can do in `Functor`s companion object:

```scala
    object Functor {
      implicit val listFunctor: Functor[List] = new Functor[List] {
        def map[A, B](fa: List[A])(f: A => B): List[B] = fa.map(f)
      }

      implicit val optionFunctor: Functor[Option] = new Functor[Option] {
        def map[A, B](fa: Option[A])(f: A => B): Option[B] = fa.map(f)
      }
    }
```

It's pretty easy with `Option` and `List`, since both already define a type method.  It gets more challenging, though, when dealing with types that don't already have a defined map, and types that take more than one type paramter (such as Function1[A, B], or A => B).  In the code examples, we'll take a look as how we can create a Functor for Function1 by partially applying one of the types and using type lambdas (made _much_ simpler to read and use by the [Kind Projector compiler plugin](https://github.com/non/kind-projector)). 

---

**Kinds in the REPL**: The scala REPL (since version 2.10, I believe) has the ability to tell you the exact _kind_ of any type.  See the screenshot below for examples of proper types, type constructors, and higher order kinds (in this case, Functor).

![REPL Kinds](https://cloud.githubusercontent.com/assets/229063/7087856/3f4325c4-df55-11e4-8d29-2bc403e2b83c.png)

---
**More fun with Functor**: `Functor` is one of the simplest type classes we'll be dealing with-- all it has is a `map` method (and 2 laws which it is subject to, which we'll examine in a moment).  However, we can define some additional methods for `Functor` using only `map`:

```scala
    def lift[A, B](f: A => B): F[A] => F[B] =
      fa => map(fa)(f)

    def as[A, B](fa: F[A], b: => B): F[B] =
      map(fa)(_ => b)

    def void[A](fa: F[A]): F[Unit] =
      as(fa, ())
```

With `Functor`, we get these methods for "free"-- they can be completely implemented using the behavior specified by `Functor` in a law-abiding manner, and so apply to all `Functors` over all type constructors.  We have mentioned several times, though, that higher ordered kinds, such as `Functor` are subject to algebraic laws:  if any attempt is made to instantiate a `Functor` over a type for which these laws cannot hold, it is, by definition, **not** a `Functor`.  `Functor` has only 2 laws we need to worry about:  Functor Identity and Functor Composition.  Let's see if we can implement these laws solely in terms of `map`.  First, we need to alter our definition of Functor, and add a `compose` method:

```scala
    // we'll use the Simulacrum @typeclass annotation to eliminate some boilerplate code that
    // comes with every type class; we'll see this in use later
    import simulacrum._

    @typeclass trait Functor { self => // we need to add this self type alias to use in our compose impl

      def compose[G[_]](implicit G : Functor[G]): Functor[Lambda[X => F[G[X]]]] =
        new Functor[Lambda[X => F[G[X]]]] {
          def map[A, B](fga: F[G[A]])(f: A => B): F[G[B]] =
            self.map(fga)(ga => G.map(ga)(a => (fa)))
        }
    }
```

Now that we have a `compose` method, we can write laws to make sure any `Functor` instance upholds the identity and composition laws:

```scala
    trait FunctorLaws[F[_]] {
      implicit def F: Functor[F]
      def identity[A](fa: F[A]) = F.map(fa)(a => a) == fa
      def composition[A, B, C](fa: F[A])(f: A => B)(g: B => C) =
        F.map(F.map(fa)(f))(g) == F.map(fa)(f andThen g)

    // companion object for easy instantiation of FunctorLaws...
    object FunctorLaws {
      def apply[F[_]](implicit F0: Functor[F]): FunctorLaws[F] = new FunctorLaws {
        def F = F0
      }
    }
```

---

At this point, you've essentially written your first type class-- the well known `Functor` type class, which provides the base for other well known and extremely useful type classes such as `Applicative` and `Monad`.  The code in **nous** varies slightly from the examples here (and is itself based on the code examples found in Michael Pilquist's "Functional Structures in Scala" video series), but hopefully this will help to provide an example of the different types of types supported by Scala.  As we go forward, we'll examine the particular use cases where the various type classes can be used to provide strong, type-safe, law-abiding implementations of common functional tasks (e.g, using `Applicative` for validation, or various types of `Monad`s which impose a well-defined sequence upon their operations.  We'll examine these cases in more depth as we go forward, but for now, the important thing is to recognize the difference between proper types, type constructors, and higher-kinded types, and to realize that various derived methods and laws can be written solely in terms of the behavior specified by the specific type class.  The syntax may look a bit odd at first, but the more you work with it, the more it will make sense.  **Nous** contains some example scripts (`src/test/scala/scripts`) that are essentially just REPL sessions that demonstrate some basic functionality of working with type classes.  You can either copy-and-paste various lines from the scripts into your REPL session, or you can execute the entire script by opening a Scala REPL within SBT (`console`), and then using the `load` command:

    [~/workspaces/proto/nous]
    tperrigo-> sbt
    [info] Set current project to nous (in build file:/home/tperrigo/workspaces/proto/nous/)
    > clean
    [success] Total time: 0 s, completed Apr 10, 2015 8:49:29 AM
    > compile
    [info] Compiling 14 Scala sources to ~/workspaces/nous/target/scala2.11/classes...
    [success] Total time: 8 s, completed Apr 10, 2015 8:49:40 AM
    > console
    [info] Starting scala interpreter...
    Welcome to Scala version 2.11.6 (Java HotSpot(TM) 64-Bit Server VM, Java 1.7.0_76).
    Type in expressions to have them evaluated.
    Type :help for more information.
    scala> :load src/test/scala/scripts/ApplicativeExamples.scalas

---

A note on type lambdas and the syntax simplification provided by the [Kind Projector](https://github.com/non/kind-projector) compiler plugin:  In the `compose` method above, we took advantage of some syntax that is not part of the Scala language, but is provided by the kind projector compiler plugin (in this case, the `Lambda` syntax).  One of the trickiest (and many would say ugliest) parts of Scala is dealing with type projections (or type lambdas):  anonymous, partially applied types (I've heard type lambdas referenced as a means of "currying the type system", though I can't remember the source of this very apt analogy).  Without kind projector, working with type projections can get very ugly, very fast.  For example, here's how we can implement a `Functor` for `Function1` (which is a type constructor that takes 2 arguments, so we need to partially apply it in order to provide `Functor` with a type constructor of 1 type parameter) using the syntax provided by kind projector:

```scala
    object Functor {
      // listFunctor, optionFunctor, etc

      implicit def function1Functor[X]: Functor[X => ?] = new Functor[X => ?] {
        def[A, B](fa: X => A)(f: A => B): X => B = fa andThen f
```

Scala has no `?` syntax that can be used in this case (to designate an unapplied type parameter); this is a syntactic nicety provided by kind projector.  Let's see what the definition would look like without kind projector:

```scala
    implicit def function1Functor[X]() = new Functor[({ type λ[α] = Function1[X, α] })#λ]
```

A bit harder to read, isn't it?  Basically, what's going on here is that the Function1 type (which takes 2 type parameters) is partially applied with X.  The syntax: `({type λ[α] Function1[X, α})#λ]` should be broken down a bit to make it more understandable: The first part, `({type ...`, is telling Scala that what follows is a _type alias_.  More specifically, the `{` indicates that we're going to define the type we wish to alias _structurally_ (i.e, it is a _structural type_).  The name of the type alias generally isn't important, but is usually `λ` or `l` (for lambda), and any remaining type parameters are either lower-case greek characters (`α` = "alpha", etc), or simply lower case characters (`a`).  The import thing to understand is that we are defining the _shape_ that a type constructor parameter must apply to in order to be used to create a `Function1` functor.  In this case, we're saying that the type parameter to the implicit def (`X`) is used as the first (input) parameter to the `Function1` trait; the output parameter we are leaving unspecified in the type lambda.  The last part: `})#λ]` is the _type projection_, allowing us to reference the type member of the structural type.

This quickly gets quite esoteric, especially when dealing with higher arities of type parameters and different levels of partial application.  This is where kind projector comes in.  In many cases, it will allow you to avoid type lambdas altogether.  As we saw above, we can define the `Function1 Functor` simply as `Functor[A => ?]`.  Things got a little more complicated in our `compose` definition, because we were dealing with type constructors parameterized on another type constructor...In this case, we can use kind projector's (much simpler) `Lambda` syntax.  At this point, it is not necessary to understand exactly how kind projector works; what's important is that is provides syntax for type projections that is much easier to read and to understand.


### Additional References
* [Functional Structures in Scala](https://www.youtube.com/playlist?list=PLFrwDVdSrYE6dy14XCmUtRAJuhCxuzJp0)
* [Scala's Types of Types](http://ktoso.github.io/scala-types-of-types/)
* [Twitter's Scala School](https://twitter.github.io/scala_school/)
* [Learning Scalaz -- Kinds and some type-foo](http://eed3si9n.com/learning-scalaz/Kinds.html)
* [Scala in Action](http://www.manning.com/raychaudhuri/)
* [Scala in Depth](http://www.manning.com/suereth/)
* [Stackoverflow - What is a higher kinded type in Scala?](http://stackoverflow.com/questions/6246719/what-is-a-higher-kinded-type-in-scala)