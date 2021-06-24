## Tree Diffs

Most tree diff implementations focus on XML, and there's a great
overview of techniques [in this blog
post](http://useless-factor.blogspot.com/2008/01/matching-diffing-and-merging-xml.html).

Jane Street's [patdiff](https://github.com/janestreet/patdiff)
implements a tree diff, using [an A* algorithm](https://thume.ca/2017/06/17/tree-diffing/).

### prettydiff

[prettydiff](https://github.com/romankoblov/prettydiff) does really
well out of the box with the sample files here. It implements LCS on words.

### wu-diff

[wu-diff](https://crates.io/crates/wu-diff) doesn't have much
documentation, but it gives the same results as other LCS
implementations in Rust.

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

[Autochrome](https://fazzone.github.io/autochrome.html) is a structural diff for Clojure, using Dijkstra pathfinding. 