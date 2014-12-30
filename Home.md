### Rationale

[Crossfilter](http://square.github.io/crossfilter/) is a Javascript library for fast analysis of multivariate datasets. One of its core methods, [reduce()](https://github.com/square/crossfilter/wiki/API-Reference#group_reduce), is an implementation of the reduce phase in a typical map-reduce workflow. Since Crossfilter's creators want to keep the library fast, simple and versatile, they offer only two reductions out of the box - [reduce by count](https://github.com/square/crossfilter/wiki/API-Reference#group_reduceCount) and [reduce by sum](https://github.com/square/crossfilter/wiki/API-Reference#group_reduceSum). Other types of reductions have to be implemented by the user herself.

Crossfilter Helpers is a collection of predefined reduction functions that can be plugged into Crossfilter's reduce(), saving time and effort required for taking advantage of Crossfilter's notable flexibility.

### Usage

#### General patterns

[in progress]

Each helper returns a set of four functions, three for use with Crossfilter's reduce():

  * add - for incremental reduction of a group
  * rem - for decremental reduction of a group
  * ini - for returning initial value, before any elements of a group are reduced

and one accessor:

  * acc - for accessing reduced value of a group

#### Count

#### Sum

#### Product

#### Mean

#### Min

#### Max