# `Reason Project`

"`Reason Project`" is a specification for a local development workflow that could be implemented on top of any package manager that allows directory based "sandboxed" installations of your dependencies' source files.

This proposal doesn't dive into the actual namespacing features of the proposed `magic-build` command, but those are fairly intuitive. You may see Jenga's custom namespacing rules or [CommonML](https://github.com/jordwalke/commonml) which implements nearly the same namespaced build conventions. Instead, this document focuses more on the sandboxing workflow that `Reason Project` will work with/assume.


## Sandbox Features
What are some useful features of sandboxes in general? (Not all of these are mandatory - the more the better)

- A sandbox turns a package into a local development environment for that package. A sandbox locally installs everything that package needs to be built and developed - including any dependency packages/their source code. When you turn a package into a sandbox, that package becomes the "top level package" for the sandbox. When you "build a sandbox", you're just building that top level package.
- A sandbox has no global side effects by nature of it existing (aside from some caches for performance).
- A sandbox is tied to a specific directory - the directory of your top level package. If you delete that directory, you delete that sandbox.
- A sandbox can "link" (symlink perhaps) one/more of its dependencies' source code to another place on disk. Changing the code for that dependency in that other place will allow your sandbox to rebuild, seeing those changes in its dependency.
- A sandbox has its own, `_build` root which contains all builds of all its transitive dependencies, and also its own build artifacts. If you delete the `_build`, you delete all build artifacts. Your local copy of dependencies inside your sandbox do not contain their own `_build` artifacts. This is so that sym links will work.
- All rebuilds of your top level package in your sandbox occur through your sandbox. You would never update some other sandbox or source files in some other place on disk, and as a consequence have your sandbox be rebuilt without you explicitly rebuilding your sandbox from within your sandbox's directory.



## Example WorkFlow
This proposal demonstrates how, if `opam` introduced three new commands, then a fourth command `magic-build` could implement the `Reason Project` spec on top of `opam`. The `magic-build` command may also work on top of any other package manager that allows similar local source sandboxing (`npm`/`bower` for example).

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


## Package Resolution
`opam` and `npm` both satisfy package constraints, but `opam` solves package constraints into "one package version per package name per universe". This is a better default than `npm`'s convention. This allows a new command such as `opam installhere` to install all of the transitive dependencies' source code into a flat list inside a sandbox. However, there's one case where we know we want multiple versions of a particular package - build dependencies. For example, your top level package might depend on `Reason-1.0` as a build dependency, but your dependency might depend on `Reason-1.1` as a build dependency. Because each of these versions of Reason generate ASTs for the same compiler version, and neither adds any runtime behavior/libraries - there should be no conflict. One package uses a slightly different syntax preprocessor than the other. But if we aggressively flatten the build dependencies, two packages that use different syntax preprocessors won't be able to coexist. A solution to this problem is not discussed in this document, but it is an important one and we must have a solution to it.
