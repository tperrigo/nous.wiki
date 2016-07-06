# Typeclasses

**Note:** This is a work in progress, and is pretty much changing daily at this point.  If you find any mistakes or have any suggestions for improvement, please open an issue.  The purpose of this wiki is just as much to help _me_ come to understand these concepts as it is to help others, so I would be appreciative for any comments or constructive criticism.

## Definition
A Typeclass (or 'type class'; I tend to alternate between the two) is (according to [Learn You A Haskell](http://learnyouahaskell.com/types-and-typeclasses#typeclasses-101)) "sort of an interface that defines some behavior".  In this way, they are similar to Java's [interfaces](https://docs.oracle.com/javase/tutorial/java/IandI/createinterface.html) and Scala's [traits](http://www.scala-lang.org/old/node/126) (though, until the recent addition of [default methods](https://docs.oracle.com/javase/tutorial/java/IandI/defaultmethods.html) in Java, interface methods could only be abstract).  I think typeclasses are best described as ["open-world interfaces"](http://typeclassopedia.bitbucket.org/).  In his 2015 Scala Days San Francisco presentation ["The swiss army knife of generic programming-- shapeless's TypeClass type class in action](https://www.parleys.com/tutorial/swiss-army-knife-generic-programming-shapeless-typeclass-type-class-action), [Miles Sabin](https://github.com/milessabin) refers to typeclasses (in Scala) as "a trait indexed by" a type-- a trait which "has an indexing type parameter for which the type class is to be instantiated".  Wikipedia defines a type class as a "type system construct that supports ad hoc polymorphism".  The key concept of each of these various definitions is that typeclasses allow an "open" or "ad hoc" way to extend the behavior of a type-- a way to augment the functionality of a type without forcing it into a pre-defined or pre-existing type hierarchy, and in such a way that the _implementation_ of the functionality "added" to a type can be modified without changing the without changing either the type or the typeclass ("retroactive extension").  Additionally, many (though not all) typeclasses are have an associated set of laws that they must uphold, making it easier to reason about algorithms written in terms of typeclasses.  Typeclasses form a higher level of abstraction than we are often used to dealing with in languages like Java and Scala, and there is a learning curve involved in order to understand just what this additional abstraction provides us, but the benefits gained by putting in this effort are tremendous.

## Example
Just as a picture can say a thousand words, when dealing with concepts such as typeclasses for the first time, a few lines of code can often convey more than pages of abstract definitions.  Typeclasses in Scala are generally declared as traits with one or more type parameters (i.e, as type constructors or higher-order types).  Let's take a look at a very simple typeclass for determining whether 2 instances of the same type are equal.  At the outset this may not sound very useful (especially since languages such as Scala and Java already have various ways for equality testing), but let's start by simply seeing how we could implement this in Scala:

```scala
trait Equal[A] {
    def equal(x: A, y: A): Boolean
    def notEqual(x: A, y: A): Boolean = !equal(x, y)
}
```

`Equal` is a typeclass that can be _instantiated_ for any (proper) type A.  It defines a single abstract method (`equal(x: A, y: A): Boolean`) that must be implemented by any instance of the typeclass for a given type.  It also has the _derived_ method, `notEqual`, which is implemented in terms of the abstract `equal` method...This is a pattern you will see repeatedly with typeclasses (using a small set of abstract methods, typclasses can often provide many useful, fully implemented derived methods written solely in terms of these abstract methods.  

Since Scala already has both the `==` operator and `equals` method for determining _value_ equality (as well as the `eq` method for determining _reference_ equality), you're probably wondering why we need yet another way to check for equality.  To understand why having a typeclass for equality checking might be useful, (and to help illustrate the power of typeclasses in general), we'll start with a short examination of the power of _type signatures_. In functional programming, and especially when working with typeclasses, type signatures are extremely important and can convey and extraordinary amount of information.  In Java, since every reference type extends `Object`, we _know_ that it has certain methods, such as `equals`, `hashCode`, and `toString`.  Similarly in Scala-- the `Any` type, which is the root of Scala's _unified type system_, specifies the same methods (as well as "operators", such as `==` and `##`, which are just methods that alias `hashCode` and `equals`, respectively).  There are a couple of important points we should examine here-- one that applies in general, and one which is essentially a rule for working with typeclasses.  First, let's look at the full definition of the `equals` method as declared in `Any`:

```scala
def equals(arg0: Any): Boolean
```
So according to the type signature, we can compare _any_ 2 objects in Scala, whether they are of the same type or not.  Although there are times when this 'wider' form of equality testing is useful or even necessary, often we _only_ want to determine if two objects of the _same type_ are equal; in this case, we'd like to use the type system to _prohibit_ attempts to test 2 objects of different types for equality.  We can achieve this type-safe equality checking with the `Equals` typeclass (and even provide context-specific `Equals` instances-- by providing implicit instances for a given data type at different scopes, which we'll look at shortly).

The second important point mentioned earlier is that within a typeclass, we do not want to make _any_ assumptions about the type parameter(s) to a typeclass-- we should adopt the point-of-view that we do not know _anything_ about the type(s) required by a typeclass except what is _explicitly defined_ in the type signature; this includes invoking methods on instances of the type parameter that (due to Scala's type hierarchy) are defined for all types.  I'm not sure how rigorously this practice is adhered to; I know I have seen typeclasses that use `==` (for example) within the implementation of typeclass methods.  But the point remains-- when implementing the methods of a typeclass, we should not assume anything about their type parameter(s) other than what is explicitly captured in the type signature of the method (or the typeclass trait itself).  So the practice we should adopt is to use the type system to ensure that the type signatures of functions and methods are as explicit as possible about the behavior required of their type parameters-- for example, if a parameterized structure (typeclass, method, function, etc) requires the ability to test whether 2 instances of a type parameter are equal, we can define it in such a way that an instance of the `Equal` typeclass must be available for the type parameter.  E.g:

```scala
// using context bounds...
trait MyTypeclass[A : Equals] { ... }

// using an implicit Equal parameter to methods requiring equality testing...
trait MyTypeclass[A] {
  def foo(a: A, b: A)(implicit E: Equal[A]) { ... }
}
```

Either way, we are using the type system both to enforce that the behavior a structure requires of its type parameters to provide is available (without making any assumptions about the types), as well as to explicitly communicate to clients these requirements and expectations (cf, a method that relies upon 'default' methods such as `equals`, `eq`, or `==` has no way to signal to the caller that in order to function, a reliable equality test is required).

### Creating instances of a Typeclass

We can provide an instance of the `Equal` typeclass (in this case, for integers) using the following idiom:

```scala
implicit val intEquals = new Equal[Int] {
  def equal(x: Int, y: Int): Boolean = x == y
}
```

That's it-- the `notEqual` method is implemented in terms of `equal`, so we get it for "free" (we don't have to implement it).  At this point, though, I bet you are beginning to suspect that a _lot_ of instances of the `Equal` typeclass will be implemented in exactly this manner (e.g, with the exception of the type parameter, any time we want our equality comparison to provide the same behavior as `==`, the code will be exactly the same).  Let's take a look at how [Structures](https://github.com/mpilquist/Structures) handles this issue.  First, we'll start by creating a companion object for `Equal`, with a couple of helper methods we can use for creating instances of the `Equal` typeclass that are implemented for value or reference equality:

```scala
object Equal {
  def natural[A]: Equal[A] = new Equal[A] {
    def equal(x: A, y: A) = x == y

  def instance[A](f: (A, A) => Boolean: Equal[A] = new Equal[A] {
    def equal(x: A, y: A) = f(x, y)
  }
}
```

By providing generic implementations of the `equal` method of the `Equal` typeclass, we can simply use these implementations for various instances of `Equal` where we want either 'natural' or 'instance' equality testing.  This eliminates having to duplicate the same code to provide an implementation of the `Equal` typeclass's `equal` method, but we still do not yet have actual `Equal` instances for any proper types.  Structures has a pretty elegant solution for this with its `structures.std.anyvals` trait and object:

```scala
package structures
package std

trait anyvals {
  // additional declarations for other typeclass instances removed for brevity
  implicit val byteEqual: Equal[Byte] = Equal.natural
  implicit val shortEqual: Equal[Byte] = Equal.natural
  implicit val intEqual: Equal[Byte] = Equal.natural
  implicit val longEqual: Equal[Byte] = Equal.natural
  implicit val stringEqual: Equal[Byte] = Equal.natural
}

object anyvals extends anyvals
```

This way, to bring these instances into scope, you can just `import structures.std._`.  Structures uses this same idiom to provide instances for other types and typeclasses as well (e.g, the `structures.std` package contains a `list` trait/object, which provides an implementation for `Equal[List]` as well as `Monoid[List]`, etc).  I find this to be a pretty elegant solution to providing instances of typeclasses for 'common' types, so this is likely a practice I will adopt for my own code.  Since these implicitly defined instances can be overriden at more specific scopes, you can always provide alternate implementations for `Equal` and other type classes whenever necessary.

### Typeclasses and Implicits

So far we've seen that a typeclass defines a set of behavior (methods) that every _instance_ of that typeclass provides.  Intuitively, I tend think of type classes as classes (sets) of types, where membership is defined not through inheritance (which would destroy the 'open world' nature of typeclasses), but by whether a typeclass _instance_ exists for a given type.  The fact that we defined the various `Equal` instances as `implicit` is how, in Scala, typeclasses (and the functions and methods that are defined in terms of them) become such powerful constructs.  We can see this by taking a look at how we could use our `Equal` typeclass:

```scala
// using implicit parameters:
def same[A](x: A, y: A)(implicit E: Equal[A]) = E.equal(x, y)

// using context bounds:
def same[A : Equal](x: A, y: A) = implicitly[Equal[A]]).equal(x, y)
```

Both approaches rely upon having an implicit instance of the `Equal` typeclass in scope for whatever (proper) type `A` we want to work with; if we don't, we'll get a compile error.

Typeclasses allow us to define instances _outside_ of the types themselves-- in the above example, `Int` doesn't know anything at all about the `Equal` typeclass.  The Scala [Typeclassopedia](http://typeclassopedia.bitbucket.org/) refers to this as the "open world assumption".

## Typeclass Laws

In addition to defining behavior (methods), typeclasses (especially those which model concepts from [category theory](https://hseeberger.wordpress.com/2010/11/25/introduction-to-category-theory-in-scala/) often (though not always) have an associated set of laws which they must uphold.  These laws are just as much a part of the definition of a typeclass as the code which implements the typeclass for a specific programming language or library.  E.g, A `Functor` which does not obey the identity law _is not a Functor_.  

For our Equal typeclass, we'll uphold the same laws that are defined for the `equals` method of [Any](http://www.scala-lang.org/api/current/index.html#scala.Any):
* Reflexive: for any instance x of type A, `Equal[A].equal(x, x)` should return `true`.
* Symmetric: for any instances x and y of type A, `Equal[A].equal(x, y)` should return `true` if and only if `Equal[A].equal(y, x)` returns true.
* Transitive: for any instances x, y, and z of type A, if `Equal[A].equal(x, y)` returns `true` and `Equal[A].equal(y, z)` returns `true`, then `Equal[A].equal(x, z)` must return `true`.

Structures uses a combination of [ScalaCheck](https://www.scalacheck.org/) and the [Typelevel Discipline](https://github.com/typelevel/discipline) project to ensure (as far as possible) that the typeclasses it defines uphold their corresponding laws for a set of common instances of each typeclass.

We could pimp out our `Equal` typeclass and make it easier to work with by (for example) adding some operators to alias the `equal` and `notEqual` method, but before we go further writing our typeclasses from scratch (or more properly, implementing them based on [Michael Pilquist's](https://github.com/mpilquist) [Functional Structures in Scala](https://www.youtube.com/playlist?list=PLFrwDVdSrYE6dy14XCmUtRAJuhCxuzJp0) videos), let's take a look at the [Simalcrum](https://github.com/mpilquist/simulacrum) library and see how it can be used to simplify the creation and use of typeclasses and eliminate a lot of the associated boilerplate code.

## Benefits of Typeclasses
The following list (with some minor modifications and additions) is from Rob Norris' (tpolecat) response to the Reddit question "[What makes Typeclasses better than Traits](https://www.reddit.com/r/scala/comments/3bh5g8/what_makes_type_classes_better_than_traits/csm46yt)":

* Typeclasses can very easily represent notions that are quite difficult to represent in the presence of subtyping, such as equality and ordering.  Exercise: create a small class/trait hierarchy and try to implement `.equals` on each class/trait in such a way that the operation over arbitrary instances from the hierarchy is properly reflexive, symmetric, and transitive.
* Typeclasses allow you to provide evidence that a type outside of your "control" conforms with some behavior.  Someone else's type can be a member of _your_ typeclass.
* You cannot express "this method takes/returns a value of the same type as the method receiver" in terms of subtyping, but this (very useful) constraint is straightforward using typeclasses.  This is the [f-bounded types](http://tpolecat.github.io/2015/04/29/f-bounds.html) problem.  [Cf the Java Collections hierarchy, where many interface-defined methods are not compatible with all collection types, causing certain implementations to have to throw exceptions if those methods are called; Typeclasses are extrinsic and "optional"-- you do not need to implement a typeclass instance unless you need to perform the operations that the typeclass defines, as opposed to subtyping, where you are forced to implement operations that you may never use.]
* All operations defined on a trait require an instance; there is always a `this` argument.  So you cannot define, for example, a `fromString(s: String): Foo` method on trait `Foo` in such a way that you can call it without an instance of `Foo`.  In Scala this manifests as people desperately trying to abstract over companion objects.  But it is straightforward with a typeclass, as illustrated by the zero element in this [monoid example](http://tpolecat.github.io/2013/10/12/typeclass.html).
* Typeclasses can be defined inductively; for example, if you have a `JsonCodec[Woozle]` you can get a `JsonCodec[List[Woozle]]` for free.

As Reddit user "pipocaQuemada" (in the same thread) adds, typeclasses also provide a means of specifying conditionally available behavior; ie, methods that can only be called if there is evidence that a type parameter has a specific typeclass instance (otherwise, trying to call them will result in a _compile time_ error).  For example:

```scala
trait List[A] {
...
  // use the monoid to combine all the elements of the list together:
  def foldm(implicit M: Monoid[A]): A
}
```

In the above example, `foldm` can only be called if the `List`s type parameter `A` has an implicit `Monoid` instance in scope.
 
## Simulacrum
Typeclasses are extremely powerful.  They provide us with ad hoc polymorphism by defining a set of behavior which can be used to extend or augment the behavior of types (our own, Scala standard types, or types from a However, implementing them in Scala can entail quite a bit of boilerplate code, which is where the awesome [Simalcrum](https://github.com/mpilquist/simulacrum) library comes to the rescue.  Simulacrum uses Scala macros to make provide first-class support for typeclasses in Scala 2.11 and higher.

So let's take a look at how we can use Simulacrum to enhance the `Equal` typeclass:

```scala
@typeclass trait Equal[A] {
  @op("===") def equal(x: A, y: A): Boolean
  @op("=!=") def notEqual(x: A, y: A): Boolean = !equal(x, y)
}
```

Simply by adding these annotations, Simulacrum will produce something similar to the following when the code is compiled:

```scala
trait Equal[A] {
  def equal(x: A, y: A): Boolean
  def notEqual(x: A, y: A): Boolean = !equal(x, y)
}

object Equal {
  def apply[A](implicit instance: Equal[A]): Equal[A] = instance

  trait Ops[A] {
    def typeClassInstance: Equal[A]
    def self: A
    def ===(y: A): Boolean = typeClassInstance.equal(self, y)
    def =!=(y: A): Boolean = typeClassInstance.notEqual(self, y)
  }

  trait ToEqualOps {
    implicit def toEqualOps[A](target: A)(implicit tc: Equal[A]): Ops[A] = new Ops[A] {
      val self = target
      val typeclassInstance = tc
    }
  }

  trait AllOps[A] extends Ops[A] {
    def typeClassInstance: Equal[A]
  }

  object ops {
    implicit def toAllEqualOps[A](target: A)(implicit tc: Equal[A]): AllOps[A] = new AllOps[A] {
      val self = target
      val typeClassInstance = tc
    }
  }
}
```

`Ops` is a generated trait that contains extension methods for a value of type `A` for which an `Equal` instance exists (is in scope).  The `ToEqualOps` trait introduces an implicit conversion from `A` to an `Ops[A]`, and can be mixed in to an object (along with other `ToWhateverTypeclassOps` traits), to provide a single object for mass imports.  This is exactly what Structures does with its `structures.ops` object:

```scala
package structures

object ops extends Equal.ToEqualOps
  with Semigroup.ToSemigroupOps
  with Monoid.ToMonoidOps
  with SemigroupK.ToSemigroupKOps
  with MonoidK.ToMonoidKOps
  //...etc...
}
```

This idiom allows quite a bit of flexibility in regard to how you can work with typeclasses in your code.  If we _just_ want to work with the `Equal` typeclass and the methods it defines, we can simply import structures.Equal, provide implicit instances for whatever types we intend to compare using `Equal`, and utilize it as we did in the `same` methods that we defined above (defining our functions to either accept an implicit argument for the `Equal` typeclass, or using a context-bound to ensure that an `Equal` instance exists for whatever type we're working with, accessing it using `implicitly`).  However, if we'd like to use the operator syntax introduced by annotating the methods with `@op`, we can import `structures.Equal.ops`, or define an object that extends the `ToEqualOps` trait, and we gain the ability to use `===` and `=!=` instead of calling `equal` or `notEqual`.  If our code is using a wide array of the typeclasses defined in Structures and want to use whatever operators the typeclasses define, the `ops` object makes it easy to import everything _en masse_: 

```scala
import structures._
import structures.ops._
```
    
### Additional Resources
* [Type Classes as Objects and Implicits](http://ropas.snu.ac.kr/~bruno/papers/TypeClasses.pdf)
* [Generics of a Higher Kind](http://adriaanm.github.io/files/higher.pdf)