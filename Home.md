## Rationale

[Crossfilter](http://square.github.io/crossfilter/) is a Javascript library for fast analysis of multivariate datasets. One of its core methods, [reduce()](https://github.com/square/crossfilter/wiki/API-Reference#group_reduce), is an implementation of the reduce phase in a typical map-reduce workflow. Since Crossfilter's creators want to keep the library fast, simple and versatile, they offer only two reductions out of the box - [reduce by count](https://github.com/square/crossfilter/wiki/API-Reference#group_reduceCount) and [reduce by sum](https://github.com/square/crossfilter/wiki/API-Reference#group_reduceSum). Other types of reductions have to be implemented by the user herself.

Crossfilter Helpers is a collection of generators creating reduction functions that can be plugged into Crossfilter's reduce(), saving time and effort required for taking advantage of Crossfilter's notable flexibility.

For the sake of consistency reductions by count and by sum are reimplemented in Crossfilter Helpers as well. This, together with returned accessor functions, will be helpful when used with code that is automatically calling for proper reduction based on input from a user interface, for example in data analytic dashboards.

## Installation

Install with npm:

```javascript
npm install crossfilter-helpers
```

Build from source:

```javascript
gulp build
```

Run tests with Jasmine:

```javascript
gulp test
```

## Usage

#### General patterns

Crossfilter's [reduce()](https://github.com/square/crossfilter/wiki/API-Reference#group_reduce) requires three parameters which are all functions:

  * one updating reduction value when an element is added to a group
  * one updating reduction value when an element is removed from a group
  * finally, one returning initial reduction for a group

The main purpose of Crossfilter Helpers is to generate these functions based on a type of reduction users want to apply to their Crossfilter groups. Each of the helper functions from Crossfilter Helpers returns an object with four fields, three for use as parameters mentioned above (add, rem, ini) and one accessor function (acc) for accessing reduced value of a group.

Specific usage examples follow in sections dedicated to particular helpers.

#### Count

Counts the number of elements in a group.

Given a crossfilter dimension:

```javascript
var
	helpers   = require('crossfilter-helpers'),
	reduceAdd = helpers.count().add,
	reduceRem = helpers.count().rem,
	reduceIni = helpers.count().ini,
	reduceAcc = helpers.count().acc,
    reduce    = dimension.group().reduce(reduceAdd, reduceRem, reduceIni);

```

Counting elements of the first group:

```javascript

console.log( reduceAcc( reduce.all()[0].value ) );

```

Initial value: 0

```javascript

console.log( reduceAcc( reduceIni() ) );

```

#### Sum

tbd

#### Product

tbd

#### Mean

tbd

#### Min

tbd

#### Max

tbd