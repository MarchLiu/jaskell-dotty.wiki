# Jaskell Dotty

Jaskell Dotty is a jaskell library fork from [Jaskell Core](https://github.com/MarchLiu/jaskell-core).

There are functor, applicative and monad implementations and parsec combinators.

In dotty, we created power type classes instances and parsec logic.

## Installation 

```xml
<dependency>
  <groupId>io.github.marchliu</groupId>
  <artifactId>jaskell-dotty_3.0.0-M3</artifactId>
  <version>0.2.5</version>
</dependency>
```

## Usage

This code define a string parser, support escape chars.

```
package sisp.parsers

import jaskell.parsec.Atom.one
import jaskell.parsec.Combinator.{between, many}
import jaskell.parsec.Txt.{ch, chNone, mkString}
import jaskell.parsec.{ChNone, Parsec, State}
import sisp.ParserException

import scala.util.{Failure, Success, Try}

class StringParser extends Parsec[Char, Any] {
  import jaskell.parsec.parsecConfig  

  val char: ChNone = chNone("\"\\")
  val quote = ch('"')
  val escapeChar: Parsec[Char, Char] = (ch('\\') *> {(s: State[Char]) =>
    one ? s flatMap {
      case 'n' => Success('\n')
      case 't' => Success('\t')
      case 'r' => Success('\r')
      case '"' => Success('"')
      case '\\' => Success('\\')
      case c => Failure(new ParserException(s"expect a escape char but get \\$c"))
    }
  }).attempt
  lazy val parser: Parsec[Char, String] = quote *> many(escapeChar <|> char) <* quote >>= mkString

  override def apply(s: State[Char]): Try[String] = {
    parser ? s
  }
}
```

And then, we could use the parser as

```
import org.scalatest.flatspec.AnyFlatSpec
import org.scalatest.matchers.should.Matchers
import sisp.parsers.{Parser, StringParser}

import scala.util.Success

class StringSpec extends AnyFlatSpec with Matchers {
  import jaskell.parsec.stateConfig
  "Basic" should "parse simple string" in {
    val parser = new StringParser
    parser ? "\"I'm a string\"".state should be (Success("I'm a string"))
  }

  "Escape" should "parse a simple string with escape chars" in {
    val parser = new StringParser
    parser ? "\"This is some text what is \\\"String Content\\\"\"".state should
      be (Success("This is some text what is \"String Content\""))
  }

  "MixIn" should "parse a simple string by a Parser object" in {
    val parser = new Parser
    parser ? "\"This is some text what is \\\"String Content\\\"\"".state should
      be (Success("This is some text what is \"String Content\""))
  }
}
```

The sources from [SISP Dotty](https://github.com/MarchLiu/sisp-dotty/)