# Parsec

# Usage

Always we create a state at begin. And then define a parsec parser, apply it on the state.

```
  val p = new Parser
  "Product" should "match a product expression" in {
    val content = "8 * -8".state
    val exp = p ! content
    exp.eval(emptyEnv) should be(Success(-64))
  }
```

# Parsers

## Atom

All atom parsers have its creator as Atom object methods. They are shortcuts for create the parsers. 

### one

One parser get next item from state, failed when eof.

### eof

Eof success only state eof, else return failure.

### pack

Pack is the return operation in Haskell.

### Eq

eq check next element from state if equals the prepared.

### Ne

ne is not equals checker. return success with state's next element if it not equal prepared.

### OneOf

One of return success with state's next if it is equal of any one of prepared.

### NoneOf

None of return success with state's next if it is not equal of all of prepared.

### Is

Is parser accept a predicate lambda, and success if state pass the predicate test.

## Combinator

Combinators parser combines other parsers and generate a new Parser. They have shortcuts in Combinator object.

### Ahead

Ahead p parses p without consuming any input.

If p fails and consumes some input, so does lookAhead. Combine with try if this is undesirable.

Ahead just like the lookAhead parser in Haskell parsec library.

## Choice

Choice ps tries to apply the parsers in the list ps in order, until one of them succeeds. Returns the value of the succeeded parser.

<|> is synonym operator for choice.

### Many

Many try to parse the parse more times, and collect all results into a Seq.

Many could success 0 to any times.

### Many1

Many try to parse the parse more times, and collect all results into a Seq.

Many must success once at lest

### ManyTill

manyTill p end applies parser p zero or more times until parser end succeeds. Returns the list of
values returned by p. This parser can be used to scan comments.

### Skip

Skip p applies the parser p zero or more times, skipping its result.

### Skip1

Skip1 p applies the parser p one or more times, skipping its result.

### SepBy

SepBy p sep parses zero or more occurrences of p, separated by sep. Returns a list of values returned by p.

### SepBy1

SepBy1 p sep parses one or more occurrences of p, separated by sep. Returns a list of values returned by p.

### Find

Find try and next util success or eof.

### Between

Between parse the open parser, and then sub parser, and then close parser, return sub parser result if success.

## Txt Parser

Txt parsers support parse plain text. They have shortcuts in Txt object.

### Ch

Ch is a parser like eq\[Char\], but it could check with caseSensitive or not.

```
case class Ch(val char: Char, val caseSensitive: Boolean=true) extends Parsec[Char, Char]:
  val chr: Char = if (caseSensitive) char else char.toLower

  def apply(s: State[Char]): Try[Char] =
    s.next() flatMap { c =>
      if (caseSensitive) {
        if (chr == c) {
          return Success(c)
        }
      } else {
        if (chr == c.toLower) {
          return Success(c)
        }
      }
      s.trap(s"expect char $char (case sensitive $caseSensitive) but get $c")
    }
```

### NCh

NCh is a parser like ne\[Char\], but it could check with caseSensitive or not.

### ChIn

CharIn is a parser like oneOf[[Char\], but it could check with caseSensitive or not.

### ChNone

CharNone is a parser like noneOf[[Char\], but it could check with caseSensitive or not.

### Digit

Parses an digit char. Returns the parsed character. Digit parser use java Character 
class 's method isDigit().

### Letter
 
Haskell Letter parser parses an alphabetic Unicode characters (lower-case, upper-case 
and title-case letters, plus letters of caseless scripts and modifiers letters according 
to isAlpha). Returns the parsed character. This parser like it and check use method of java 
Character that isLetter(),

### Int

Int parser parses a valid integer text. Its shortcut in Txt object is integer.

### UInt

UInt parser parses a valid unsigned integer text. Its shortcut in Txt object is uInteger.

### Decimal

Decimal parser parses a decimal number text.

### UDecimal

UDecimal parser parses an unsigned decimal number text.

### EndOfLine

EndOfLine parses "\\n" or "\\r\\n"

### NewLine

NewLine parses "\n".

### CRLF

Crlf parses "\\r\\n".

### Space

Space parse a space char. It check text use Java Character isSpaceChar method.

### Whitespace

Whitespace parse a whitespace char. It check text use Java Character isWhitespace method.

### NotWhitespace

NotWhitespace parse any not whitespace char. It check text use Java Character isWhitespace method.

### SkipSpaces

Skips all space.

### SkipWhitespaces

Skips all whitespace.

### Text

Text parse a prepared plain text segment and return it.

```
class Text(val text: String, val caseSensitive: Boolean = true) extends Parsec[Char, String]:
  val content: String = if (caseSensitive) text else text.toLowerCase

  def apply(s: State[Char]): Try[String] = 
    var idx = 0
    val sb: StringBuilder = new StringBuilder
    for(c <- this.text) {
      s.next() match {
        case Success(data) =>
          val dataChar = if (caseSensitive) data else data.toLower
          if (c != dataChar) {
            return s.trap(s"Expect $c of $text [$idx] (case sensitive $caseSensitive) at ${s.status} but get $data")
          }
          idx += 1
          sb += data
        case Failure(error) =>
          return Failure(error)
      }
    }
    Success(sb.toString())

object Text:
  def apply(text: String, caseSensitive: Boolean): Text = new Text(text, caseSensitive)
  def apply(text: String): Text = new Text(text, true)
```


