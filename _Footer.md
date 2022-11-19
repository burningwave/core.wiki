Burningwave core is a fully indipendent, advanced, free and open source Java frameworks building library that contains **AN EXTREMELY POWERFUL CLASSPATH SCANNER**.

To include Burningwave Core library in your projects simply use with **Apache Maven**:

```xml
<dependency>
    <groupId>org.burningwave</groupId>
    <artifactId>core</artifactId>
    <version>12.62.4</version>
</dependency>
```
#### Requiring the Burningwave Core module

To use Burningwave Core as a Java module add the following to your `module-info.java`: 

```java
requires io.github.toolfactory.narcissus;
requires org.burningwave.core;
```