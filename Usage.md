### Rationale

[Crossfilter](http://square.github.io/crossfilter/) is a Javascript library for fast analysis of multivariate datasets. One of its core methods, [reduce()](https://github.com/square/crossfilter/wiki/API-Reference#group_reduce), is an implementation of the reduce phase in a typical map-reduce workflow. Due to the fact that Crossfilter's creators want to keep the library fast, simple and flexible, they offer only two types of reduction out of the box - [reduce by count](https://github.com/square/crossfilter/wiki/API-Reference#group_reduceCount) and [reduce by sum](https://github.com/square/crossfilter/wiki/API-Reference#group_reduceSum). Other types of reductions need to be implemented by the user herself.

### Usage

[in progress]