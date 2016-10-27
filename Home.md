# Tracking change reasons
This file tracks the main changes toward the [upstream project] (https://github.com/jdesrosiers/resourceful) and their reasons.

## Functional differences with the upstream project:
- if id field is present in the item, this is used as base file name (i.e. the object key). It throws an exception if you post an item with an id that already exists.

## Conceptual/structural differences
- use more ["inheritance friend" interface](inheritance vs composition)
- [segregation of tests](segregation of tests)
- better silex conformance
- dependency management mainly through container only

## Other changes
- vagrant file added to promote a reference development and test environment.
- smoke tests with postman

## To learn:
- JSON Hyper-Schema
- test json-browser with resources protected by http basic authentication and https
- know more about json-browser project
- JSON Hyper-Schema vs swagger vs blueprint (see [this gist](https://gist.github.com/mtsmfm/341968bb8f2d18fcc250a4e0440db938))
- "composition over inheritance" principle
- "dependency elimination principle" (read [this](http://qualityisspeed.blogspot.it/2014/09/beyond-solid-dependency-elimination.html) and [this](https://www.amazon.com/Design-Patterns-Elements-Reusable-Object-Oriented/dp/0201633612))
- [Composition vs. Inheritance: How to Choose?](https://www.thoughtworks.com/insights/blog/composition-vs-inheritance-how-choose)

