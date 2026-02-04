# @bestregards.nik/my-map-function

Welcome to my first npm package! This was created as an assignment for my Web Development program.

## Description
This package provides a custom implementation of the JavaScript `map` function.

## How to use
```javascript
const myMap = require('@bestregards.nik/my-map-function');

const double = (n) => n * 2;
const mapper = myMap(double);
console.log(mapper([1, 2, 3])); // [2, 4, 6]