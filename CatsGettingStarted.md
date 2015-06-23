#Getting Started with Cats
Like [Structures](https://github.com/mpilquist/Structures), [Cats](https://github.com/non/cats) is a functional programming library for Scala heavily inspired by [Scalaz](https://github.com/scalaz/scalaz).  Like Structures, cats utilizes [Simulacrum](https://github.com/mpilquist/simulacrum) and the [Kind Projector](https://github.com/non/kind-projector) compiler plugin to simplify the creation of typeclasses and remove boilerplate code.  The stated goals of cats are to "provide a lightweight, modular, and extensible library that is approachable and powerful", and to be "as efficient as possible for both strict and lazy evaluation."

##Cats Modules
Cats currently contains the following modules:
* `core` : contains definitions of widely-used typeclasses and data types
* `std` : standard typeclass instances and other useful data types
* `laws` : encoded laws for typeclasses
* `tests` : law verification (not published)

##Using Cats
There is a [snapshot release](https://oss.sonatype.org/content/repositories/snapshots/org/spire-math/) of cats available on Sonatype; you can add the necessary dependencies to use cats by adding something like the following to your `build.sbt` file:

```scala
val snapshots = "Sonatype Snapshots"  at "https://oss.sonatype.org/content/repositories/snapshots"

val algebraVersion = "0.2.0-SNAPSHOT"
val catsVersion    = "0.1.0-SNAPSHOT"

val algebra    = "org.spire-math" %% "algebra" % algebraVersion
val algebraStd = "org.spire-math" %% "algebra-std" % algebraVersion

val cats       = "org.spire-math" %% "cats-core" % catsVersion
val catsStd    = "org.spire-math" %% "cats-std" % catsVersion

scalaVersion := "2.11.6"

libraryDependencies ++=
  Seq(
    algebra, algebraStd,
    cats, catsStd
  )

resolvers += snapshots
```

Alternatively, since cats seems to be moving quickly, you can clone the latest code from github; you will also need to build and publish the [algebra](https://github.com/non/algebra) library (on which cats depends; the algebra project aims to unify the basic algebraic typeclasses from [Spire](https://github.com/non/spire) and [Algebird](https://github.com/twitter/algebird)).  [Note: I had previously already cloned and built Simulacrum and Kind Projector; if you haven't done so and run into problems building cats, you might have to do the same with these projects]:

```
git clone https://github.com/non/algebra.git
cd algebra
sbt compile publish-local

cd ..
git clone https://github.com/non/cats.git
cd cats
sbt compile publish-local
```

I prefer the latter approach (cloning the cats repository and compiling the project); this ensures that I'm working with the latest code, and makes it easy to start a REPL where I can experiment with cats...eg:

```
cd cats
sbt
> console
scala> import cats._
scala> import cats.std.all._
scala> import cats.syntax.all._
```

###Additional Resources
* [Cats Scaladoc](https://non.github.io/cats/api/index.html#package)
* [Introduction to Cats](http://underscore.io/blog/posts/2015/06/10/an-introduction-to-cats.html)
* [Herding Cats](http://eed3si9n.com/herding-cats/)