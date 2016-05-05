
## Sandbox Features
What are some useful features of sandboxes in general? (Not all of these are mandatory - the more the better)

- A sandbox turns a package into a local development environment for that package. A sandbox locally installs everything that package needs to be built and developed - including any dependency packages/their source code. When you turn a package into a sandbox, that package becomes the "top level package" for the sandbox. When you "build a sandbox", you're just building that top level package.
- A sandbox has no global side effects by nature of it existing (aside from some caches for performance).
- A sandbox is tied to a specific directory - the directory of your top level package. If you delete that directory, you delete that sandbox.
- A sandbox can "link" (symlink perhaps) one/more of its dependencies' source code to another place on disk. Changing the code for that dependency in that other place will allow your sandbox to rebuild, seeing those changes in its dependency.
- A sandbox has its own, `_build` root which contains all builds of all its transitive dependencies, and also its own build artifacts. If you delete the `_build`, you delete all build artifacts. Your local copy of dependencies inside your sandbox do not contain their own `_build` artifacts. This is so that sym links will work.
- All rebuilds of your top level package in your sandbox occur through your sandbox. You would never update some other sandbox or source files in some other place on disk, and as a consequence have your sandbox be rebuilt without you explicitly rebuilding your sandbox from within your sandbox's directory.

