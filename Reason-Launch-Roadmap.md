Here is a rough roadmap of deliverables, in order of priorities.
The first milestone is getting numbers 1-5 to a point where we can open source `Reason`. It would be best if we could also open source with numbers 6, 7, 8, but that will be tough (we should try anyways). All of this is flexible if anyone comes up with new ideas for deliverables/priorities.
 
  1. Core syntax that is familiar to newcomers, yet still ML and works with all ppx extensions.
  2. Great editor support using Merlin and new Merlin Reader abstraction (Emacs, Vim, Atom)
  3. Line wrapping source formatter which integrates into the editors.
  4. Syntax auto-upgrade utility for existing OCaml projects.
  5. Custom top level that parses and prints this new syntax (rtop).
  6. Sandboxed project building for local development.
  7. Namespacing feature for that build system using module-aliases is the default and requires zero effort. If your package is named `myPackage`, then its inner modules are available as `MyPackage.InnerModule`. See `CommonML` (https://github.com/jordwalke/CommonML) for example.
  8. Top-down mode of building for said build-system (Jane Street Style) that works with sandboxes, and eventually will work with linking between sandboxes (implement the following workflow on whatever technology we have to https://gist.github.com/jordwalke/1fc84ab21b2d34bd5122). The symlink feature could be built later if we initially provide a way to simulate it with `rsync` or something.
  10. A unified interface to all of this via the most popular package description format today (package.json which could auto-convert to the opam format).
  11. Ability to place arbitrary git URIs as dependencies. Decentralized package management. (npm allows git urls + hashes but totally bypasses constraint solver - the best solution would do both)
  12. Ability to "lock" versions for the sake of deployment (enforce deterministic resolution over time (`npm shrinkwrap` for example)).
  13. Everything built with this build system has one-click debugger support that just works, and loads up the debugger (ocamldebug or gdb) with all the right module paths/module names so that source can be previewed and stepped through. Zero config needed.
  14. Everything built with this build system has one-click support for loading up the top level with all the dependencies loaded and all the internal modules loaded up. Zero config needed.
  15. Everything built with this build system has one-click support for compiling to JS with source maps.
  16. Merely choosing a standard library for certain core data structures (containers/lists etc).
  17. Creating/enforcing common artifacts description (like the .install file) that also most contain docs, merlin autocomplete.
  18. If any project adopts the Reason front-end experience, all of these conventions are the default and projects have uniformity. If you depend on a library, you are *guaranteed* that you have their docs, source and autocomplete in a place where the tooling can automatically discover them. Everything should "just work".
