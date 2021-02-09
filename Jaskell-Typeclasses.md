# Introduction

Scala 3 (AKA Dotty) implemented full support for typeclasses. Base [the document](http://dotty.epfl.ch/docs/reference/contextual/type-classes.html), I create some typeclasses include Functor/Applicative/Monad

# Typeclasses 

## Functor

The functor in Haskell just fmap and pure method. But I need the for yield support in Applicative trait.
So I define map/flatMap in Functor

```
package jaskell

import scala.concurrent.{ExecutionContext, Future}
import scala.util.{Failure, Success, Try}

trait Functor[F[_]]:
  def pure[A](x: A): F[A]

  extension[A, B] (x: F[A])

  /** The unit value for a monad */
    def map(f: A => B): F[B]
    def fmap(f: A => B): F[B] = x.map(f)
    
    def flatMap(f: A => F[B]): F[B]

    // scala reject the operator <$> , so I use <:> as infix synonym for fmap/map
    def <:> (f: A=> B): F[B] = x.map(f)

given Functor[List] with
  def pure[A](x: A) = List(x)
  extension[A, B] (xs: List[A])
    def map(f: A => B): List[B] =
      xs.map(f) // List already has a `map` method
    def flatMap(f: A => List[B]): List[B] = xs.flatMap(f)

trait SeqU {}

given seqU: SeqU with {
  extension[T] (seq: Seq[Try[T]])
    def flip: Try[Seq[T]] = {
      val failure = seq.filter(_.isFailure)
      if(failure.isEmpty){
        return Success(seq.map(_.get))
      } else {
        return Failure(failure.head.failed.get)
      }
    }
}

```

## Applicative

In latest Haskell, Applicative is supper class of monad. I make them as same.

```
package jaskell

import scala.util.{Try, Success}

trait Applicative[F[_]] extends Functor[F] {
  extension[A, B] (fa: F[A => B])
    def <*>(fb: F[A]): F[B] = for {
      f <- fa
      a <- fb
    } yield f(a)

    def <|>(fb: F[A => B]): F[A => B] =
      for {
        a <- fa
        b <- fb
      } yield (arg: A) => try {
        a(arg)
      } catch {
        _ => b(arg)
      }

  extension[A, B] (x: F[A])
    def *>(bx: F[B]) = for {
      _ <- x
      b <- bx
    } yield b

    def <*(bx: F[B]) = for {
      a <- x
      _ <- bx
    } yield a

  extension[A, B, C] (fx: F[(A, B) => C])
    def liftA2(ax: F[A], bx: F[B]): F[C] = for {
      f <- fx
      a <- ax
      b <- bx
    } yield f(a, b)
}

given tryApplictive[Arg]: Applicative[[Result] =>> Arg => Try[Result]] with {
  def pure[T](arg: T): Arg => Try[T] = x => Success(arg)

  extension[A, B] (fa: Arg => Try[A]) {
    def map(f: A => B): Arg => Try[B] = arg => fa(arg).map(f)

    def flatMap(fb: A => Arg => Try[B]): Arg => Try[B] = arg => fa(arg).flatMap(x => fb(x)(arg))
  }

  extension[A] (fa: Arg => Try[A]) {
    def <|>(fb: Arg => Try[A]): Arg => Try[A] = arg => fa(arg).orElse(fb(arg))
  }

}
```

With Applicative, I could create some clean code for state transform and assign.

## Monad

Monad just like dotty document.

```
package jaskell
import scala.concurrent.{ExecutionContext, Future}
import scala.util.{Failure, Success, Try}

trait Monad[F[_]] extends Applicative[F]:
  extension [A, B](x: F[A])
    def >>= (f: A=> F[B]): F[B] = {
      x.flatMap(f)
    }

    /** The `map` operation can now be defined in terms of `flatMap` */
    def map(f: A => B): F[B] = x.flatMap(f.andThen(pure))
    
    def >> (y: F[B]): F[B] = x >> y

given listMonad: Monad[List] with
  def pure[A](x: A): List[A] =
    List(x)
  extension [A, B](xs: List[A])
    def flatMap(f: A => List[B]): List[B] = 
      xs.flatMap(f) // rely on the existing `flatMap` method of `List`

given optionMonad: Monad[Option] with
  def pure[A](x: A): Option[A] = Option(x)

  extension [A, B](xo: Option[A])
    def flatMap(f: A => Option[B]): Option[B] = xo match
      case Some(x) => f(x)
      case None => None

given tryMonad: Monad[Try] with
  def pure[A](x: A) = Success(x)
  extension [A, B](xt: Try[A])
      override def map(f: A => B): Try[B] = xt.map(f)
      def flatMap(f: A => Try[B]): Try[B] = xt.flatMap(f)

given futureMonad (using ec:ExecutionContext): Monad[Future] with {
  def pure[A](x: A): Future[A] = Future.successful(x)

  extension[A, B] (x: Future[A]) {
    override def map(f: A => B): Future[B] = x.map(f)
    def flatMap(f: A => Future[B]): Future[B] = x.flatMap(f)
  }
}
```

Any type could has these functions if given typeclasses instance. In 
minimal require we just need implement pure and flatMap. For example,
all parsec parser are monad by instance:
```
given parsecConfig[E]: Monad[[T] =>> Parsec[E, T]] with {
    def pure[A](x: A): Parsec[E, A] = new Pack[E, A](x)

    extension [A, B](x: Parsec[E, A]) {
        def flatMap(f: A => Parsec[E, B]): Parsec[E, B] = new Binder(x, f)
    }

}

given textParserConfig[T]: Monad[[T] =>> Parsec[Char, T]] with {
  def pure[A](x: A): Parsec[Char, A] = new Pack[Char, A](x)

  extension [A, B](x: Parsec[Char, A]) {
    def flatMap(f: A => Parsec[Char, B]): Parsec[Char, B] = new Binder(x, f)
  }

  extension [A](x: Parsec[Char, A]) {
      def apply(content: String): Try[A] = x.apply(content.state)
      def ?(content: String): Try[A] = x ? content.state
  }
}
```

The futureMonad instance make scala future as monad 
```
given futureMonad (using ec:ExecutionContext): Monad[Future] with {
  def pure[A](x: A): Future[A] = Future.successful(x)

  extension[A, B] (x: Future[A]) {
    override def map(f: A => B): Future[B] = x.map(f)
    def flatMap(f: A => Future[B]): Future[B] = x.flatMap(f)
  }
}
```

And then we could use it like this:

```
class FutureSpec extends AsyncFlatSpec with Matchers {
  import jaskell.futureMonad

  val future = Future("success") *> Future(3.14) <:> {value => value * 2*2} <* Future("Right")

  "Pi" should "success a area of r=2 circle" in {
    future.map(value => value should be (3.14 * 2 * 2))
  }
}
```