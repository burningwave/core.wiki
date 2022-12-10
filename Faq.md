## Configuration
* [How to enable logging of Burningwave Core classes?](#how-to-enable-logging-of-burningwave-core-classes)
* [How to hide banner during startup?](#how-to-hide-banner-during-startup)
* [How to configure the StaticComponentContainer?]()
* [How to configure the ComponentContainer?]()
* [Which is the value of 'main-class-paths' variable used in burningwave.properties file?]()
* [What is the 'paths.class-factory.java-memory-compiler.class-repositories' property for?]()
* [What is the 'paths.class-factory.default-class-loader.class-repositories' property for?]()
* [How can I integrate the configuration properties into Spring?]()

## ClassFactory
* [How can I use classes located outside the runtime class path in my sources to be generated?]()
* [How to add a method to an interface?]()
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

### How to hide banner during startup?
You can solve adding to base path of your project classpath a file named [burningwave.static.properties](https://github.com/burningwave/core#configuration) and setting the property banner.hide to true. E.g.:
```properties
managed-logger.repository=autodetect
managed-logger.repository.enabled=false
buffer-handler.default-buffer-size=1024
buffer-handler.default-allocation-mode=ByteBuffer::allocateDirect
banner.hide=true
```