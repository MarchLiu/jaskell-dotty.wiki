# SISP

SISP is a simple lisp Parser project. The [dotty edition](https://github.com/MarchLiu/sisp-dotty) 
show how to write a lisp parser use scala 3 and jaskell parsec combinator.

# Parser

The parser written by jaskell dotty. It recursive define e-expressions parser from:

```
class Parser extends Parsec[Char, Any]{
  lazy val expr: Parsec[Char, Any] = (new ExprParser).attempt
  val number: Parsec[Char, Any] = (new NumberParser).attempt
  val string: Parsec[Char, Any] = (new StringParser).attempt
  val quote: Parsec[Char, Any] = (new QuoteParser).attempt
  val name: Parsec[Char, Any] = (new NameParser).attempt
  lazy val parser: Parsec[Char, Any] = quote <|> expr <|> number <|> string <|> name
  override def apply(s: State[Char]): Try[Any] = parser ? s
}
```

And all parsers in [this](https://github.com/MarchLiu/sisp-dotty/tree/main/src/main/scala/sisp/parsers) .

All of them parse source and then return something could be eval by the evaluator.

# Evaluator

In a abstract syntax tree, something is Element:

```
trait Element {
  def eval(env: Env): Try[Any]
}
```

something is Env:
```
package sisp.ast

import sisp.ParserException

import scala.collection.mutable
import scala.collection.mutable.HashMap
import scala.util.{Failure, Success, Try};

/**
 * TODO
 *
 * @author mars
 * @version 1.0.0
 * @since 2020/07/21 19:01
 */
class Env {
  var global: Option[Env] = None
  val local = new mutable.HashMap[String, Any]()

  def put(name: String, lambda: Any): Option[Any] = local.put(name, lambda)

  def findUp(name: String): Try[Any] = {
    global.map(_ get name).getOrElse(Failure(new ParserException(s"$name not found")))
  }

  def findIn(name: String): Try[Any] = {
    local.get(name).map(re => Success(re))
      .getOrElse[Try[Any]](Failure(new ParserException(s"$name not found in local environment")))
  }

  def get(name: String): Try[Any] = {
    findIn(name).orElse(findUp(name))
  }

  def eval(param: Any): Try[Any] = {
    param match {
      case elem: Element => elem.eval(this)
      case result: Try[Any] => result
      case _ => Success(param)
    }
  }

  def copy(): Env = {
    val re = new Env
    re.global = None
    re.local.addAll(this.local)
    re
  }
}
```

All element could eval itself in env. so we could use the parser like:

```
class FnSpec extends AnyFlatSpec with Matchers {
  val sisp: Sisp = new Sisp

  "Fn" should "define a function" in {
    sisp parse "(def add (fn (x y) (+ x y)))" should
      matchPattern {case Success(_) =>}

    sisp parse "(add 3.14 3.14)" should be (Success(6.28))

    sisp parse "(add 2 3)" should be (Success(5))

    sisp parse "(add 3 2)" should be (Success(5))

  }

  "Recur" should "define a recursive function" in {
    sisp parse "(def increment (fn (x) (if (< x 10) (recur (* 2 x)) x)))" should
      matchPattern {case Success(_) =>}
    sisp parse "(increment 2)" should be (Success(16))
  }

  "Static Bind" should "success only run preview spec before " in {
    if(sisp.get("add").isFailure) {
      sisp parse "(def add (fn (x y) (+ x y)))" should
        matchPattern { case Success(_) => }
    }

    sisp parse "(def step6 (fn (x) (if (< x 10) (recur (add 6 x)) x)))" should
      matchPattern {case Success(_) =>}
    sisp parse "(step6 2)" should be (Success(14))

  }
}
```

All tests for in [this](https://github.com/MarchLiu/sisp-dotty/tree/main/src/test/scala)