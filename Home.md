[![Tweet](https://img.shields.io/twitter/url/http/shields.io.svg?style=social)](https://twitter.com/intent/tweet?text=%40Burningwave_fw%20Core%3A%20a%20%23Java%20frameworks%20building%20library%3A%20it%27s%20useful%20for%20scanning%20class%20paths%2C%20generating%20classes%20at%20runtime%2C%20facilitating%20the%20use%20of%20reflection%2C%20scanning%20the%20filesystem%2C%20executing%20stringified%20code%20and%20much%20more...%20&url=https://github.com/burningwave/core/wiki)

**Tested on Java versions ranging from 8 to 16-ea, Burningwave Core is an advanced and highly optimized Java library to build frameworks and it is useful for scanning class paths, generating classes at runtime, facilitating the use of reflection, scanning the filesystem, executing stringified source code and much more…**

With it it's possible to search classes by every criteria that your imagination can make by using lambda expressions. **Scan engine is highly optimized using direct allocated ByteBuffers to avoid heap saturation; searches are executed in multithreading context and are not affected by "_the issue of the same class loaded by different classloaders_"** (normally if you try to execute "isAssignableFrom" method on a same class loaded from different classloader it returns false).

Below you will find how to include the library in your projects and a simple code example. In the right side links you will find examples about the **ClassHunter**, ClassPathHunter, **ClassFactory (for [generating classes at runtime](https://github.com/burningwave/core/wiki/Generating-classes-at-runtime-and-invoking-their-methods-with-and-without-the-use-of-reflection) or for [executing stringified code](https://github.com/burningwave/core/wiki/Executing-stringified-source-code))** and of some components. [Here you can find some junit tests of the ClassHunter](https://github.com/burningwave/core/blob/master/src/test/java/org/burningwave/core/ClassHunterTest.java) and [here you can find some junit test of all most used components](https://github.com/burningwave/core/tree/master/src/test/java/org/burningwave/core).

**For assistance you can [subscribe](https://www.burningwave.org/registration/) to the [forum](https://www.burningwave.org/forum/) and then ask in the topic ["How to do?"](https://www.burningwave.org/forum/forum/how-to/) or you can ask on [Stack Overflow](https://stackoverflow.com/questions/tagged/burningwave)**.

## Get started

**To include Burningwave Core library in your projects simply use with**:

* **Apache Maven**:
```xml
<dependency>
    <groupId>org.burningwave</groupId>
    <artifactId>core</artifactId>
    <version>8.12.1</version>
</dependency>
```

<details>
	<summary><b>... And with (click to expand)</b>:</summary>
	<br/>
	<ul><li><b>Gradle Groovy</b>:</li></ul>
	<pre>implementation 'org.burningwave:core:8.12.1'</pre>
	<br/>
	<ul><li><b>Gradle Kotlin</b>:</li></ul>
	<pre>implementation("org.burningwave:core:8.12.1")</pre>
	<br/>
	<ul><li><b>Scala</b>:</li></ul>
	<pre>libraryDependencies += "org.burningwave" % "core" % "8.12.1"</pre>
	<br/>
	<ul><li><b>Apache Ivy</b>:</li></ul>
	<pre>&lt;dependency org="org.burningwave" name="core" rev="8.12.1" /&gt;</pre>
	<br/>
	<ul><li><b>Groovy Grape</b>:</li></ul>
	<pre>
@Grapes(
  	@Grab(group='org.burningwave', module='core', version='8.12.1')
)
	</pre>
	<br/>
	<ul><li><b>Leiningen</b>:</li></ul>
	<pre>[org.burningwave/core "8.12.1"]</pre>
	<br/>
	<ul><li><b>Apache Buildr</b>:</li></ul>
	<pre>'org.burningwave:core:jar:8.12.1'</pre>
	<br/>
	<ul><li><b>PURL</b>:</li></ul>
	<pre>pkg:maven/org.burningwave/core@8.12.1</pre>
</details>
<br/>

## ... And now the code: let's retrieve all classes of the runtime classpath!
```java
import java.util.Collection;

import org.burningwave.core.assembler.ComponentContainer;
import org.burningwave.core.assembler.ComponentSupplier;
import org.burningwave.core.classes.CacheableSearchConfig;
import org.burningwave.core.classes.ClassHunter;
import org.burningwave.core.classes.SearchConfig;
import org.burningwave.core.classes.ClassHunter.SearchResult;
import org.burningwave.core.io.PathHelper;

public class Finder {

    public Collection<Class<?>> find() {
        ComponentSupplier componentSupplier = ComponentContainer.getInstance();
        PathHelper pathHelper = componentSupplier.getPathHelper();
        ClassHunter classHunter = componentSupplier.getClassHunter();

        CacheableSearchConfig searchConfig = SearchConfig.forPaths(
            //Here you can add all absolute path you want:
            //both folders, zip, jar, war, ear and jmod will be recursively scanned.
            //For example you can add: "C:\\Users\\user\\.m2"
            //With the row below the search will be executed on runtime Classpaths
            pathHelper.getMainClassPaths()
        );
        
        //The loadInCache method loads all classes in the paths of the SearchConfig received as input
        //and then execute the queries of the ClassCriteria on the cached data. Once the data has been 
        //cached, it is possible to take advantage of faster searches for the loaded paths also through 
        //the findBy method. In addition to the loadCache method, loading data into the cache can also
        //take place via the findBy method if the latter receives a SearchConfig without ClassCriteria
        //as input. It is possible to clear the cache individually for every hunter (ClassHunter, 
        //ByteCodeHunter and ClassPathHunter) with clearCache method but to avoid inconsistencies 
        //it is recommended to perform this cleaning using the clearHuntersCache method of the ComponentSupplier.
        //To perform searches that do not use the cache you must intantiate the search configuration with 
        //SearchConfig.withoutUsingCache() method
        try (SearchResult searchResult = classHunter.loadInCache(searchConfig).find()) {
            return searchResult.getClasses();
        }
    }

}
```