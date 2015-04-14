# Typeclasses
A Typeclass (or 'type class'; I tend to alternate between the two) is (according to [Learn You A Haskell](http://learnyouahaskell.com/types-and-typeclasses#typeclasses-101)) "sort of an interface that defines some behavior".  In this way, they are similar to Java's [interfaces](https://docs.oracle.com/javase/tutorial/java/IandI/createinterface.html) and Scala's [traits](http://www.scala-lang.org/old/node/126) (though, until the recent addition of [default methods](https://docs.oracle.com/javase/tutorial/java/IandI/defaultmethods.html) in Java, interface methods could only be abstract).  I think typeclasses are best described as ["open-world interfaces"](http://typeclassopedia.bitbucket.org/).  In his 2015 Scala Days San Francisco presentation ["The swiss army knife of generic programming-- shapeless's TypeClass type class in action](https://www.parleys.com/tutorial/swiss-army-knife-generic-programming-shapeless-typeclass-type-class-action), [Miles Sabin](https://github.com/milessabin) refers to typeclasses (in Scala) as "a trait indexed by" a type-- a trait which "has an indexing type parameter for which the type class is to be instantiated".  Wikipedia defines a type class as a "type system construct that supports ad hoc polymorphism".  The key concept of each of these various definitions is that typeclasses allow an "open" or "ad hoc" way to extend the behavior of a type-- a way to augment the functionality of a type without forcing it into a pre-defined or pre-existing type hierarchy, and in such a way that the _implementation_ of the functionality "added" to a class can be modified without changing the type class or the type whose behavior is being _extended_ or _augmented_ by the typeclass ("retroactive extension").  Just as a picture can say a thousand words, when dealing with these concepts for the first time, a few lines of code is often far more useful than pages of abstract definitions.  The following set of examples are (more or less) from John Kodumal's Scala [Typeclassopedia](http://typeclassopedia.bitbucket.org/).

Typeclasses in Scala are generally declared as traits with one or more type parameters (i.e, type constructors):

    trait Show[A] {
       def shows(a: A): String
    }

`Show` is a typeclass that can be _instantiated_ for any (proper) type A.  For example, we can create an instance of the `Show` typeclass for `Int` as follows:

    implicit val intShow = new Show[Int] {
      def shows(a: Int): = a.toString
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
