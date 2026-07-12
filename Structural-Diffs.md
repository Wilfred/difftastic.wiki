https://www.monperrus.net/martin/tree-differencing also has a good overview of tools available in this space.

### Tree Diffs

Most tree diff implementations focus on XML, and there's a great
overview of techniques [in this blog
post](http://useless-factor.blogspot.com/2008/01/matching-diffing-and-merging-xml.html). Daniel Ehrenberg also has an expanded 7-page PDF of his blog post, which I've mirrored [here](https://github.com/Wilfred/difftastic/files/7826933/14482474-XML-diff-survey.pdf) (the storage service says the PDF is under a "Attribution Non-Commercial (BY-NC)" license).

A Jane Street intern built a tree differ using [an A* algorithm](https://thume.ca/2017/06/17/tree-diffing/).
This compares two s-expressions and builds a minimal new one with the new section marked with `:date-switch`.

(Jane Street also has [patdiff](https://github.com/janestreet/patdiff), but that
seems to be a line-oriented diff with some whitespace/integer display polish. It doesn't understand that
e.g. whitespace in `"foo "` is meaningful).

### JSON diff

[json-diff](https://github.com/andreyvit/json-diff) provides a proper
structural diff for JSON files.

### graphtage

[graphtage](https://blog.trailofbits.com/2020/08/28/graphtage/)
compares structured data by parsing into a generic file format, then
displaying a diff. It finds the optimal edit sequence, and even allows
things like diffing JSON against YAML.

### Lisp diffs

[sdiff](https://fosdem.org/2021/schedule/event/sexpressiondiff/) and
[diff-sexp](https://web.archive.org/web/20160320134909/https://foldr.org/~michaelw/log/programming/lisp/diff-sexp)
explore s-expression oriented diffs.

[Autochrome](https://fazzone.github.io/autochrome.html) is a structural diff for Clojure, using Dijkstra pathfinding. It does not track moves.

### psydiff/ydiff

[psydiff](https://github.com/yinwang0/psydiff) and [ydiff](https://github.com/yinwang0/ydiff) apply structural diffing to Python and Lisp
respectively, and output an HTML page of the result. They consider ASTs excluding comments.

### diffsitter

[diffsitter](https://github.com/afnanenayet/diffsitter) uses tree sitter for parsing, then runs longest-common-subsequence on the leaves of the tree.

### Type Safe Generic Differencing

https://victorcmiraldo.github.io/data/MiraldoPhD.pdf (handles merging as well as diffing). Source referenced in the paper is https://github.com/VictorCMiraldo/hdiff/tree/v0.0.5 .

Victor has also published [An Efficient Algorithm for Type-Safe Structural Diffing](https://victorcmiraldo.github.io/data/icfp2019.pdf) in ICFP 2019.

### Concise, Type-Safe, and Efficient Structural Diffing

PLDI 2021: https://dl.acm.org/doi/10.1145/3453483.3454052

### GumTree

Builds a tree structure and diffs it for several programming languages: https://github.com/GumTreeDiff/gumtree. Focuses on unordered tree diffing.

### SQLGlot: AST Diff

Implements full tree diffing and even defines a nice library API for consuming it.

https://github.com/tobymao/sqlglot#ast-diff
https://github.com/tobymao/sqlglot/blob/main/posts/sql_diff.md