Make sure you've followed all the steps to setup your dev environment before continuing: https://github.com/facebook/reason#contributing-to-development.

In some situations Reason might report errors at the top of a file, while the error is actually on a different line. This is caused by the AST not having a correct location for a node.

To see this we can run: 
```
make
./refmt_impl.native --parse re --print ast test.re
```
where test.re has the code that produces the error message at the wrong location. 

Within the printed AST you can see nodes like `Ptyp_constr "int" (test.re[1,0+15]..[1,0+18])` where 
the part between parens is the location of the node. 

The error message will have a location that looks something like `([0,0+-1]..[0,0+-1])`. 

To fix this we need to find the AST node within `src/reason_parser.mly`. Yes, this is a big file - but if you use the AST you should be able to find the location. If not, bug us on Discord. It will probably involve a `mkexp` or `mkpat` without a proper `~loc` attached to it.

As you can see from other parts in the parser, many do have a `~loc` assigned to it. For example

```
| LIDENT jsx_arguments
      {
        (* a (punning) *)
        let loc_lident = mklocation $startpos($1) $endpos($1) in
        [($1, mkexp (Pexp_ident {txt = Lident $1; loc = loc_lident}) ~loc:loc_lident)] @ $2
      }
```
This also what you need to do for the node with the wrong error location.

Once you have changed the correct node to include a proper location: create a PR and give yourself a hug.

A note about PPX
---
In some situations the wrong location might be caused by a PPX extension and you will need to improve that code.
