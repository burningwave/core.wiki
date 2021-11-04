Burningwave core is a fully indipendent, advanced, free and open source Java frameworks building library that contains **AN EXTREMELY POWERFUL CLASSPATH SCANNER**.

To include Burningwave Core library in your projects simply use with **Apache Maven**:

```xml
<dependency>
    <groupId>org.burningwave</groupId>
    <artifactId>core</artifactId>
    <version>12.13.1</version>
</dependency>
```
#### Requiring the Burningwave Core module

To use Burningwave Core as a Java module, if you are using the [default jvm driver library](https://toolfactory.github.io/jvm-driver/) add the following to your `module-info.java`: 

```
//Mandatory if you will not use the io.github.toolfactory.jvm.DefaultDriver
requires io.github.toolfactory.narcissus;
requires org.burningwave.core;
```