# Typeclasses
A Typeclass (or 'type class'; I tend to alternate between the two) is (according to [Learn You A Haskell](http://learnyouahaskell.com/types-and-typeclasses#typeclasses-101)) "sort of an interface that defines some behavior".  In this way, they are similar to Java's [interfaces](https://docs.oracle.com/javase/tutorial/java/IandI/createinterface.html) and Scala's [traits](http://www.scala-lang.org/old/node/126) (though, until the recent addition of [default methods](https://docs.oracle.com/javase/tutorial/java/IandI/defaultmethods.html) in Java, interface methods could only be abstract).  I think typeclasses are best described as ["open-world interfaces"](http://typeclassopedia.bitbucket.org/).  In his 2015 Scala Days San Francisco presentation ["The swiss army knife of generic programming-- shapeless's TypeClass type class in action](https://www.parleys.com/tutorial/swiss-army-knife-generic-programming-shapeless-typeclass-type-class-action), [Miles Sabin](https://github.com/milessabin) refers to typeclasses (in Scala) as "a trait indexed by" a type-- a trait which "has an indexing type parameter for which the type class is to be instantiated".  Wikipedia defines a type class as a "type system construct that supports ad hoc polymorphism".  The key concept of each of these various definitions is that typeclasses allow an "open" or "ad hoc" way to extend the behavior of a type-- a way to augment the functionality of a type without forcing it into a pre-defined or pre-existing type hierarchy, and in such a way that the _implementation_ of the functionality "added" to a class can be modified without changing the type class or the type whose behavior is being _extended_ or _augmented_ by the typeclass ("retroactive extension").  Just as a picture can say a thousand words, when dealing with these concepts for the first time, a few lines of code is often far more useful than pages of abstract definitions.  Typeclasses in Scala are generally declared as traits with one or more type parameters (i.e, type constructors).  Let's take a look at a very simple typeclass for determining whether 2 instances of the same type are equal.  At the outset this may not sound very useful, but let's start by simply seeing how to implement this in Scala:

    trait Equal[A] {
        def equal(x: A, y: A): Boolean
        def notEqual(x: A, y: A): Boolean = !equal(x, y)
    }

`Equal` is a typeclass that can be _instantiated_ for any (proper) type A.  Since Scala already has both the `==` operator and `equals` method for determining _value_ equality (as well as the `eq` method for determining _reference_ equality, you're probably wondering why we need yet another way to check whether 2 instances are equal.  When working with typeclasses, type signatures are extremely important.  Typeclasses form a higher level of abstraction than we are often used to dealing with in languages like Java and Scala.  In Java, since every reference type extends `Object`, we _know_ that it has certain methods, such as `equals`, `hashCode`, and `toString`.  Similarly in Scala-- the `Any` type, which is the root of Scala's _unified type system_, specifies the same methods (as well as "operators", such as `==` and `##`, which are just methods that alias `hashCode` and `equals`, respectively).  There are a couple of important points here-- one that applies in general, one which is essentially a rule for working with typeclasses.  First, let's look at the full definition of the `equals` method as declared in `Any`:

    def equals(arg0: Any): Boolean

So according to the type signature, we can compare any 2 objects in Scala, regardless of their actual types.  Although there are times when this 'wider' form of equality testing is useful, often we _only_ want to determine if two objects of the same _type_ are equal.  The `equals` in Any will allow us to compare 2 objects of different types, although the default implementation will always return `false` if the objects are of different types (unless, that is, there is an implicit conversion in scope which would be applied so that (after the conversion is applied), the two objects would then be of the same type.  Again, there may be times when you want this behavior, but there are also times when you would want the compiler to stop you from comparing objects of different types.  We can achieve this is a context-specific manner with the `Equals` typeclass.

The second important point mentioned earlier is that within a typeclass, we do not want to make _any_ assumptions about the type parameter(s) to a typeclass-- we should adopt the point-of-view that we do not know _anything_ about the types required by a typeclass except what is explicitly defined in the type signature; this includes invoking methods on instances of the type parameter that (due to Scala's type hierarchy) are defined for all types.  I'm not sure how rigorously this practice is adhered to; I know I have seen typeclasses that use `==` within method implementations, for example (rather than requiring an instance of the `Equals` typeclass for the type parameter(s) when equality testing is necessary within a typeclass implementation).  Small, well-defined typeclasses such as `Equals`, though, allow us to _explicitly_ ensure that whatever behavior is required by a typeclass of its parameters is available, and use the type system to enforce these constraints.

We can provide an instance of the `Equal` typeclass using the following idiom:

    implicit val intEquals = new Equal[Int] {
      def equal(x: Int, y: Int): Boolean = x == y
    }

That's it-- the `notEqual` method is implemented in terms of `equal`, so we get it for "free" (we don't have to implement it).  At this point, though, I bet you are beginning to suspect that a _lot_ of instances of the `Equal` typeclass will be implemented in exactly this manner (e.g, besides the types, any time we want our equality comparison to provide the same behavior as `==`, the code will be exactly the same).  Let's take a look at how [Structures](https://github.com/mpilquist/Structures) handles this issue.  First, we'll start by creating a companion object for `Equal`, with a couple of helper methods we can use for creating instances of the `Equal` typeclass:

    object Equal {
      def natural[A]: Equal[A] = new Equal[A] {
        def equal(x: A, y: A) = x == y
      def instance[A](f: (A, A) => Boolean: Equal[A] = new Equal[A] {
        def equal(x: A, y: A) = f(x, y)
    }

So a typeclass defines a set of behavior (methods) that every _instance_ (or _member_) of that typeclass provides.  For the `Show` typeclass, we currenty only have a single _instance_ defined-- the `implcit` value `intShow`, which implements the behavior for integers.  The fact that we defined `intShow` as `implicit` is how, in Scala, typeclasses (and the functions and methods that are defined in terms of them) become such powerful constructs.  We can see this by taking a look at how we could use our `Show` typeclass:

    // using implicit parameters:
    def shows[A](a: A)(implicit SA: Show[A]) = SA.shows(a)

    // using context bounds:
    def shows[A : Show](a: A) = implicitly[Show[A]].shows(a)

Both approaches rely upon having an implicit instance of the `Show` typeclass in scope for whatever (proper) type `A` we want to work with.  For example, if we tried to call `shows("one")`, since we don't have an implicit instance of `Show` in scope for `String`, we would get an error such as:

    error: could not find implicit value for parameter SA: Show[String]

Typeclasses allow us to define instances _outside_ of the types themselves-- in the above example, `Int` doesn't know anything at all about the `Show` typeclass.  The Scala [Typeclassopedia](http://typeclassopedia.bitbucket.org/) refers to this as the "open world assumption".

Further, we can create alternate instances of a typeclass by putting the instances in different scopes.  For example:

    def unaryShows(x: Int): String = {
      implicit val altIntShow = new Show[Int] {
        def shows(a: Int) = (1 to a) map (_ => "|") mkString
      }
      shows(x)
    }
    println shows(5) // prints '5'
    println unaryShows(5) // prints '|||||'

Within the scope of the `unaryShows` method, an alternate instance of the `Show` typeclass for `Int` is in scope, overriding our previous instance.  [The above examples, with minor modifications, all come from the Scala [Typeclassopedia](http://typeclassopedia.bitbucket.org/)]

## Simulacrum
Typeclasses are extremely powerful.  However, implementing them in Scala can entail quite a bit of boilerplate code, which is where the awesome [Simalcrum](https://github.com/mpilquist/simulacrum) library comes to the rescue.  Simulacrum uses Scala macros to make provide first-class support for typeclasses in Scala 2.11 and higher.   

### Additional Resources
* [Type Classes as Objects and Implicits](http://ropas.snu.ac.kr/~bruno/papers/TypeClasses.pdf)
* [Generics of a Higher Kind](http://adriaanm.github.io/files/higher.pdf)
