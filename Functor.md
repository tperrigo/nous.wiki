# Functors
A `Functor` typeclass is (to steal a line from the wonderful ["Learn You A Haskell For Great Good!"](http://learnyouahaskell.com/)) is ["basically for things that can be mapped over"](http://learnyouahaskell.com/making-our-own-types-and-typeclasses#the-functor-typeclass).  The `Functor` typeclass (as we've been working with it in Nous) takes a single type constructor parameter, and defines a `map` method:

    trait Functor[F[_]] {
        def[A, B](fa: F[A])(f: A => B): F[B]
    }

