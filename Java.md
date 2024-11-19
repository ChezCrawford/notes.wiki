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

// Multiple arguments
System.out.println(
    numbers.stream()
        // .reduce(0, (total, e) -> Integer.sum(total, e));
        .reduce(0, Integer::sum)
);

System.out.println(result);

System.out.println(
    numbers.stream()
        .map(String::valueOf)
        // .reduce("", (carry, str) -> carry.concat(str))
        .reduce("", String::concat)
);
```

# Streams

* Streams have four characteristics: sized, ordered, distinct, sorted

# Annotations
* Uses
    * Information for compiler
    * Compile-time processing
    * Runtime processing

* Annotations themselves do not change the behavior of a program

* Have "types" (`@interface MyAnnotation`)

* Can be applied to:
    * Declarations
    * _Use_ of types (e.g. `myString = (@NonNull String) str;`) (as-of Java8)

* Annotations that apply to other annotations are called _meta-annotations_
  * Examples: `@Retention`, `@Target`, `@Documented` etc.

# Dates and Times
* One way to get a UTC time: `LocalDateTime.now(ZoneOffset.UTC)`
* Best way to always deal with UTC times: `Instant.now()`
* Save Java `Instant` to a database via JDBC: `LocalDateTime.ofInstant(instant, ZoneOffset.UTC)`

# Generics
* _PECS_ "Producer Extends, Consumer Super"

# Concurrency
* https://docs.oracle.com/javase/tutorial/essential/concurrency/forkjoin.html

# JVM
`-agentlib:jdwp=transport=dt_socket,server=y,address=8000,suspend=n`

## Tools

Connecting VisualVM to a JVM in a Docker container:
```
        - "-Djava.rmi.server.hostname=localhost"
        - "-Dcom.sun.management.jmxremote=true"
        - "-Dcom.sun.management.jmxremote.authenticate=false"
        - "-Dcom.sun.management.jmxremote.local.only=false"
        - "-Dcom.sun.management.jmxremote.port=9010"
        - "-Dcom.sun.management.jmxremote.rmi.port=9010"
        - "-Dcom.sun.management.jmxremote.ssl=false"
```

# Maven
Show the dependency tree for a project:
`./mvnw dependency:tree`

More info: https://maven.apache.org/plugins/maven-dependency-plugin/examples/filtering-the-dependency-tree.html

# Jackson

* Case insensitive enums: https://stackoverflow.com/questions/24157817/jackson-databind-enum-case-insensitive

# Certificates
* List trusted CA certificates in JRE: `keytool -list -cacerts -storepass changeit`

The following snippet could be used to print loaded certificates:

```java
    public static void main(String[] args) throws Exception {
        var trustManagerFactory = TrustManagerFactory.getInstance(TrustManagerFactory.getDefaultAlgorithm());
        trustManagerFactory.init((KeyStore) null);

        var x509Certificates = new ArrayList<X509Certificate>();
        Arrays.asList(
                trustManagerFactory.getTrustManagers()).stream().forEach(t -> {
            x509Certificates.addAll(
                    Arrays.asList(((X509TrustManager)t).getAcceptedIssuers())
            );
        });

        x509Certificates.sort(Comparator.comparing(c -> c.getIssuerDN().toString()));

        x509Certificates.forEach(c -> {
            var issuer = c.getIssuerDN();
            var validity = c.getNotAfter().toInstant();

            System.out.println(issuer + " | " + validity);
        });

        System.out.println("Done");
    }
```

# JDK Tools
## javap
Java class file disassembler.  Use commands such as `javap -c className` to view bytecode, etc.
## jar
* View contents of jar: `jar tf app.jar`
* Extract file from jar: `jar xf app.jar path/to/file`

## Reading
* [How the JVM Locates Loads and Runs Libraries](https://blogs.oracle.com/javamagazine/post/how-the-jvm-locates-loads-and-runs-libraries)
* [The Java Tutorials - Lambda Expressions](http://docs.oracle.com/javase/tutorial/java/javaOO/lambdaexpressions.html)
* [NFJS - Really Learn Generics](https://nofluffjuststuff.com/magazine/2016/09/time_to_really_learn_generics_a_java_8_perspective)

## References
* https://github.com/akullpp/awesome-java