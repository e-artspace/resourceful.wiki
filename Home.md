This file tracks the main changes toward the [upstream project] (https://github.com/jdesrosiers/resourceful) and their reasons.

# Functional differences with the upstream project:
- if id field is present in the item, this is used as base file name (i.e. the object key). It throws an exception if you post an item with an id that already exists.

# Structural differences
- different approach to pachage reusability ([see this discussion](https://github.com/jdesrosiers/resourceful/issues/3))
- [segregation of tests](segregation of tests)
- full silex 2.0 conformance
- better use of "inversion of control" design pattern
- better use of namespace
- use of [Semantic Versioning](http://semver.org/) for traching releases
- eliminated some dependencies
- lot of additional configuration options

# Development facilities
- vagrant file added to promote a reference development and test environment.
- smoke tests with postman

# Related learning sources:
- [JSON Hyper-Schema](http://json-schema.org/)
- [jsonary project](https://github.com/jsonary-js/jsonary)
- [Swagger vs Blueprint] (https://gist.github.com/mtsmfm/341968bb8f2d18fcc250a4e0440db938))
- [composition over inheritance](https://www.amazon.com/Design-Patterns-Elements-Reusable-Object-Oriented/dp/0201633612) principle 
- Interesting notes about [dependency elimination principle](http://qualityisspeed.blogspot.it/2014/09/beyond-solid-dependency-elimination.html)
- [Composition vs. Inheritance: How to Choose?](https://www.thoughtworks.com/insights/blog/composition-vs-inheritance-how-choose)

