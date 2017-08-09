# Lambdas

Under the hood
* Not simply syntactic sugar over anonymous inner classes
* `invokedynamic` compiler instruction supports function pointers
* Removes overhead of creating anonymous inner class objects

Examples
```
        // For simple passthroughs we can use method reference syntax...
        // ...to reference an instance method of an object
        numbers.forEach(System.out::println);

        // ...to reference a static method of an object
        numbers.stream()
            // map(e -> String.valueOf(e))
            .map(String::valueOf)
            .forEach(System.out::println);

        // ...to reference the parameter as a target of a method
        numbers.stream()
            .map(e -> String.valueOf(e))
            // .map(e -> e.toString())
            .map(String::toString)
            .forEach(System.out::println);
```

## Reading
* [The Java Tutorials - Lambda Expressions](http://docs.oracle.com/javase/tutorial/java/javaOO/lambdaexpressions.html)