Burningwave core is a fully indipendent, advanced, free and open source Java frameworks building library that contains **AN EXTREMELY POWERFUL CLASSPATH SCANNER**.

To include Burningwave Core library in your projects simply use with **Apache Maven**:

```xml
<dependency>
    <groupId>org.burningwave</groupId>
    <artifactId>core</artifactId>
    <version>12.13.2</version>
</dependency>
```
#### Requiring the Burningwave Core module

To use Burningwave Core as a Java module add the following to your `module-info.java`: 

```java
//Mandatory if you will not use the io.github.toolfactory.jvm.DefaultDriver
requires io.github.toolfactory.narcissus;
requires org.burningwave.core;
```