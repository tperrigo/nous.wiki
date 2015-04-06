# Types, Type Constructors, and Higher-Kinded Types

## Scala's Type System
Scala's type system is powerful, expressive, and [vast](http://ktoso.github.io/scala-types-of-types/).  We aren't going to discuss every type of type, but we will go over a few kinds of types, including the difference between types and kinds.

### (Proper) Types and Scala's Unified Type System
Those of us coming from a Java background are generally only used to making a distinction between 2 kinds of types:  [primitive types](https://docs.oracle.com/javase/specs/jls/se7/html/jls-4.html#jls-4.2) and [reference types](https://docs.oracle.com/javase/specs/jls/se7/html/jls-4.html#jls-4.3).  [Autoboxing](http://docs.oracle.com/javase/8/docs/technotes/guides/language/autoboxing.html) (introduced in Java 1.5) eliminated the need for explicitly casting/converting between primitive types (like `int`) and their corresponding ('wrapper') reference types (e.g, `java.lang.Integer`), but there is still an underlying bifurcation of Java's type system-- there is no 'top type' which unifies this split in the type system between primitive and reference types.

Scala, though, does have a [unified type system](http://ktoso.github.io/scala-types-of-types/#unified-type-system-any-anyref-anyval)-- there is still a distinction made between value and reference types, but the "top" class, `Any`, provides a root between these two branches in the type hierarchy.  We can see this unification in the following diagram (from [Scala's Types of Types](http://ktoso.github.io/scala-types-of-types/)):

![Scala's Unified Type System](http://ktoso.github.io/scala-types-of-types/assets/img/scala-types.png)


---

---
### Additional References
* [Scala's Types of Types](http://ktoso.github.io/scala-types-of-types/)
* [Type Classes as Objects and Implicits](http://ropas.snu.ac.kr/~bruno/papers/TypeClasses.pdf)
* [Generics of a Higher Kind](http://adriaanm.github.io/files/higher.pdf)
* [Twitter's Scala School](https://twitter.github.io/scala_school/)
* [Learning Scalaz -- Kinds and some type-foo](http://eed3si9n.com/learning-scalaz/Kinds.html)
* [Scala in Action](http://www.manning.com/raychaudhuri/)
* [Scala in Depth](http://www.manning.com/suereth/)
* [Stackoverflow - What is a higher kinded type in Scala?](http://stackoverflow.com/questions/6246719/what-is-a-higher-kinded-type-in-scala)