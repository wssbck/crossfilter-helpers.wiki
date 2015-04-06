## Rationale

[Crossfilter](http://square.github.io/crossfilter/) is a Javascript library for fast analysis of multivariate datasets. One of its core methods, [reduce()](https://github.com/square/crossfilter/wiki/API-Reference#group_reduce), is an implementation of the reduce phase in a typical map-reduce workflow. Since Crossfilter's creators want to keep the library fast, simple and versatile, they offer only two reductions out of the box - [reduce by count](https://github.com/square/crossfilter/wiki/API-Reference#group_reduceCount) and [reduce by sum](https://github.com/square/crossfilter/wiki/API-Reference#group_reduceSum). Other types of reductions have to be implemented by the user herself.

Crossfilter Helpers is a collection of generators of reduction functions that can be passed to Crossfilter's reduce(). Reductions by count and by sum are reimplemented in Crossfilter Helpers. To ensure accuracy of calculations, some reduction functions employ [decimal.js](https://github.com/MikeMcl/decimal.js/).

## Installation

Install with npm:

```javascript
npm install crossfilter-helpers
```

Install with Bower:

```javascript
bower install crossfilter-helpers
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
  * finally, one returning initial reduction value for a group

Crossfilter Helpers can generate these functions based on a type of reduction users want to apply to their Crossfilter groups. Each generator returns an object with four fields, three for use as parameters mentioned above (add, rem, ini) and one (acc) for accessing reduced value of a group.

Specific usage examples follow. In each of them we will assume that we already have a Crossfilter dimension with some data at our disposal:

```javascript

// fn is some dimension accessor function
var dimension = crossfilter(data).dimension(fn);

```

#### Reduce by Count

Counts the number of elements of a group.

```javascript

var
	helpers     = require('crossfilter-helpers'),
	reduceAdd   = helpers.count().add,
	reduceRem   = helpers.count().rem,
	reduceIni   = helpers.count().ini,
	reduceAcc   = helpers.count().acc,
    reduceCount = dimension.group().reduce(reduceAdd, reduceRem, reduceIni);

```

Counting elements of the first group:

```javascript

console.log( reduceAcc( reduceCount.all()[0].value ) );

```

Initial value: 0

```javascript

console.log( reduceAcc( reduceIni() ) );

```

#### Reduce by Sum

Calculates the sum of elements of a group.

Given a dataset with entries as follows:

```javascript

{ 'order_id' : 1, 'order_total' : 200 }

```

Let's sum over order totals:

```javascript

// accessor function returning order total from every entry
var fn = function(d) {
	return d.order_total;
}

// fn is a required parameter
var
	helpers   = require('crossfilter-helpers'),
	reduceAdd = helpers.sum(fn).add,
	reduceRem = helpers.sum(fn).rem,
	reduceIni = helpers.sum(fn).ini,
	reduceAcc = helpers.sum(fn).acc,
    reduceSum = dimension.group().reduce(reduceAdd, reduceRem, reduceIni);

```

Order total of all orders in the first group:

```javascript

console.log( reduceAcc( reduceSum.all()[0].value ) );

```

Initial value: 0

```javascript

console.log( reduceAcc( reduceIni() ) );

```

#### Reduce by Product

Calculates the product of elements of a group.

Given a dataset with entries as follows:

```javascript
[
    ...
    { 'decade' : 2000, 'year' : 2000, 'gdp_growth' : 0.03 },
    { 'decade' : 2000, 'year' : 2001, 'gdp_growth' : 0.04 },
    ...
    { 'decade' : 2010, 'year' : 2010, 'gdp_growth' : 0.02 },
    { 'decade' : 2010, 'year' : 2011, 'gdp_growth' : 0.05 },
    ...
]

```

Let's calculate total growth of gdp in any given decade:

```javascript

// accessor function returning order total from every entry
var fn = function(d) {
	return d.gdp_growth + 1;
}

// fn is a required parameter
var
	helpers    = require('crossfilter-helpers'),
	reduceAdd  = helpers.product(fn).add,
	reduceRem  = helpers.product(fn).rem,
	reduceIni  = helpers.product(fn).ini,
	reduceAcc  = helpers.product(fn).acc,
    reduceProd = dimension.group().reduce(reduceAdd, reduceRem, reduceIni);

```

Total gdp growth per decade:

```javascript

console.log( reduceAcc( reduceProd.all()[0].value ) );

```

Initial value: 1

```javascript

console.log( reduceAcc( reduceIni() ) );

```

#### Reduce by Mean

tbd

#### Reduce by Min

tbd

#### Reduce by Max

tbd

#### Reduce by Spread

tbd