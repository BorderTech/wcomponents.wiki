# Our Git Branches
This page is to help contributors understand which branch to work against.

## Short Story
We don't use `master` as our default branch, instead it will be `release{N}`, e.g. `release1`, `release2`, etc.

If in doubt it's always safest to develop against the default release branch, i.e. create your activity branch off the default branch and raise your pull request against the default branch.

Git/GitHub should handle a lot of this automagically for you.

## Release Branches
Our branch model is designed to support development on parallel releases. For example we may have two "live" releases, `release1` and `release2`. In this example:

* `release1` is bugfixes only
* `release2` is active development

Any changes to `release1` must be merged into `release2`.
Any changes to `release2` will generally not be merged into `release1`.

## Master Branch
The `master` branch is our "mainline" and is never touched in normal development.
Release branches are created off the `master` branch.
Immediately before creating a release branch the latest release branch will be merged back into `master`. 

The creation of a new release from `master` would generally coincide with cessation of development on the penultimate release - for example when creating `release3` all work would typically stop on `release1` which would essentially be frozen.
