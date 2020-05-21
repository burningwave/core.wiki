It is possible to execute stringified code by calling the method **execute** of **CodeExecutor** component. We can pass the code to CodeExecutor in three different ways:
* through **BodySourceGenerator**
* through a custom property of **burningwave.properties** file
* through a custom property of a custom Properties file

1. For first way we must create a **ExecuteConfig** by using the within static method **forBodySourceGenerator** to which must be passed the **BodySourceGenerator** that contains the source code: after that we must pass the created configuration to the execute method of CodeExecutor as shown below:
```java
package org.burningwave.core.examples.codeexecutor;

import java.util.ArrayList;
import java.util.List;

import org.burningwave.core.assembler.ComponentContainer;
import org.burningwave.core.assembler.ComponentSupplier;
import org.burningwave.core.classes.ExecuteConfig;
import org.burningwave.core.classes.BodySourceGenerator;

public class SourceCodeExecutor {
    
    public static Integer execute() {
        ComponentSupplier componentSupplier = ComponentContainer.getInstance();
        return componentSupplier.getCodeExecutor().execute(
            ExecuteConfig.forBodySourceGenerator(
                BodySourceGenerator.createSimple().useType(ArrayList.class, List.class)
                .addCodeRow("System.out.println(\"number to add: \" + parameter[0]);")
                .addCodeRow("List<Integer> numbers = new ArrayList<>();")
                .addCodeRow("numbers.add((Integer)parameter[0]);")
                .addCodeRow("System.out.println(\"number list size: \" + numbers.size());")
                .addCodeRow("System.out.println(\"number in the list: \" + numbers.get(0));")
                .addCodeRow("Integer inputNumber = (Integer)parameter[0];")
                .addCodeRow("return (T)new Integer(inputNumber + (Integer)parameter[1]);")
            ).withParameter(Integer.valueOf(5), Integer.valueOf(3))
        );
        
    }
    
    public static void main(String[] args) {
        System.out.println("Total is: " + execute());
    }
}
```

2. To execute code from **burningwave.properties** file we must add to it a  property that contains the code and, if is necessary to import classes, we must add them to another property with the same name of the property that contains the code plus the suffix **'imports'**. E.g:
```properties
code-block-1=\
	Date now= new Date();\
	return (T)now;
code-block-1.imports=java.util.Date;
```
It is also possible to include the code of a property to another property:
```properties
code-block-1=\
	${code-block-2}\
	return (T)now;
code-block-1.imports=\
	${code-block-2.imports}\
	java.time.LocalDate;
code-block-2=\
	Date now = new Date();
code-block-2.imports=\
	static org.burningwave.core.assembler.StaticComponentContainer.Streams;\
	java.util.Date;
```
After that the Burningwave configuration file si configured, for executing the code of the property we must call the execute method of CodeExecutor passing the property name to it:
```java
package org.burningwave.core.examples.codeexecutor;

import org.burningwave.core.assembler.ComponentContainer;
import org.burningwave.core.assembler.ComponentSupplier;

public class SourceCodeExecutor {
    
    public static Integer execute() {
        ComponentSupplier componentSupplier = ComponentContainer.getInstance();
        return componentSupplier.getCodeExecutor().execute("code-block-1"); 
    }
    
    public static void main(String[] args) {
        System.out.println("Total is: " + execute());
    }
}
```
