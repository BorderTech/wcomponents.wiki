# Contributing to WComponents
Contributions are welcome. Please use the standard [Fork and Pull](https://help.github.com/articles/using-pull-requests/) workflow.

Note that your pull request will not be against `master` see: [[Our Branches|Branches]]

## Before You Start
This is not a requirement but if you'd like to talk over your changes before going to the effort of doing the work then feel free to create an issue first.

## Mandatory Requirements
We will not pull any changes unless these requirements are met.
* Your change must make sense within a generic, abstract framework. Special cases and specific components should form part a higher layer, not the core framework itself.
    (TODO should we create another module for useful but not truly generic components?)
* Your change must be covered by unit tests.
* The [CI build](https://travis-ci.org/BorderTech/wcomponents) must pass.
* Your code must follow our coding conventions (TODO document these - for now use existing code as a guide)

## Changelog
In general changes will require a changelog entry (there will be exceptions, for example if you are reverting a previous change that had not yet been released).

Please update the changelog and be sure to reference the issue number that the change closes.

For example:
`Fix WKittenLocator not finding tabbies (#999)`.
