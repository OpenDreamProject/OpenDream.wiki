## Introduction
This page intends to provide a high-level overview of how the OpenDream compiler parses DM, generates bytecode, and then executes it. The goal is to give new contributors a general idea of where things are and the general order of execution.

Since OpenDream is still heavily in development, this page does not intend to get too deep into the specific methods and variables being utilized as they are subject to change.

This page expects the reader to have an existing comprehension of DM at an intermediate level or higher. It will not explain DM concepts such as `#define` macros.

For a better and more detailed look at compilers, read the free book that OpenDream was initially based on: [Crafting Interpreters](https://craftinginterpreters.com/contents.html)

## Definitions
- token : A collection of characters and/or punctuation that convey meaningful info (e.g. the text `else` becomes a single `Token` of type `TokenType.DM_Else`).
- lexer : Takes raw text and converts it to tokens.
- parser : Converts a series of tokens into an abstract syntax tree of expressions and statements.
- expression : A piece of code that evaluates to a value (e.g. `5 * 2` is a binary multiplication expression that evaluates to the constant unary expression `10`.
- statement : Typically a var declaration or something that controls flow `(e.g. `if()` or `switch()`).
- abstract syntax tree (AST) : A tree of expressions that constitute the grammar of the language. For example, `isnull(double_me) ? "var foo is null" : double_me * 2` is a ternary expression with branches that include the unary constant string expression `"var foo is null"` and the binary multiplication expression `double_me * 2`. The multiplication expression (`*`) has two unary branches: the `double_me` identifier and the `2` constant integer. All of these branches, linked together, form the abstract syntax tree (AST). For a more in-depth explainer with images, see [Crafting Interpreters chapter 5](https://craftinginterpreters.com/representing-code.html#implementing-syntax-trees).



## Step 0: Setup
First, the user-provided [compiler options](https://github.com/OpenDreamProject/OpenDream/wiki/Compiler-Options) are parsed and any relevant warnings/errors are emitted. The args for `.dme` or `.dm` file(s) to be compiled are passed to the preprocessor.

## Step 1: Preprocessing
Preprocessing is the first step of compiling DM code. `DMPreprocessor` handles any `#define` macros that were provided as compiler options then begins preprocessing files specified in `#include` statements. One file at a time, `DMPreprocessorLexer` takes the raw text of the file and roughly tokenizes it just enough for the preprocessor's needs. These tokens are less precise and some simply store text that are later lexed into more-specific tokens (see Step 2). 

`DMPreprocessor` then enumerates these tokens and handles any directives such as `#if`. This involves taking the list of tokens on that line of code and passing them to `DMPreprocessorParser` for parsing and evaluation. `DMPreprocessorParser` exists separately from the main `DMParser` due to the preprocessor's different behaviors and simplicity.

Once all included files have had their directives lexed and parsed by `DMPreprocessor`, the compiler moves on to a thorough lexing of the entire code.

## Step 2: Lexing
`DMLexer` takes a list of tokens from the preprocessor; these types usually have a `TokenType.DM_Preproc_` prefix. The lexer essentially iterates over all of the preprocessor tokens with a giant `switch()` statement. For example, a `TokenType.DM_Preproc_Punctuator` token containing the text `==` creates a new `TokenType.DM_EqualsEquals` token. This entire phase is straightforward and simple.

## Step 3: Parsing