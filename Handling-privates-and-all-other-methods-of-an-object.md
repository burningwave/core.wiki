For methods handling we are going to use **Methods** component;  Methods component uses to cache all methods and all method handles for faster access.
```java
import static org.burningwave.core.assembler.StaticComponentContainer.Methods;

public class MethodsHandler {
    
    public static void execute() {
        //Invoking method by using reflection
        Methods.invoke(System.out, "println", "Hello World");
        
        //Invoking method by using MethodHandle
        Integer number = Methods.invokeDirect(Integer.class, "valueOf", 1);
    }
    
    public static void main(String[] args) {
        execute();
    }
}
```