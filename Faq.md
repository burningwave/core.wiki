## Configuration
* [How to enable logging of Burningwave Core classes?](#how-to-enable-logging-of-burningwave-core-classes)
* [How to hide banner during startup?](#how-to-hide-banner-during-startup)
* [How to configure the StaticComponentContainer?](#how-to-configure-the-staticcomponentcontainer)
* [How to configure the ComponentContainer?](#how-to-configure-the-componentcontainer)
* [Which is the value of 'main-class-paths' variable used in burningwave.properties file?](#which-is-the-value-of-main-class-paths-variable-used-in-burningwaveproperties-file)
* [What is the 'paths.class-factory.java-memory-compiler.class-repositories' property for?](#what-is-the-pathsclass-factoryjava-memory-compilerclass-repositories-property-for)
* [What is the 'paths.class-factory.default-class-loader.class-repositories' property for?](#what-is-the-pathsclass-factorydefault-class-loaderclass-repositories-property-for)
* [How can I integrate the configuration properties into Spring?](#how-can-i-integrate-the-configuration-properties-into-spring)

## ClassFactory
* [How can I use classes located outside the runtime class path in my sources to be generated?](#how-can-i-use-classes-located-outside-the-runtime-class-path-in-my-sources-to-be-generated)
* [How to add a method to an interface?](#how-to-add-a-method-to-an-interface)
* [Is it possible to generate a lambda?]()

## ClassHunter
* [How to perform a scan based on files signature check instead a scan based on files extension check?]()
* [Is there a CPU optimized way to exclude jar files from class search?]()
* [How to prevent searching irrelevant jar files?]()
* [Is it possible to load resources?]()

## CodeExecutor
* [How does it work?]()

<br/>

### How to enable logging of Burningwave Core classes?
You can solve adding to base path of your project classpath a file named [burningwave.static.properties](https://github.com/burningwave/core#configuration) and setting the property managed-logger.repository.enabled to true if you want to enable logging otherwise false. E.g.:
```properties
managed-logger.repository=autodetect
managed-logger.repository.enabled=true
```
<br/>

### How to hide banner during startup?
You can solve adding to base path of your project classpath a file named [burningwave.static.properties](https://github.com/burningwave/core#configuration) and setting the property banner.hide to true. E.g.:
```properties
managed-logger.repository=autodetect
managed-logger.repository.enabled=false
buffer-handler.default-buffer-size=1024
buffer-handler.default-allocation-mode=ByteBuffer::allocateDirect
banner.hide=true
```
<br/>

### How to configure the StaticComponentContainer?
The configuration of this type of container is done via burningwave.static.properties file or via burningwave.static.default.properties file: the library searches for the first file and if it does not find it, then it searches for the second file and if neither this one is found then the library sets the default configuration programmatically. The default configuration loaded programmatically if no configuration file is found is available at [this link](https://github.com/burningwave/core#configuration) and [here an example of a custom burningwave.static.properties](https://github.com/burningwave/core/blob/master/src/test/resources/burningwave.static.properties#L1).

<br/>

### How to configure the ComponentContainer?
The configuration of this type of container can be done via Properties file or programmatically via a Properties object. If you use the singleton instance obtained via `ComponentContainer.getInstance()` method, you must create a burningwave.properties file and put it on base path of your classpath project. The default configuration automatically loaded if no configuration file is found is available at [this link](https://github.com/burningwave/core#configuration-1).
If in your custom burningwave.properties file one of this four default properties is not found, the relative default value is assumed.
If you create a component container instance through method `ComponentContainer.create(String relativeConfigFileName)`, you can specify the file name of your properties file and you can locate it everywhere in your classpath project but remember to use a relative path in this case, i.e.: if you name your file `custom-config-file.properties` and put it in package `org.burningwave` you must create the component container as follow: ComponentContainer.create("org/burningwave/custom-config-file.properties") and [here an example of a custom burningwave.properties](https://github.com/burningwave/core/blob/master/src/test/resources/burningwave.properties#L1).

<br/>

### Which is the value of 'main-class-paths' variable used in burningwave.properties file?
The value of this property is a list of the runtime classpaths.

<br/>

### What is the 'paths.class-factory.java-memory-compiler.class-repositories' property for?
This property is used by the `JavaMemoryCompiler` and indirectly by the `ClassFactory` to indicate, in case the sources to be compiled refer to classes that are not present in the runtime class paths, in which paths the JavaMemoryCompiler must searches them. Here, for example, we are adding the path 'C:/Users/user_name/.m2':
```properties
path-scanner-class-loader.parent=Thread.currentThread().getContextClassLoader()
paths.main-class-paths.extension=//${system.properties:java.home}/lib//children:.*\.jar|.*\.jmod;//${system.properties:java.home}/lib/ext//children:.*\.jar|.*\.jmod;//${system.properties:java.home}/jmods//children:.*\.jar|.*\.jmod;
class-factory.default-class-loader=Thread.currentThread().getContextClassLoader()
paths.java-memory-compiler.additional-class-repositories=C:/Users/user_name/.m2;
paths.class-factory.default-class-loader.additional-class-repositories=${paths.class-factory.java-memory-compiler.class-repositories};
```
<br/>

### What is the 'paths.class-factory.default-class-loader.class-repositories' property for?
This property is used by the `ClassFactory` to indicate, in case the sources to be compiled refer to classes that are not present in the runtime class paths, in which paths the classloader must searches them. Here, for example, we are telling this property will assume the same values of '[paths.java-memory-compiler.class-repositories](#what-is-the-pathsclass-factoryjava-memory-compilerclass-repositories-property-for)':
```properties
path-scanner-class-loader.parent=Thread.currentThread().getContextClassLoader()
paths.main-class-paths.extension=//${system.properties:java.home}/lib//children:.*\.jar|.*\.jmod;//${system.properties:java.home}/lib/ext//children:.*\.jar|.*\.jmod;//${system.properties:java.home}/jmods//children:.*\.jar|.*\.jmod;
class-factory.default-class-loader=Thread.currentThread().getContextClassLoader()
paths.java-memory-compiler.class-repositories=${main-class-paths};C:/Users/user_name/.m2;
paths.class-factory.default-class-loader.additional-class-repositories=${paths.class-factory.java-memory-compiler.class-repositories};
```
<br/>

### How can I integrate the configuration properties into Spring?
To use a single configuration file when using Burningwave Core with Spring, you can proceed by entering the [configuration properties of Burningwave Core](https://github.com/burningwave/core#Architectural-overview-and-configuration) in the main configuration file of Spring and adding a prefix differentiated by container type to the aforementioned properties:
* application.yml:
```yml
burningwave.core.component-container:
   class-hunter.default-path-scanner-class-loader: '(Supplier<PathScannerClassLoader>)() -> ((ComponentSupplier)parameter[0]).getPathScannerClassLoader()'
burningwave.core.static-component-container:
   managed-logger.repository: 'org.burningwave.core.SLF4JManagedLoggerRepository'
   modules.export-all-to-all: false
```
* application.properties:
```properties
burningwave.core.component-container.class-hunter.default-path-scanner-class-loader=(Supplier<PathScannerClassLoader>)() -> ((ComponentSupplier)parameter[0]).getPathScannerClassLoader()
burningwave.core.static-component-container.managed-logger.repository=org.burningwave.core.SLF4JManagedLoggerRepository
burningwave.core.static-component-container.modules.export-all-to-all=false
```
... And then adding the following beans to the Spring setup class:
```java
@Bean("burningwave.core.staticComponentContainer.config")
@ConfigurationProperties("burningwave.core.static-component-container")
public Map<String, String> staticComponentContainerConfig(){
    return new LinkedHashMap<>();
}

@Bean
public Class<org.burningwave.core.assembler.StaticComponentContainer> staticComponentContainer(
    @Qualifier("burningwave.core.staticComponentContainer.config") Map<String, String> configMap
) {
    org.burningwave.core.assembler.StaticComponentContainer.Configuration.Default.add(configMap);
    return org.burningwave.core.assembler.StaticComponentContainer.class;
}

@Bean("burningwave.core.componentContainer.config")
@ConfigurationProperties("burningwave.core.component-container")
public Map<String, String> componentContainerConfig(){
    return new LinkedHashMap<>();
}

@Bean(name="burningwave.core.componentContainer", destroyMethod="")
public org.burningwave.core.assembler.ComponentContainer componentContainer(
    @Qualifier("burningwave.core.componentContainer.config") Map<String, String> configMap
) {
    org.burningwave.core.assembler.ComponentContainer.Configuration.Default.add(configMap);
    return org.burningwave.core.assembler.ComponentContainer.getInstance();
}
```

<br/>

### How can I use classes located outside the runtime class path in my sources to be generated?
You can do it in two different ways:
* statically by adding the comma separated paths to the property `paths.java-memory-compiler.additional-class-repositories` or the property `paths.class-factory.default-class-loader.additional-class-repositories` of your [burningwave.properties](https://github.com/burningwave/core#configuration-1) file
* dinamically by calling methods of adding/setting class paths/repositories on your `LoadOrBuildAndDefineConfig`

If you decide to do it statically you can add the external class paths to the `paths.java-memory-compiler.additional-class-repositories` or `paths.class-factory.default-class-loader.additional-class-repositories` properties of [burningwave.properties](https://github.com/burningwave/core#configuration-1) file. In the default configuration these two properties are included in `class-factory.default-class-loader.class-repositories` property that is automatically loaded by the ClassFactory when executing the method `loadOrBuildAndDefine`: all paths included in all these properties will be scanned for searching classes useful for compilation and class loading.  Here you can find the explanation of the role and examples of how to configure the:

* [`paths.java-memory-compiler.additional-class-repositories`](#what-is-the-pathsclass-factoryjava-memory-compilerclass-repositories-property-for) property
* [`paths.class-factory.default-class-loader.additional-class-repositories`](#what-is-the-pathsclass-factorydefault-class-loaderclass-repositories-property-for) property

If you decide to do it dinamically it is suggested to call on your `LoadOrBuildAndDefineConfig` the method `addClassRepository`/`addClassRepositories` or the method `addClassRepositoriesWhereToSearchNotFoundClasses`/`addClassRepositoryWhereToSearchNotFoundClasses`: these two methods will add the paths received in input to the paths referenced by the `paths.java-memory-compiler.class-repositories` and `paths.class-factory.default-class-loader.additional-class-repositories` properties of [burningwave.properties](https://github.com/burningwave/core#configuration-1) file. The difference between the couple `addClassRepository`/`addClassRepositories` and `addClassRepositoriesWhereToSearchNotFoundClasses`/`addClassRepositoryWhereToSearchNotFoundClasses` is that the first couple of method executes a scan for searching for all class paths of all imported classes by the sources before compiling and then, if compilation has done with errors, will be executed a new scan; instead, the second couple of methods, will executes a scan for searching for all class paths of all imported classes by the sources only if compilation has done with errors. After the compilation has done without errors, the same paths are scanned by the class loader during loading in case of not found classes; [Here you can find an example about the generation of classes by using libraries located outside the runtime class paths](https://github.com/burningwave/core/blob/master/src/test/java/org/burningwave/core/examples/classfactory/ExternalClassRuntimeExtender.java).
If you need to set class paths from scratch, instead of using the previous methods, you must use the method `setClassRepository`/`setClassRepositories` or the method `setClassRepositoriesWhereToSearchNotFoundClasses`/`setClassRepositoryWhereToSearchNotFoundClasses`.

<br/>

### How to add a method to an interface?
You need to Add the abstract modifier to the method:
```java
ClassSourceGenerator.createInterface(
    TypeDeclarationSourceGenerator.create("MyInterface")
).addMethod(
    FunctionSourceGenerator.create("doSomething").setReturnType(void.class)
).addModifier(Modifier.PUBLIC | Modifier.ABSTRACT)
```