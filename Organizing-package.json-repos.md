This document describes how we use `package.json` spec to support `npm`, `opam`, and other packages so that they all work together. (Please liberally edit this as you have better ideas):

## *Using* `Reason` via `npm`.

To get started quickly, just follow the `README` for the [https://github.com/reasonml/ExampleProject](ExampleProject). The rest of this document focuses on how to publish packages to `npm`, and dives deeper into some of the utilities used to do so, and are not specific to any particular example project/scaffolding.


## Publishing And Maintaining:

To support the ability to update existing `package.json` packages, while simultaneously supporting version range constraints, we use a layer of indirection:

### Layer One: The `npm` definition of `package-name`.
- In order to support version range constraints, yet still be able to push updates to a specific package version after it's been published, we need to publish a thin package definition to `npm` which simply points to the actual package definition on `github`. The `npm` published package should be named `package-name`.
- The package published to `npm` must include a `"version": "x.y.z"` and `"name": "package-name"` field, and should have exactly one dependency. That one dependency should be named `package-name-actual`. In the `"dependencies"` section you should have `"package-name-actual": "git+ssh://git@github.com/org/repoName.git#x.y.z"` where `x.y.z` matches the version being published to `npm`.

### Layer Two: The "actual" package definition.
- We mentioned that layer one points to that numeric `git` tag corresponding to the published `npm` package version. Suppose that actual implementation lives at `git+ssh://git@github.com/org/repoName.git#x.y.z`. At this second layer's git tag `#x.y.z`, should be the actual implementation which we can push fixes to. This `package-name-actual` should have a `package.json` file that also has version `x.y.z` (matching the git tag), and matching the published `npm` package version. In this *actual* implementation's `package.json`, the `"dependencies"` will specify `npm` packages published to `npm`. *`package-name-actual`* packages shouldn't generally depend on other `git` tags because git tags don't work with version range constraints.

### Motivation for Indirection:

 The first layer of indirection above is so that for a given specific version, we can update the actual implementation (since `npm` won't let you update any packages that have been published). While we're working out the packaging/build scaffolding, we're likely to mess something up and we want to be able to fix existing packages (even minor versions). Simply bumping versions is not going to work because many of the packages that we form are mirrors of OPAM packages and we want the `npm` versions to tightly correspond to their respective versions on OPAM.

### Not Using Indirection:

You could simply eliminate `package-name-actual`, and only have `package-name` and publish versions directly from your repo to `npm`. You don't *need* git tags in that case at all. If you don't have to keep `npm` versions in sync with anything else, this will work fine in the long run (but then you loose the ability to push updates to fix breakages).

## How *You* Would Port OPAM packages.
All of that sounds complex, but OPAM packages will be automatically supported and the two layers of indirection will be automatically set up for you. You don't need to do anything except [submit a small pull request](https://github.com/yunxing/opam-npm#how-to-convert-a-new-pacakge-to-npm-automatically) as described. The first layer will appear under the `npm` scope named `@opam-alpha`, so you'd see things like [@opam-alpha/extlib](https://www.npmjs.com/package/@opam-alpha/extlib) automatically, which has a single dependency `"extlib-actual": "git://github.com/npm-opam/extlib.git#1.7.0"`. When you submit the small pull request, both of those are set up for you and the OPAM package is converted to `package.json` specification.

## Pattern for prebuilt binaries:
(Not everything conforms to this convention, so please fix what you see).
It's probably best to host precompiled binaries on github, not `npm` for many reasons. You often want to add more targets/architectures and cannot force push updates to Github. Also, we *always* want to keep the ability to compile everything from source, on any host you deploy to. Precompiled binaries should be seen as a performance optimization. Initially, we will likely only even precompile and package up a couple of large dependencies.

To precompile a binary version of a package, you should follow the same convention of hosting the "actual" package `package-name-actual` using a git tag, but append an extra designator to mark it as binary/precompiled `github.com/org/repoName.git#x.y.z-bin`. Typically no package should depend on the precompiled binary, because you may wish to add several different designators for architecture/OS (`github.com/org/repoName.git#x.y.z-linux-x86`). So how then do you actually use these binaries if *nothing* depends on them. The answer is to use the `npm` "shrinkwrap" approach to tell `npm` ("hey look, I know you're going to resolve to `package-name.x.y.z` published to `npm`, but instead I want you to force the resolution to `git+ssh://git@github.com/org/repoName.git#x.y.z-linux-x86`). `npm` allows you to do this by generating a `shrinkwrap.json` file using the `npm shrinkwrap` command and then editing the packages you want to override. We need to test, document, and create some utilities for performing this easily. All new project scaffolding should come with a `shrinkwrap.json` that gets the user up and running quickly. 

## Notable packages, `npm` scopes, and github orgs.

There's a bunch of orgs set up to make this work. Here's a list of the `Reason` ecosystem orgs and how they relate to packaging (if at all):


- [`github.com/facebook/reason`](github.com/facebook/reason) - Where the main source for `Reason` lives.
- [`github.com/reasonml`](github.com/reasonml) - Where critical tools are being developed for `Reason` (such as `rebel` the build system powered by `Jenga`).
- [`https://www.npmjs.com/~opam-alpha`](npmjs.com/~opam-alpha) - The `npm` `scope` (which is like an org) containing all the automatically created first indirection layers for mirrored OPAM packages.
- [`github.com/npm-opam`](github.com/npm-opam) - Where the second layer of `package.json` indirection is automatically set up for mirrored OPAM packages.
- [`npmjs.com/package/reason`](https://www.npmjs.com/package/reason) The (eventual) published `npm` package for `Reason`. It is not yet active. When we depend on `Reason` in our `package.json` files, we currently specify `git+ssh://git@github.com/facebook/reason.git` which always depends on the `master` branch, but very soon, we'll start depending on the `npm` `reason` at specific versions.

### Utilities:

- [`github.com/reasonml/dependency-env`](https://github.com/reasonml/dependency-env) - Utility to use in `package.json` scripts so that your environment is initialized with all the important stuff from your dependencies. Almost always prefix every `"scripts"` command like `"eval $(dependencyEnv) && yourScript"`, regardless of if your package was mirrored/ported from OPAM.
- [`github.com/yunxing/nopam`](https://github.com/yunxing/nopam) - Npm/Opam bridge. A utility script to invoke before *building* a package that was ported/mirrored from OPAM. Your `postinstall` script is the equivalent of the OPAM `build` config, so it might look like: `"postinstall": "eval $(dependencyEnv) && nopam && make"`.

All of this is under development and you should use at your own risk.
