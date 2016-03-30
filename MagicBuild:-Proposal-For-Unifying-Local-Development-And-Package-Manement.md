"MagicBuild" is a specification for a local development workflow that could be implemented on top of any pacakge manager that allows directory based "sandboxed" installations of your dependencies' source files.

This proposal demonstrates how, if `opam` introduced three new commands, then a fourth command `magic-build` could implement the `MagicBuild` spec on top of `opam`. The `magic-build` command may also work on top of any other package manager that allows commands equivalent to the three proposed new `opam` commands. 

This proposal doesn't dive into the actual namespacing features of the proposed `magic-build` command, but those are fairly intuitive. You may see Jenga's custom namespacing rules or [CommonML](https://github.com/jordwalke/commonml) which implements nearly the same namespaced build conventions.

```
+--------------------------------------------------------------------------------+
| opam installhere : Installs dependency sources from opam file into directory   |
| opam link : Links one dependency's source to another place on disk. irectory   |
| opam build-one : Builds one package from source (used by magic-build)          |
| magic-build : Proposed custom namespacing build on top of local OPAM sandbox.  |
+--------------------------------------------------------------------------------+


git clone https://github.com/jordwalke/MyApp
cd MyApp
ls

            MyApp (CWD)
             ├── opam
             └── src/
                 ├── myApp.mli
                 ├── myApp.ml
                 └── util/
                     └── util.ml

cat opam
    
            opam-version: "1.2"
            can-be-symlinked:   true
            build:   [make "build --dest-dir=%{build-dest}"]
            install: [make "install-lib" "BINDIR=%{bin}%"]
            remove:  ["ocamlfind" "remove" "js_of_ocaml"]
            depends: [
              "YourProject"
              "CommonUtility"
            ]
            available: [ ocaml-version >= "4.00.0" ]

# Install the sources
opam installhere
ls

            MyApp (CWD)
             ├── sources
             │   ├── YourProject
             │   │    ├── opam
             │   │    └── src/
             │   │        ├── yourProject.ml
             │   │        └── util.ml
             │   └── CommonUtility
             │        ├── opam
             │        └── src/
             │            ├── commonUtility.ml
             │            └── util.ml
             ├── opam
             └── src/
                 ├── myApp.mli
                 ├── myApp.ml
                 └── util.ml


opam link CommonUtility ~/some/other/place/CommonUtility

# Now see that CommonUtility now points to another location
ls

            MyApp (CWD)
             ├── sources
             │   ├── YourProject
             │   │    ├── opam
             │   │    └── src/
             │   │        ├── yourProject.ml
             │   │        └── util.ml
             │   └── CommonUtility ----> ~/some/other/place/CommonUtility
             │
             ├── opam
             └── src/
                 ├── myApp.mli
                 ├── myApp.ml
                 └── util.ml

# Run the magic-build command which does namespaced builds, on top of opam.
# -------------------------------------------------------------------------
# - Suppose that each dependency *also* marks can-be-symlinked in their opam file.
# and properly uses the `%{build-dest}` config.
# - magic-build will traverse the dependency sources and compile (as much as possible) into
# its own private _build direcotry output.
# - Dependencies that can be symlinked leave no artifacts in the source directories
#    which is really good because multiple apps can link to the same physical source
#    directory.
# - The compiler flags can be applied to compilation of all symlinked dependencies without
#    worrying about my artifacts messing up some other app.
# - magic-build may invoke `opam build-one` for each package, or it may chose to incorporate
#   building one package into the main, monolithic build process if that package conforms to
#   the magic-build spec.
magic-build -g --inline=100 --keep-locs
ls
            MyApp (CWD)
             ├── _build/
             │   ├── MyApp
             │   │    ├── myApp.exe
             │   │    └── src/
             │   │        ├── myApp.cmo
             │   │        ├── myApp.cmi
             │   │        └── util.cmo
             │   ├── YourProject
             │   │    └── src/
             │   │        ├── yourProject.cmo
             │   │        └── util.cmo
             │   └── CommonUtility
             │        └── src/
             │            ├── commonUtility.cmo
             │            └── util.cmo
             │
             ├── sources
             │   ├── YourProject
             │   │    ├── opam
             │   │    └── src/
             │   │        ├── yourProject.ml
             │   │        └── util.ml
             │   └── CommonUtility ----> ~/some/other/place/CommonUtility
             │
             ├── opam
             └── src/
                 ├── myApp.mli
                 ├── myApp.ml
                 └── util.ml

# Now suppose there's another project called YourApp, already cloned in ~/YourApp
# We can now have both `MyApp` and `YourApp` linking to `CommonUtility`.
pushd ~/YourApp/
opam link CommonUtility ~/some/other/place/CommonUtility
# Now go back to MyApp
# We can rebuild with whatever flags we want and don't pollute YourApp's artifacts.
popd

# Dirty one file in the symlinked package.
touch sources/CommonUtility/src/util.ml
# We rerun magic-build and the single dirty module in our dependency is rebuilt
# for `MyApp` but NOT `YourApp`.
magic-build

# CLEANING THE BUILD iS TRIVIAL!
rm -r _build

# CLEANING UP THE SANDBOX IS JUST AS EASY.
rm -r sources

# From OPAM's perspective, it's as if we never existed.
```