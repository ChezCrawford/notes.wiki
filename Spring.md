## Spring Boot

Some useful notes about Spring Boot will go here.

### Startup
Two phases:
* User configuration (detected with `@ComponentScan`)
* Auto configuration (detected with `@EnableAutoConfiguration`)
    * "Fills in the blanks"

### Configuration
* [Externalized Configuration Sequence](https://docs.spring.io/spring-boot/docs/current/reference/html/boot-features-external-config.html)

### MVC
* Boolean query parameter: `@RequestParam(name = "custom", required = false, defaultValue = "false") boolean custom`

### Debugging
* https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/#howto-troubleshoot-auto-configuration

## Caches
Getting started in Boot: `@EnableCaching` / `@Cacheable`

* https://docs.spring.io/spring-boot/docs/current/reference/html/boot-features-caching.html
* https://github.com/ben-manes/caffeine/

## Transactions
* @Transactional
  * In proxy mode (which is the default), only external method calls coming in through the proxy are intercepted.
  * The most derived location takes precedence when evaluating the transactional settings for a method.

## Testing
### Useful Links
* https://github.com/testcontainers/testcontainers-spring-boot
* https://www.testcontainers.org/