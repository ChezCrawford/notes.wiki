## Spring Boot

Some useful notes about Spring Boot will go here.

### Startup
Two phases:
* User configuration (detected with `@ComponentScan`)
* Auto configuration (detected with `@EnableAutoConfiguration`)
    * "Fills in the blanks"

### MVC
* Boolean query parameter: `@RequestParam(name = "custom", required = false, defaultValue = "false") boolean custom`

### Debugging
* https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/#howto-troubleshoot-auto-configuration

## Caches
Getting started in Boot: `@EnableCaching` / `@Cacheable`

* https://docs.spring.io/spring-boot/docs/current/reference/html/boot-features-caching.html
* https://github.com/ben-manes/caffeine/