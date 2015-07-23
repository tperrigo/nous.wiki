#Validation with Scalaz

## Simple Example of Logged Validation with Scalaz
Based on the example found [here](https://github.com/beezee/scalaz-writer-validation-example).

```scala
import scalaz._
import Scalaz._

type Logger[A] = Writer[List[String], A]
type LoggedValidation[A] = Logger[Validation[String, A]]

def validateWeight(weight: Double): LoggedValidation[Double] = 
  (weight <= 40000).fold(weight.success, s"$weight exceeds weight limit".failure).set(List("weight validation"))

validateWeight(50000)
res0: LoggedValidation[Double] = WriterT((List(weight validation),Failure(50000.0 exceeds weight limit)))

validateWeight(39000)
res1: LoggedValidation[Double] = WriterT((List(weight validation),Success(39000.0)))
```

This can be combined with a [`Reader` monad](http://blog.originate.com/blog/2013/10/21/reader-monad-for-dependency-injection/) (which is the same as [`Kleisli`](http://eed3si9n.com/learning-scalaz/Composing+monadic+functions.html)) for dependency injection.  See also [Runar's](http://blog.higher-order.com/) talk on [Dead-Simple Dependency Injection](http://functionaltalks.org/2013/06/17/runar-oli-bjarnason-dead-simple-dependency-injection/).