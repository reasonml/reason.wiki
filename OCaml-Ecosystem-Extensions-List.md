The OCaml community frequently uses file extension to distinguish between types of source, artifacts, metadata, etc. This README documents them and is intended to be newcomer-friendly. Feel free to contribute!

## Prior Knowledge
Some terms come back often in the following explanations.
(TODO: better explanation for all these. Feel free to modify this page directly!)

- AST: Abstract Syntax Tree. The data structure coming from the source code, that the compiler operates on.
- Bytecode: interpreter mode (TODO).
- Linking: the step where the compiler takes many intermediate built result files and assemble them together. E.g. linking A with B, because A's original source file referred to B.
- Native: runs on bare metal assembly instructions of the platform in question.
- Object file: TODO.

## The List

_TODO: every item here needs a fuller explanation._

**Official**

| Ext | Description |
| ------------- | ------------- |
| a | See `cmxa`. |
| annot | Deprecated. See `cmt`. |
| cma | "Library" file. It's an archive that contains the bytecode compilation result (`cmo`s). Handy for sharing. |
| cmi | The result file compiled from the interface file (`mli`). |
| cmo | bytecode object (compiled module object-code)|
| cmt | Typed source file output (AST), generated from the compiler's `-bin-annot` (binary annotation) flag. Tools like [Merlin](https://github.com/the-lambda-church/merlin) and [ocp-index] (https://github.com/OCamlPro/ocp-index) use these files for code analysis. |
| cmti | `cmt`, but for interface files. |
| cmx | Contains extra info for linking and cross-modules optimizations. |
| cmxa | like `cma`, but from native compilation. Always together with an `.a` file. Holds `cmx`/`o` files. |
| cmxs | `cmxa`, but for native dynamic linking using the `Dynlink` module. |
| ml | OCaml source file.|
| mli | OCaml interface (aka signature) file, that specifies nothing but the types of some (or all) of the corresponding `ml` file's values. Usually, during compilation, if `foo.ml` is provided but `foo.mli` isn't found, the latter will be automatically generated from the former. |
| mll | [ocamllex](http://caml.inria.fr/pub/docs/manual-ocaml/lexyacc.html) lexical analyzer definition file. |
| mly | [ocamlyacc](http://caml.inria.fr/pub/docs/manual-ocaml/lexyacc.html) parser generator definition file file. |
| o | Compiled native object file of the source file. |
| out | Somewhat conventional name/extension for the final output, produced by ocamlc/ocamlopt (e.g. `ocamlc -o myExecutable.out`), no special meaning (like C).|
| s/S | Assembly language output if `-S` compilation flag is specified (TODO). |

**Ecosystem**

| Ext | Description |
| ------------- | ------------- |
| atd | [Atgen](https://github.com/mjambon/atdgen) files, one of the libraries that helps generate [Yojson](http://mjambon.com/yojson.html) boilerplate code. [Here's](https://github.com/mjambon/atdgen/blob/22cbc176445bfe278727293d0ffb6822f7fef8a1/example/format_v1.atd) an example. |
| cmj | [BuckleScript](http://bloomberg.github.io/bucklescript/How-to-adapt-your-build-system.html) intermediate files. |
| mldylib | Ocaml plugin (cma and cmxs). |
| mliv | Batteries-specific files for some [custom preprocessing](https://github.com/ocaml-batteries-team/batteries-included/blob/f019927b9503ec65ef816f02315de78d4bae3481/src/batArray.mliv). |
| mllib | Ocaml library (`cma` and `cmxa`). |
| mlpack | Ocaml package (`cmo` built with the `-pack` flag). |
| mlpp | [Extlib](https://github.com/ygrek/ocaml-extlib)-specific files for some [custom preprocessing](https://github.com/ygrek/ocaml-extlib/blob/cfb741eae6402918f6b2d716304f2e6418e23829/src/extHashtbl.mlpp). |
| mltop | [OCamlbuild top-level file](https://shonkychef.wordpress.com/2009/07/28/making-an-ocaml-toplevel-with-ocamlbuild/), used by OCamlbuild to generate a `.top` file. |
| odocl | OCaml documentation file. |
| re |[Reason](https://github.com/facebook/Reason/) source file. The equivalent of `ml` for Reason.|
| rei |[Reason](https://github.com/facebook/Reason/) interface file. The equivalent of `mli` for Reason.|

## References
- http://stackoverflow.com/questions/25422560/what-are-all-these-cma-z-files-and-when-we-need-them
- https://realworldocaml.org/v1/en/html/the-compiler-backend-byte-code-and-native-code.html#summarizing-the-file-extensions
- https://ocaml.org/learn/tutorials/ocamlbuild/Special_files.html
- http://stackoverflow.com/questions/8630599/is-there-a-reason-to-retain-cmo-or-only-cma
