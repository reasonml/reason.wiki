_As this section grows bigger, we'll organize this into a dedicated docs page._

# OCaml <-> Reason conversion tricks
While learning the Reason syntax, it's handy to be able to write snippets of OCaml code and see the Reason equivalent. We have such browser extension: https://github.com/rickyvetter/reason-tools.

If you prefer staying in the terminal, the snippet below does this:

```sh
refmt -use-stdin true -parse ml -print re -is-interface-pp false
```
This translates to: "take from stdin the OCaml code and print as Reason; additionally, the code isn't an interface (`.mli`/`.rei`)".

If you're on OS X, here are two aliases you can put in your .bashrc or .zshrc or such:

```sh
# converts ocaml code into reason
`alias mlre="pbpaste | refmt -use-stdin true -parse ml -print re -is-interface-pp false | pbcopy"`
# converts reason code into ocaml
`alias reml="pbpaste | refmt -use-stdin true -parse re -print ml -is-interface-pp false | pbcopy"`
```
They'll take your code from the clipboard, convert it, and paste it back into your clipboard!

# How do I print arbitrary data structures?
If you come from e.g. JavaScript, you'd be used to `console.log(anythingHere)`. Within the type system of OCaml, this is harder to achieve. You can't simply do `print_endline anythingHere`; rather, you'd need to, in the worst case, craft your own printing functions. The [standard library](http://caml.inria.fr/pub/docs/manual-ocaml/libref/Pervasives.html#7_Outputfunctionsonstandardoutput) provides a few often used ones.

Alternatively, you can use the [ppx_show](https://github.com/diml/ppx_show) macro to have printing functions generated for you.

Finally, better printing facilities are coming in the form of "modular implicit" (for the curious ones, it's akin to Haskell's type classes).

# Does library ___ work with Reason?
Reason's syntactic transform is a fork of the official OCaml syntax. It therefore has the same amount of "power". Theoretically, any existing OCaml library should work with reason. You can have both OCaml and Reason files in the same project. Naturally, you'd have to make small modifications to some build steps, but Reason is technically a very thin superset of OCaml!

# Why is there a `+` for adding ints and `+.` for adding floats, etc.?
To make `+` work polymorphically (on both int and float), without hacks, is quite hard in a type system. This is the same reason why polymorphic printing (outlined above) is also hard. Again, support is coming soon in the form of modular implicit (aka you'll have your `1 + 1` and `1.1 + 1.2`!)