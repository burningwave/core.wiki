[![Maven Central](https://maven-badges.herokuapp.com/maven-central/org.burningwave/core/badge.svg#)](https://search.maven.org/artifact/org.burningwave/core)
[![Tweet](https://img.shields.io/twitter/url/http/shields.io.svg?style=social)](https://twitter.com/intent/tweet?text=Burningwave%20Core%3A%20a%20%23Java%20frameworks%20building%20library%20with%20an%20original%20classpath%20scan%20engine%20(works%20on%20%23Java8%20%23Java9%20%23Java10%20%23Java11%20%23Java12%20%23Java13%20%23Java14)&url=https://github.com/burningwave/core/wiki)

**Tested on Java versions ranging from 8 to 14, Burningwave Core is an advanced and highly optimized Java library to build frameworks and it is useful for scanning class paths, generating classes at run time, facilitating the use of reflection, scanning the filesystem, executing stringified code and much more…**

With it it's possible to search classes by every criteria that your immagination can made by using lambda expressions. **Scan engine is highly optimized using direct allocated ByteBuffers to avoid heap saturation; searches are executed in multithreading context and are not affected by "_the issue of the same class loaded by different classloaders_"** (normally if you try to execute "isAssignableFrom" method on a same class loaded from different classloader it returns false).

Below you will find how to include the library in your projects and a simple code example. In the right side links you will find examples about the **ClassHunter**, ClassPathHunter, **ClassFactory (for [generating classes at runtime](https://github.com/burningwave/core/wiki/Generating-classes-at-runtime-and-invoking-their-methods-with-and-without-the-use-of-reflection) or for [executing stringified code at runtime](https://github.com/burningwave/core/wiki/Executing-stringified-source-code-at-runtime))** and of some components. [Here you can find some junit tests of the ClassHunter](https://github.com/burningwave/core/blob/master/src/test/java/org/burningwave/core/ClassHunterTest.java) and [here you can find some junit test of all most used components](https://github.com/burningwave/core/tree/master/src/test/java/org/burningwave/core).

## Get started

**To include Burningwave Core library in your projects simply use with**:

* **Apache Maven**:
```xml
<dependency>
    <groupId>org.burningwave</groupId>
    <artifactId>core</artifactId>
    <version>5.16.3</version>
</dependency>
```

<details>
	<summary><b>... And with (click to expand)</b>:</summary>
	<br/>
	<ul><li><b>Gradle Groovy</b>:</li></ul>
	<pre>implementation 'org.burningwave:core:5.16.3'</pre>
	<br/>
	<ul><li><b>Gradle Kotlin</b>:</li></ul>
	<pre>implementation("org.burningwave:core:5.16.3")</pre>
	<br/>
	<ul><li><b>Scala</b>:</li></ul>
	<pre>libraryDependencies += "org.burningwave" % "core" % "5.16.3"</pre>
	<br/>
	<ul><li><b>Apache Ivy</b>:</li></ul>
	<pre>&lt;dependency org="org.burningwave" name="core" rev="5.16.3" /&gt;</pre>
	<br/>
	<ul><li><b>Groovy Grape</b>:</li></ul>
	<pre>
@Grapes(
  	@Grab(group='org.burningwave', module='core', version='5.16.3')
)
	</pre>
	<br/>
	<ul><li><b>Leiningen</b>:</li></ul>
	<pre>[org.burningwave/core "5.16.3"]</pre>
	<br/>
	<ul><li><b>Apache Buildr</b>:</li></ul>
	<pre>'org.burningwave:core:jar:5.16.3'</pre>
	<br/>
	<ul><li><b>PURL</b>:</li></ul>
	<pre>pkg:maven/org.burningwave/core@5.16.3</pre>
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
            //both folders, zip and jar will be recursively scanned.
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
        SearchResult searchResult = classHunter.loadInCache(searchConfig).find();
        
        return searchResult.getClasses();
    }

}
```