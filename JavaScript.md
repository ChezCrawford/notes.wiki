## Generators

### Fundamentals

A simple _Generator Function_:

    function* idMaker(){
      var index = 0;
      while(true)
        yield index++;
    }

Executing a _Generator Function_ returns a _Generator Object_: 

    var gen = idMaker();

The _Generator Object_ is a type of _Iterator_ that we can call `.next()` on:

    console.log(gen.next()); // { value: 0, done: false }
    console.log(gen.next()); // { value: 1, done: false }
    console.log(gen.next()); // { value: 2, done: false }

The _Generator_ and the _Iterator_ cooperate to perform flow control.  The _generator_ can pause itself using the `yield` keyword.  The _iterator_ can resume generator execution using the _next()_ function.

**LINKS**
* [MDN Generators Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Iterators_and_generators)
* [YDKJS - Async & Performance: Generators](https://github.com/getify/You-Dont-Know-JS/blob/master/async%20%26%20performance/ch4.md)
* [YDKJS - ES6 & Beyond: Async Flow Control](https://github.com/getify/You-Dont-Know-JS/blob/master/async%20%26%20performance/ch4.md)