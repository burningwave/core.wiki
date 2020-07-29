For methods handling we are going to use **Methods** component;  Methods component uses to cache all methods and all method handles for faster access.
```java
import static org.burningwave.core.assembler.StaticComponentContainer.Methods;


public class MethodsHandler {
    
    public static void execute() {
        //Invoking method by using reflection
        Methods.invoke(System.out, "println", "Hello World");

        //Invoking static method by using MethodHandle
        Integer number = Methods.invokeStaticDirect(Integer.class, "valueOf", 1);
        
        //Invoking method by using MethodHandle
        Methods.invokeDirect(System.out, "println", number);
    }
    
    public static void main(String[] args) {
        execute();
    }
    
}
```