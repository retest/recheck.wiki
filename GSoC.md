# Google Summer of Code

This our wiki page for Google Summer of Code (GSoC) applicants. Please feel free to ask us question any time.

## Mentors

* [Jeremias Rößler](https://github.com/roesslerj)
* [Martin Vietz](https://github.com/martin-v)

## Ideas list

### Multiple language SDKs

_tag:_ `sdks`

recheck, respectively, recheck-web currently only offer a Java SDK. We want to provide multiple SDKs for major programming languages and integrate our solution(s) in various testing frameworks. In order to do so, it is necessary to come up with a concept, how we can reuse as much code as possible by, e.g., providing a cross-platform protocol other languages may use. (It is probably helpful to have a look at existing solutions that offer SDKs for multiple languages such as [Selenium](https://github.com/SeleniumHQ/selenium).)

Besides the concept itself, we would like to have another language prototypically being implemented to see how things work out. Here, we thought about Python or JavaScript with support a corresponding testing framework.

### Improved serialization

_tag:_ `serialization`

At the moment, Golden Master files are being serialized via JAXB as XML and then stored within Git. Since XML is quite verbose, these files quickly become quite large. We also provide a ZIP persitence, but this doesn't integrate out of the box with Git.

We thought about an alternative, less verbose persistence formats such as JSON and a more memory-efficient object hierarchy for these files in order to improve the overall serialization performance and user experience.

### recheck-mobile

_tag:_ `mobile`

With recheck-web we already implemented recheck for a specific GUI technology, that is, web GUIs. We would like to see a prototypical implementation for mobile (preferably Android) to see how well our approach works here.

### Selenium IDE integration

_tag:_ `side`

The new [Selenium IDE](https://github.com/SeleniumHQ/selenium-ide) is here and already offers a great set of features. With its new plugin mechanism, it appears to be straightforward to implemented additional features on top of it.

We would like to create a plugin for a) integrating recheck-web checks as well as b) using recheck-based (e.g. retest ID) as locators.

### Your own idea

_tag:_ `own`

Nothing you like? We are open for your own ideas, be it something based on [existing issues](https://github.com/retest/recheck/issues) or something entirely new.
