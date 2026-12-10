# jackson-dataformat-toml

> **⚠️ This repository is archived and no longer maintained.**
>
> TOML support has been part of Jackson itself since 2.12, so this standalone
> dataformat is not needed anymore. Please use the official modules instead:
>
> | Jackson version | Coordinates | Latest |
> |---|---|---|
> | Jackson 2.x | `com.fasterxml.jackson.dataformat:jackson-dataformat-toml` | 2.23.0 |
> | Jackson 3.x | `tools.jackson.dataformat:jackson-dataformat-toml` | 3.3.0 |
>
> Migration is a straight rename of the mapper and the factory:
>
> ```java
> // this library                    // official module
> // TOMLMapper mapper = ...         TomlMapper mapper = new TomlMapper();
> // new TOMLFactory()               new TomlFactory()
> ```
>
> ```xml
> <dependency>
>   <groupId>com.fasterxml.jackson.dataformat</groupId>
>   <artifactId>jackson-dataformat-toml</artifactId>
>   <version>2.23.0</version>
> </dependency>
> ```
>
> The archived code below is kept for reference only: it writes TOML by
> evaluating a JavaScript bundle with the Nashorn script engine, which was
> deprecated in JDK 11 and removed in JDK 15 (see issue #9). No further
> releases or fixes will be made here.

[![FOSSA Status](https://app.fossa.io/api/projects/git%2Bgithub.com%2Fjustdb%2Fjackson-dataformat-toml.svg?type=shield)](https://app.fossa.io/projects/git%2Bgithub.com%2Fjustdb%2Fjackson-dataformat-toml?ref=badge_shield)

jackson dataformat for toml. The reader is based on [tomlj](https://github.com/tomlj/tomlj) and the writer is based on javascript toml parser [@iarna/toml](https://www.npmjs.com/package/@iarna/toml).  

** TOML 0.5.0 **

## Get it

## Maven

Functionality of this package can be used using following Maven dependency:

```xml
<dependencies>
  ...
  <dependency>
    <groupId>com.teesoft</groupId>
    <artifactId>jackson-dataformat-toml</artifactId>
    <version>1.0</version>
  </dependency>
  ...
</dependencies>
```

## Use it

With simple 2-property POJO like this:

```java
// Note: can use getters/setters as well; here we just use public fields directly:
public class MyValue {
  public String name;
  public int age;
  // NOTE: if using getters/setters, can keep fields `protected` or `private`
}
```

```java
TOMLMapper mapper = new TOMLMapper();
MyValue value = new MyValue();
value.name = "justdb";
value.age = 1;
String toml = mapper.writeValueAsString(value);
mapper.writeValue(new File("target/test.toml"), value);
MyValue valueNew = mapper.readValue(toml, MyValue.class);
```

## License

[![FOSSA Status](https://app.fossa.io/api/projects/git%2Bgithub.com%2Fjustdb%2Fjackson-dataformat-toml.svg?type=large)](https://app.fossa.io/projects/git%2Bgithub.com%2Fjustdb%2Fjackson-dataformat-toml?ref=badge_large)
