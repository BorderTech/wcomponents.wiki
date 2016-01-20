# Contributing to WComponents
Contributions are welcome. Please use the standard [Fork and Pull](https://help.github.com/articles/using-pull-requests/) workflow. Note that your pull request will not be against `master` see [[Our Branches|Branches]].

## Before you start
We ask that you read our [[code of conduct|Code of Conduct]] before you do anything else.

Proposed changes should have an issue raised doing any work but it is worthwhile joining our [Gitter](https://gitter.im/BorderTech/wcomponents) chat to discuss enhancement proposals even before raising an issue. Bugs should go straight to [our issues](https://github.com/BorderTech/wcomponents/issues)

### No back channels
We want to be transparent and open so if you want to discuss a proposal, make random musings etc. please do it on [Gitter](https://gitter.im/BorderTech/wcomponents) and if you found a bug please raise it as a [GitHub issue](https://github.com/BorderTech/wcomponents/issues). No-one wants to have to copy information from an email, IM, SMS, external blog post or Post-it® note if it is pertinent to a change in the project.

## Mandatory requirements
We will not pull any changes unless these requirements are met.

* Your change must make sense within a generic, abstract framework. Special cases and specific components should form part a higher layer, not the core framework itself. (TODO should we create another module for useful but not truly generic components?)
* Your change must be covered by unit tests.
* The [CI build](https://travis-ci.org/BorderTech/wcomponents) must pass.
* Your code must follow our [[coding conventions|Coding conventions]].
* Theme/front-end code must be [[accessible|Accessibility]]

## Changelog
In general changes will require a changelog entry (there will be exceptions, for example if you are reverting a previous change that had not yet been released).

Please update the changelog and be sure to reference the issue number that the change closes.

For example:
`Fix WKittenLocator not finding tabbies (#999)`.