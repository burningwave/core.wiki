**Burningwave Core** is based on the concept of component and component container. A **component** is a dynamic object that perform functionality related to the domain it belong to.
The component containers contain a set of dynamic components and could be of two types: dynamic type and static type. More than one dynamic container can be created, while only one static container can exists.

## Static components container
The static container is represented by the **org.burningwave.core.assembler.StaticComponentsContainer** class and provides the following components:
```java
    public static final org.burningwave.core.ManagedLogger.Repository ManagedLoggersRepository;
    public static final org.burningwave.core.Throwables Throwables;
    public static final org.burningwave.core.jvm.LowLevelObjectsHandler.ByteBufferDelegate ByteBufferDelegate;
    public static final org.burningwave.core.Cache Cache;
    public static final org.burningwave.core.Strings Strings;
    public static final org.burningwave.core.Strings.Paths Paths;
    public static final org.burningwave.core.io.Streams Streams;
    public static final org.burningwave.core.iterable.Properties GlobalProperties;
    public static final org.burningwave.core.jvm.JVMInfo JVMInfo;
    public static final org.burningwave.core.jvm.LowLevelObjectsHandler LowLevelObjectsHandler;
    public static final org.burningwave.core.classes.Classes Classes;
    public static final org.burningwave.core.classes.MemberFinder MemberFinder;
    public static final org.burningwave.core.reflection.ConstructorHelper ConstructorHelper;
    public static final org.burningwave.core.reflection.FieldHelper FieldHelper;
    public static final org.burningwave.core.reflection.MethodHelper MethodHelper;
```

To use these components within your application, simply add a static import to your compilation unit, i.e .:
```java
package org.burningwave.core.examples.staticcomponents;

import static org.burningwave.core.assembler.StaticComponentsContainer.Classes;
import static org.burningwave.core.assembler.StaticComponentsContainer.ManagedLoggersRepository;

public class UseOfStaticComponentsExample {
    
    public void yourMethod(){
        ManagedLoggersRepository.logInfo(UseOfStaticComponentsExample.class, Classes.getId(this));
    }
}
```


