# Type Lambdas, Type Projections, and the Kind Projector Compiler Plugin
When working with higher-kinded types in Scala, there will often be occasions when you are working with type constructors and parameterized types requiring more than one type parameter, but where you want to leave a type parameter "open" or unbound.  We can see an example of this (with the syntax simplified, thanks to the [Kind Projector](https://github.com/non/kind-projector) compiler plugin) if we look at the way [Structures](https://github.com/mpilquist/Structures) (and the Functor implementation in Nous, which is based on Structures and Michael Pilquist's [Functional Structures in Scala](https://www.youtube.com/playlist?list=PLFrwDVdSrYE6dy14XCmUtRAJuhCxuzJp0) video series) implements Functor composition:

    trait Functor[F[_]] { self =>
      def map[A,B](fa: F[A])(f: A => B): F[B]

      def compose[G[_]](implicit G: Functor[G]): Functor[Lambda[X => F[G[X]]]] =
        new Functor[Lambda[X => F[G[X]]]] {
          def map[A, B](fga: F[G[A]])(f: A => B): F[G[B]] =
            self.map(fga)(ga => G.map(ga)(a => f(a)))
        }
    }

We are implementing `compose` inside of the `Functor` trait, which requires a type constructor parameter (`F[_]`, where we are leaving the type parameter to the `F` type constructor unspecified).  What we want `compose` to do, though, is to take another Functor, `G` (which, being a Functor, also requires a type constructor as a type parameter, but again, we want to write this as general as possible, so we don't want to bind `G`'s type parameter to a specific type constructor) to yield a new Functor, `F[G[_]]`.  For the return type, however, we can't simply use the underscore, or the type inferencer will assume that `F` and `G` are both parameterized on the same (unspecified) type constructor.  So Kind Projector lets us use the following syntax: `Functor[Lambda[X => F[G[X]]]]`, where the type parameter to the Functor result is an _anonymous function at the type level_; i.e, the syntax `Lambda X => F[G[X]]` can be viewed as a function that, given some type `X`, results in a Functor of the type `F[G[X]]`.

This is probably still a bit confusing and the syntax may look a bit cryptic, but lets take a look at how this would have to be done _without_ the benefit of Kind Projector's syntax:

    trait Functor[F[_]] { self =>
      def map[A, B](fa: F[A])(f: A => B): F[B]

      def compose[G[_]](implicit G: Functor[G]): Functor[({type λ[α] = F[G[α]] })#λ] =
        new Functor[({ type λ[α] = F[G[α]] })#λ] {
          def map[A, B](fga: F[G[A]])(f: A => B): F[G[B]] =
            self.map(fga)(ga => G.map(ga)(a => f(a)))
        }
    }

To accomplish the same thing using Scala alone, we need to use _[type lambdas](http://like-a-boss.net/2014/09/27/type-lambda-in-scala.html)_.  The `type` keyword in the return type of the compose method is doing the same thing it does when used elsewhere-- it is defining a _type alias_; eg:

    type Chromosome = List[Int]

In this case, however, the type being aliased is a _[structural type](https://twitter.github.io/scala_school/advanced-types.html#structural)_: a type that is defined by expressing the _structure_ of interface, rather than a concrete, named type.  So in this case, we are defining a type constructor `λ[α]` as an alias for some type that has the form `F[G[α]]`. a type constructor F (which is the same type constructor that the Functor trait is parameterized on) and some other type constructor G (which, through our implicit parameter requirement, we know has to be a Functor), which is parameterized on some unknown type α. This _defines_ the type alias `λ[α]`, but in order to provide a type constructor type parameter to the resulting Functor, we need to use a _[type projection](http://stackoverflow.com/questions/9443004/what-does-the-operator-mean-in-scala)_ to expose the `λ` type constructor outside of the scope in which it was defined (the scope defined by the `{...}` block within the result Functor's type parameter position).  By "projecting" lambda (λ), we can use it as the type parameter for the definition of the resulting Functor.  Since we are then immediately creating an instance of this type, we need to repeat the whole, cryptic definition (`new Functor[({ type λ[α] = F[G[α]] })#λ]`).  We can them implement map for this type without the type lambda, since map is parameterized on the actual input and result types (`F[G[A]]` and `F[G[B]]`, respectively).

In this case, the Kind Projector version may still appear a bit unusual at first, but if you see `Lambda` (or `λ`, either can be used with Kind Projector) and think of what follows as a _function between types_, it reads much easier than the type lambda / type projection syntax.  Kind Projector uses scala macros to transform this type-level function syntax into the corresponding type lambda / type projection. In many cases, when we want to _curry_ a parameterized type (i.e, when we have some type that takes, for example, 2 type parameters, but we only want to bind one of them, leaving the other to be bound later), if the "unknown" or unbound type is a _proper type_, the syntax provided by Kind Projector is even simpler:

    Tuple2[?, Double]

 This just says that we are going to be dealing with pairs (`Tuple2` instances), and we know the type in the second position is a `Double`, but we want to leave the type in the first position open or unbound for the time being (this example really makes the analogy of "currying the type system" make sense, since it is _exactly_ like function currying, but at the type level).