## Peppa PEG Introduction

Writing a parser is a lot of fun, especially writing a [PEG](https://en.wikipedia.org/wiki/Parsing_expression_grammar) parser in ANSI C, e.g. [Peppa PEG](https://github.com/soasme/PeppaPEG). In case you are unfamiliar with parsing at all, this is a [good introduction post](https://tomassetti.me/guide-parsing-algorithms-terminology/).

## The Principles of Peppa PEG

* Fast. The parser should parse a given input very fast. When starting implementing Peppa PEG, I chose C because it's the fastest comparing to other languages.
* Least Surprise. The PEG grammar is designed with considering of not looking "odd" and self-explanatory.
* Human-Readable Errors. The parser should generate meaningful errors and help both language designers and users quickly identifying the root cause.

## Understanding Cutting Point

The concept of "cut" should be familiar by whom writes code in [Prolog Programming Language](https://en.wikipedia.org/wiki/Cut_(logic_programming)). This is not a "conventional" PEG feature but has been extended through
some papers, such as [Cut points in PEG, Extended Abstract](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.661.4168&rep=rep1&type=pdf) (Frankly speaking, I tried but never fully understood those mathematical symbols). It also exists in [Python PEG Parser](https://www.python.org/dev/peps/pep-0617/#id9). You can see some discussions in the [wild](https://news.ycombinator.com/item?id=20502032). I also like the discussion in [this issue](https://github.com/we-like-parsers/pegen_experiments/issues/49).

A cutting point is meaningful when among the sequence, as you will most likely see rules like `array = "[" @cut arr_elem "]";`.
It's especially useful when multiple sequences are in an ordered choice, such as `value = "[" @cut arr_elem "]" / "{" @cut obj_elem "}" / num;`.
More often, we break big rules into some small rules, such as `array = "[" @cut arr_elem "]";`, `object = "{" @cut obj_elem "}"`, and `value = array / object / num`. In this case, `@cut` still commits to the choice alternative when failure occurs.
A cutting point as a standalone rule is meaningless, as you won't see a PEG rule like `rule = @cut;`; it's a syntactically valid rule although Peppa PEG will refuse to apply it.

Internally, expression `@cut` always succeeds and updates a local state, e.g. set `frame->cut = true`.
The scope of `@cut` is limited to only one single frame in the stack, e.g. the "parent" sequence where `@cut` resides. 

An error will propagate to the top and crash the whole parse when a failure frame with cut tripped is popped from the stack.
A special case is made when `@cut` meets negative. Say expression `!("[" @cut arr_elem "]")`, when a CutError is raised, we know the lookahead match is definitely failed, so it will recover the error propagation.

## Python PEG Parser v/s Peppa PEG

I like Python PEG Parser code. The code is easy to understand and maintain. It's helpful to compare Python PEG Parser v/s Peppa PEG a little bit.

The proposal of shifting from the Python old LL parser to the PEG parser is published as [PEP-0617](https://www.python.org/dev/peps/pep-0617/). Guido's [PEG Parsers](https://medium.com/@gvanrossum_83706/peg-parsers-7ed72462f97c) series is helpful for understanding the shifting.

The Python Parser C source code ([cpython/Parser/parser.c](https://raw.githubusercontent.com/python/cpython/main/Parser/parser.c)) is generated from [Python Grammar](https://docs.python.org/3.11/reference/grammar.html) file and is for parsing Python source code to AST (not CST). Here lists some interesting implementation details:

* An embedded tool in Python repo called "pegen" produces C source code for Python Parser. See [pegen](https://github.com/python/cpython/tree/main/Tools/peg_generator). Peppa PEG does not have a utility similar to "pegen" for producing "C" code. Peppa PEG produces a runtime `P4_Grammar` object that holds all grammar rules. The main consideration here is Peppa PEG wants to be a generic PEG parser without an extra C codegen step. The downside is Peppa PEG needs to bootstrap a PEG Parser before parsing.
* Python Parser C code does not include tokenizing process. This is why you don't see some definitions like `NAME`, `INDENT` in the Python Grammar file. I think it's for a historical reason - the old tokenizing code is mature and has no need to be replaced. See [Tokens](https://github.com/python/cpython/blob/main/Parser/token.c), [Tokenizer](https://github.com/python/cpython/blob/main/Parser/tokenizer.c), 
* Despite the large file size (>1MB), the code isn't hard to read. Each function is for matching a PEG expression and has a similar logic:
  1. If the parser is tainted with an error during the middle of any parsing step, fail fast and return no AST node (Same in Peppa PEG).
  2. For sub-expressions in the PEG expression, attempts to get all of the corresponding AST nodes (Same in Peppa PEG).
  3. Return a new AST node by wrapping all the gathered AST nodes. Peppa PEG produces a Parse Tree (CST), not AST. This gives the user power to traverse/manipulate the tree. On the other hand, It makes sense for Python PEG Parser to skip the CST step for a performance reason.

## Use Case of Peppa PEG

* Develop a code linter.
* Develop a static analysis tool.
* Write a parser for once and expose the functions in many languages through ABI.
* Write a DSL. It can even work on tiny embedded devices since Peppa PEG is in ANSI C (C89).