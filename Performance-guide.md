[Beginnings of a guide on writing speed/space-efficient Scheme code.]

=== Inline procedures

Advanced Scheme compilers can remove unnecessary procedure calls by automatically inlining the body of the callee into the caller.

Chez Scheme, Ikarus and Loko Scheme implement a particular inlining algorithm known as CP0 (compiler pass zero). Passing a Scheme expression to `expand/optimize` in these implementations will show the optimized version of the code.

The Gambit Scheme compiler (`gsc`) inlines lambdas. The optimized code can be viewed by running `gsc -expansion inlining.scm`.

=== Numerical code

R6RS has standard procedures for performing arithmetic only on fixnums (fixed-width integers that fit in a CPU register).

=== Lists and vectors

Lists have O(n) lookup time, vectors have O(1).

Lists have O(1) cons time, vectors have O(n).

Reversing a list destructively is not always faster than a non-destructive `reverse`.

=== Strings and ports

The string representation used by a particular Scheme implementation impacts whether `string-ref` or string ports are a faster way to loop over the characters in a string.