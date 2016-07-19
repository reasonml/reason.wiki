_As this section grows bigger, we'll organize this into a dedicated docs page._

# OCaml <-> Reason conversion tricks
While learning the Reason syntax, it's handy do be able to write snippets of OCaml code and see the Reason equivalent. The snippet below does this:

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