# Functional Programming Concepts in ExpEval

This document provides a thorough analysis of the functional programming concepts implemented in the `expeval` project (a Functional Expression Evaluator).

---

## 1. Algebraic Data Types (ADTs)

### Concept Definition
**Algebraic Data Types** allow us to define complex data structures by combining other types.
-   **Sum Types**: Represent a choice (A OR B).
-   **Product Types**: Represent a combination (A AND B).
-   **Recursive Types**: Types that refer to themselves.

### Code Evidence (`app/Main.hs`)
```haskell
data Expr
  = Num Double                    -- Constructor 1
  | Var                           -- Constructor 2
  | Add Expr Expr                 -- Constructor 3 (Recursive)
  | Sub Expr Expr
  | Deriv Expr Expr               -- Constructor N
  | Integral Expr Expr Expr
  deriving (Show, Eq)
```

### Detailed Analysis
-   **Recursive Sum Type**: `Expr` is the core data structure representing the Abstract Syntax Tree (AST).
    -   It is a **Sum Type** because an expression can be a `Num` OR a `Var` OR an `Add`, etc.
    -   It is **Recursive** because constructors like `Add Expr Expr` contain `Expr` themselves. This allows representing nested expressions like `(1 + (2 * 3))` naturally as a tree: `Add (Num 1) (Mul (Num 2) (Num 3))`.
-   **Why it's used**: This is the standard functional way to represent language syntax. It guarantees that any valid `Expr` falls into one of these specific categories, making it easy to process using pattern matching.

---

## 2. Monads

### Concept Definition
A **Monad** is an abstraction for sequencing computations that involve some "context" (like failure, state, or side effects). It defines `return` (inject value into context) and `>>=` (bind: chain computations).

### Code Evidence 1: The Custom `Parser` Monad (`app/Main.hs`)
```haskell
newtype Parser a = Parser { runParser :: String -> Maybe (a, String) }

instance Monad Parser where
  (Parser p) >>= f = Parser $ \input -> do
    (x, rest) <- p input    -- Run the first parser
    runParser (f x) rest    -- Run the second parser with the remaining input
  return = pure
```

### Detailed Analysis
-   **The Context**: The `Parser` monad manages the **state of the input string** and **potential failure** (`Maybe`).
-   **How it works**:
    -   The `>>=` operator handles the plumbing of passing the `rest` string from one parser to the next.
    -   If `p input` returns `Nothing` (failure), the whole chain fails (because of the `do` notation on `Maybe`).
    -   If it succeeds, the result `x` is passed to function `f`, which produces the next parser.
-   **Why it's used**: It allows writing parsers that look like imperative code but are purely functional.
    ```haskell
    funcP = do
      fname <- identP
      charP '('
      a <- expr
      ...
    ```
    Without the Monad, we would have to manually thread the string state: `let (fname, s1) = identP input; let (_, s2) = charP '(' s1; ...`.

### Code Evidence 2: The `IO` Monad (`app/Main.hs`)
```haskell
repl :: IO ()
repl = do
  putStr "expr> "
  line <- getLine
  case line of ...
```

### Detailed Analysis
-   **The Context**: Interaction with the outside world (Input/Output).
-   **Why it's used**: To build the REPL (Read-Eval-Print Loop). It sequences printing the prompt, reading the user input, and printing the result.

---

## 3. Higher-Order Functions (HOF)

### Concept Definition
A **Higher-Order Function** is a function that takes other functions as arguments or returns them.

### Code Evidence 1: Parser Combinators (`app/Main.hs`)
```haskell
satisfy :: (Char -> Bool) -> Parser Char
satisfy f = Parser $ \case
  (x:xs) | f x -> Just (x,xs)
  _            -> Nothing
```

### Detailed Analysis
-   **Taking a Function**: `satisfy` takes a predicate function `f :: (Char -> Bool)`.
-   **Returning a Function**: It returns a `Parser Char`, which is essentially a wrapper around a function `String -> Maybe (Char, String)`.
-   **Usage**: `charP c = satisfy (== c)`. Here, `(== c)` is a function passed to `satisfy`. This allows creating parsers for any condition (digits, letters, specific symbols) using a single generic function.

### Code Evidence 2: Operator Chaining (`app/Main.hs`)
```haskell
chainl1 :: Parser a -> Parser (a -> a -> a) -> Parser a
```

### Detailed Analysis
-   **Taking a Function (Wrapped)**: The second argument is `Parser (a -> a -> a)`. This is a parser that, when successful, returns a **binary function** (like `Add` or `Mul`).
-   **Why it's used**: To handle operator precedence and associativity. It parses a term, then looks for an operator. If found, it uses the returned function (e.g., `Add`) to combine the terms.

### Code Evidence 3: Fold (`app/Main.hs`)
```haskell
foldl accumulate (Right 0.0) indices
```

### Detailed Analysis
-   **The HOF**: `foldl` (fold left).
-   **The Argument**: `accumulate` is a function `(Either String Double -> Int -> Either String Double)`.
-   **Why it's used**: To sum up the areas of slices in the Simpson's rule integration. It reduces a list of indices into a single result value.

---

## 4. Pattern Matching

### Concept Definition
**Pattern Matching** allows checking a value against a structure and extracting its components.

### Code Evidence (`app/Main.hs`)
```haskell
evalAt :: Expr -> Double -> Result
evalAt e xv = case e of
  Num n -> Value n
  Var -> Value xv
  Add a b -> bin (+) a b
  Deriv f p -> ...
```

### Detailed Analysis
-   **Deconstruction**: The `case e of` block checks which constructor of `Expr` was used.
    -   `Add a b`: Matches if `e` is an addition. It extracts the two sub-expressions into variables `a` and `b`.
-   **Control Flow**: This replaces a massive `if (e instanceof Add) ... else if ...` block. It ensures that every possible type of expression is handled.

---

## 5. Recursion

### Concept Definition
**Recursion** is defining a function in terms of itself. It is the primary mechanism for looping and processing recursive data structures (like trees).

### Code Evidence (`app/Main.hs`)
```haskell
evalAt :: Expr -> Double -> Result
...
  Div a b ->
    case evalAt b xv of   -- Recursive call 1
      Value 0 -> Error "..."
      Value n ->
        case evalAt a xv of -- Recursive call 2
          Value m -> Value (m / n)
```

### Detailed Analysis
-   **Tree Traversal**: `evalAt` is a recursive function that traverses the AST.
-   **How it works**: To evaluate `Div a b` (division), it must first recursively evaluate `b` and `a`. The base cases are `Num n` (returns a value) and `Var` (returns the substituted value).
-   **Why it's used**: Since `Expr` is a recursive data type, the natural way to process it is with a recursive function.

---

## 6. Currying and Partial Application

### Concept Definition
-   **Currying**: Functions take one argument at a time.
-   **Partial Application**: Calling a function with fewer arguments than it expects returns a new function.

### Code Evidence (`app/Main.hs`)
```haskell
charP :: Char -> Parser Char
charP = satisfy . (==)
```

### Detailed Analysis
-   **Partial Application**: `(==)` takes two arguments. `(== c)` (implied here) applies the first argument, returning a function `Char -> Bool`.
-   **Function Composition**: The `.` operator composes `satisfy` with `(==)`.
    -   `charP c` is equivalent to `satisfy (\x -> x == c)`.
    -   This concise style is possible because of currying.

---

## 7. Lambda Functions

### Concept Definition
**Lambda Functions** are anonymous functions defined inline.

### Code Evidence (`app/Main.hs`)
```haskell
instance Functor Parser where
  fmap f (Parser p) = Parser $ \input -> do ...
```

### Detailed Analysis
-   **The Lambda**: `\input -> ...`
-   **Why it's used**: We need to define the behavior of the new `Parser`. Since `Parser` wraps a function `String -> ...`, we use a lambda to define that function body right where we need it, without naming it.
