## Python PEG Parser

The proposal of shifting from Python old LL parser to PEG parser is published as [PEP-0617](https://www.python.org/dev/peps/pep-0617/). Guido's [PEG Parsers](https://medium.com/@gvanrossum_83706/peg-parsers-7ed72462f97c) series is helpful for understanding the shifting.

The Python Parser C source code ([cpython/Parser/parser.c](https://raw.githubusercontent.com/python/cpython/main/Parser/parser.c)) is generated from [Python Grammar](https://docs.python.org/3.11/reference/grammar.html) file and is for parsing Python source code to AST (not CST). Here lists some interesting implementation details:

* An embedded tool in Python repo called "pegen" produces C source code for Python Parser. See [pegen](https://github.com/python/cpython/tree/main/Tools/peg_generator).
* Python Parser C code does not include tokenizing process. This is why you don't see some definitions like `NAME`, `INDENT` in Python Grammar file. I think it's for a historical reason - the old tokenizing code is mature and has no need to be replaced. See [Tokens](https://github.com/python/cpython/blob/main/Parser/token.c), [Tokenizer](https://github.com/python/cpython/blob/main/Parser/tokenizer.c), 
* Despite of the large file size (>1MB), the code isn't hard to read. Each function is for matching a PEG expression and has the similar logic:
  1. If the parser is tainted with an error during the middle of any parsing step, fail fast and return no AST node.
  2. For sub-expressions in the PEG expression, attempts to get all of the corresponding AST nodes.
  3. Return a new AST node by wrapping all the gathered AST nodes.

Python PEG Parser v/s Peppa PEG:

* Peppa PEG does not have a utility similar to "pegen" for producing "C" code. Peppa PEG produces a runtime `P4_Grammar` object that holds all grammar rules. The main consideration here is Peppa PEG wants to be a generic PEG parser without an extra C codegen step. The downside is Peppa PEG needs to bootstrap a PEG Parser before parsing.
* Peppa PEG produces a Parse Tree (CST), not AST. This gives the user power to traverse/manipulate the tree. On the other hand, It makes sense for Python PEG Parser to skip CST step for a performance reason.