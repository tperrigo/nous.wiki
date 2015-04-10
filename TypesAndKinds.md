# Types, Type Constructors, and Higher-Kinded Types

## Scala's Type System
Scala's type system is powerful, expressive, and [vast](http://ktoso.github.io/scala-types-of-types/).  We aren't going to discuss every type of type, but we will go over a few kinds of types, including the difference between types and kinds.

### (Proper) Types and Scala's Unified Type System
Those of us coming from a Java background are generally only used to making a distinction between 2 kinds of types:  [primitive types](https://docs.oracle.com/javase/specs/jls/se7/html/jls-4.html#jls-4.2) and [reference types](https://docs.oracle.com/javase/specs/jls/se7/html/jls-4.html#jls-4.3).  [Autoboxing](http://docs.oracle.com/javase/8/docs/technotes/guides/language/autoboxing.html) (introduced in Java 1.5) eliminated the need for explicitly casting/converting between primitive types (like `int`) and their corresponding ('wrapper') reference types (e.g, `java.lang.Integer`), but there is still an underlying bifurcation of Java's type system-- there is no 'top type' which unifies this split in the type system between primitive and reference types.

Scala, though, does have a [unified type system](http://ktoso.github.io/scala-types-of-types/#unified-type-system-any-anyref-anyval)-- there is still a distinction made between value and reference types, but the "top" class, `Any`, provides a root between these two branches in the type hierarchy.  We can see this unification in the following diagram (from [Scala's Types of Types](http://ktoso.github.io/scala-types-of-types/)):

![Scala's Unified Type System](http://ktoso.github.io/scala-types-of-types/assets/img/scala-types.png)


---
**Proper Types**:  Most of the types you are used to dealing with in Scala-- e.g, `String`, `Int`, `Double`, `(Int, Int)`, `List[Int]`, `Map[String -> Int]`, including functions:  `(Int) => String`, `(List[Int], Int) => List[Int]`-- are all known as _proper types_.  Proper types are generally "any type that can applied to an expression in our programming language." (Michael Pilquist)  Another way to think about proper types is that they are any type that doesn't require a type parameter (e.g, `String`), or a parameterized type to which a proper type has been applied (e.g, `List[Int]`).

**Type Constructors**: But what kind of type is `List` itself?  Unlike Java, Scala does not have raw types (i.e, in Java, a List without a type parameter would evaluate to a `List<Object>`, making it a proper type).  In Scala, we refer to these types-- types that require a type parameter in order to "construct" a proper type.  For example, `List[_]` is not a type, but a type constructor.  When a type is supplied to the List, it can be seen as "creating" a new type; e.g:  `List[String]` is a proper type, as is `List[Int]`.

**Higher Kinded Types**: Now we're getting to some of the most advanced (and powerful) features of the Scala types system.  Higher Kinded Types provide the ability to generalize across type constructors.  Most of the types we will be dealing with as we delve into functional programming patterns and structures in Scala will be higher kinded types.  They provide a higher level of abstraction that what you are probably normally used to, and allow ad hoc polymorphic behavior _without_ the need to be a part of some existing type hierarchy.  We'll look at some examples of Higher Kinded Types shortly, but first, the following diagram (from [Scala - Types of a Higher Kind](http://blogs.atlassian.com/2013/09/scala-types-of-a-higher-kind/)) provides a useful distinction between proper types, type constructors (first-order kinds), and higher-order kinds:

![Types and Kinds in Scala](http://i.stack.imgur.com/K0dwL.jpg)

---
**Functor**:  In a moment we'll see how the Scala REPL can be used to obtain the kind of any type (using the `:k -v` or `:kind -v` commands), but first let's look at a simple higher order type.  A `Functor` is a type that takes a type constructor and provides the ability to `map` over that type constructor.  Let's take a look as some code:

    trait Functor[F[_]] {
      def map[A, B](fa: F[A])(f: A => B): F[B]
    }

At it's simplest form, that's it.  A Functor takes any type constructor, such as `List` or `Option` (we'll refer to this as the 'context' of the kind), and adds the ability to `map` over the value contained within the context.  In order to use Functor, we need to specify some instances for particular types, which we can do in `Functor`s companion object:

    object Functor {
      implicit val listFunctor: Functor[List] = new Functor[List] {
        def map[A, B](fa: List[A])(f: A => B): List[B] = fa.map(f)
      }

      implicit val optionFunctor: Functor[Option] = new Functor[Option] {
        def map[A, B](fa: Option[A])(f: A => B): Option[B] = fa.map(f)
      }
    }


It's pretty easy with `Option` and `List`, since both already define a type method.  It gets more challenging, though, when dealing with types that don't already have a defined map, and types that take more than one type paramter (such as Function1[A, B], or A => B).  In the code examples, we'll take a look as how we can create a Functor for Function1 by partially applying one of the types and using type lambdas (made _much_ simpler to read and use by the [Kind Projector compiler plugin](https://github.com/non/kind-projector). 

---

**Kinds in the REPL**: The scala REPL (since version 2.10, I believe) has the ability to tell you the exact _kind_ of any type.  See the screenshot below for examples of proper types, type constructors, and higher order kinds (in this case, Functor).

![REPL Kinds](https://cloud.githubusercontent.com/assets/229063/7087856/3f4325c4-df55-11e4-8d29-2bc403e2b83c.png)
 
---
### Additional References
* [Functional Structures in Scala](https://www.youtube.com/playlist?list=PLFrwDVdSrYE6dy14XCmUtRAJuhCxuzJp0)
* [Scala's Types of Types](http://ktoso.github.io/scala-types-of-types/)
* [Type Classes as Objects and Implicits](http://ropas.snu.ac.kr/~bruno/papers/TypeClasses.pdf)
* [Generics of a Higher Kind](http://adriaanm.github.io/files/higher.pdf)
* [Twitter's Scala School](https://twitter.github.io/scala_school/)
* [Learning Scalaz -- Kinds and some type-foo](http://eed3si9n.com/learning-scalaz/Kinds.html)
* [Scala in Action](http://www.manning.com/raychaudhuri/)
* [Scala in Depth](http://www.manning.com/suereth/)
* [Stackoverflow - What is a higher kinded type in Scala?](http://stackoverflow.com/questions/6246719/what-is-a-higher-kinded-type-in-scala)