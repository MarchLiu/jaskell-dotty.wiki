# A Example

Expression Parser in [expression](https://github.com/MarchLiu/jaskell-dotty/tree/master/src/main/scala/jaskell/expression) is a lite sample
about parsec. It could parse arithmetic expression and compute result

# Parser

A arithmetic has formal as `a + 25 * (b - -3)` , has numbers join by binary operators, and may be has some parameters.

So we could write BNF like define as:

```
expr := number | quote | binary
quote := ( expr )
binary := expression `+|-|*|/` expression
nubmer := scientific number | decimal | integer

Unsigned := digit{1, n}
Integer := [-] Unsigned
Decimal := integer . Integer | Unsigned
ScNumber := Decimal <e|E>[+-]Unsigned

```
## Parsers prepared

There are some parses prepared in parsec library. They are:

 - digit
 - int
 - decimal
 - scientific number 
 - skip spaces
 - char

So we create could the parser base them.

## Parser

A parser this a "abstract" parser define:
```
class Parser extends Parsec[Char, Expression]:
  import jaskell.parsec.Txt.{skipWhiteSpaces, ch}
  import jaskell.parsec.Combinator.{ahead}
  import jaskell.parsec.Atom.eof

  val rq: Parsec[Char, Char] = ch(')').attempt
  val skips: SkipWhitespaces = skipWhiteSpaces
  val e: Eof[Char] = eof

  val end: Ahead[Char, Unit] = ahead(new Parsec[Char, Unit]{
    def apply(s: State[Char]):Try[Unit] = {
    rq ? s match {
      case Failure(_) =>
        e ? s
      case Success(_) =>
        Success(())
    }
  }})

  override def apply(s: State[Char]): Try[Expression] = 
    val np = ((new Num).attempt <|> (new Param).attempt <|> new Q).attempt

    np ? s flatMap { left =>
      (for {
        _ <- skips ? s
        e <- end ? s
      } yield {
        e
      }) match {
        case Success(_) => Success(left)
        case Failure(_) =>
          val next = 
            (new A(left)).attempt <|> (new S(left)).attempt <|> (new P(left)).attempt <|> new D(left).attempt
          next ? s
      }
    }

```

The parser stop ahead ) quote or eof. The parse match a sub expression in quote, or a number, or a binary. 
Then we down to the components. The sub parsers recursive reference Parser define.

## Binary

A add binary expression parse like this:

```
class A(val prev: Expression) extends Parsec[Char, Expression]:
  import jaskell.parsec.Txt.ch
  import jaskell.parsec.parsecConfig
  val skips: SkipWhitespaces = skipWhiteSpaces
  val op: Parsec[Char, Unit] = skips *> ch('+') *> skips

  lazy val next = new Parser

  def apply(s: State[Char]): Try[Expression] = {
    for {
      _ <- op ? s
      exp <- next ? s
    } yield {new Add(prev, exp)}
  }
```

All binary parser are same exclude the operator parser: `ch('+')` and result type. We read left Parser 
Expression before enter this parser, and then try operator, and then try right. The parser skips all 
whitespaces by skips, and then we create the Expression object.

## Quote

Quote is just an expression in quotes. So the parser define as :

```
class Q extends Parsec[Char, Expression]:
  import jaskell.parsec.Combinator.between
  import jaskell.parsec.Txt.{skipWhiteSpaces, ch}
  import jaskell.parsec.parsecConfig

  lazy val p = new Parser
  val skips: SkipWhitespaces = skipWhiteSpaces
  val parser: Parsec[Char, Expression] = 
    between(ch('(') *> skips, skips *> ch(')'), p)

  def apply(s: State[Char]): Try[Expression] = 
    parser ? s map {new Quote(_)}
```

After we completed these, we have a parser read expression content and return an Expression object.

# Evaluator

All expressions inherited from Expression trait:

```
trait Expression {
  def eval(env: Env): Try[Double]
  def makeAst: Expression = this
}

```

Before eval value, some binary expression need a prepared job, compare priorities of itself
and right expression and rebalance abstract syntax tree if needed. So we define a makeAst 
method. For this reason all binary expressions inherited from Binary class:

```
abstract class Binary(var left: Expression, var right: Expression) extends Expression:
  def priority: Int

  override def makeAst: Expression = 
    this.left = this.left.makeAst
    this.right = this.right.makeAst
    right match {
      case r: Binary =>
        if (this.priority >= r.priority) {
          val lx = r.left
          this.right = lx
          r.left = this
          r.right = r.right
          r
        } else {
          this
        }
      case _ =>
        this.right = this.right
        this
    }
```

Binary makeAst method define the rebalance job. So concert classes just like:

```
class Add(l: Expression, r: Expression) extends Binary(l, r) {
  override def eval(env: Env): Try[Double] = {
    for {
      lv <- left.eval(env)
      rv <- right.eval(env)
    } yield {
      lv + rv
    }
  }

  override def priority: Int = 1
}
```

## Completed

Now we could parse expressions like this:

```
...
  "Parameters Compute" should "compute a parameters expression" in {
    val env = emptyEnv
    env.put("x", 13)
    val content = "3.14 + 7 * 8 - (2 + x)".state
    p ? content flatMap {_.makeAst eval env} should be (Success(44.14))
  }
```

Full source in [Expression Spec](https://github.com/MarchLiu/jaskell-dotty/blob/master/src/test/scala/jaskell/expression/ExpressionSpec.scala).

