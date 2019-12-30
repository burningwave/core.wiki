**Here the solution**:
```java
import java.util.Collection;
import java.util.Date;

import org.burningwave.core.assembler.ComponentContainer;
import org.burningwave.core.classes.MethodCriteria;
import org.burningwave.core.classes.hunter.ClassHunter;
import org.burningwave.core.classes.hunter.ClassHunter.SearchResult;
import org.burningwave.core.classes.hunter.SearchCriteria;
import org.burningwave.core.classes.hunter.SearchForPathCriteria;
import org.burningwave.core.io.PathHelper;

public class Finder {       

    public Collection<Class<?>> find() {
        ComponentContainer componentConatiner = ComponentContainer.getInstance();
        PathHelper pathHelper = componentConatiner.getPathHelper();
        ClassHunter classHunter = componentConatiner.getClassHunter();

        MethodCriteria methodCriteria = MethodCriteria.forName(
            (methodName) -> methodName.startsWith("set")
        ).and().parameterType(
            (uploadedClasses, array, idx) ->
                idx == 0 && array[idx].equals(uploadedClasses.get(Date.class))
        ).skip((classes, initialClass, examinedClass) -> 
            classes.get(Object.class) == examinedClass
        );            

        SearchForPathCriteria criteria = SearchCriteria.forPaths(
            //Here you can add all absolute path you want:
            //both folders, zip and jar will be recursively scanned.
            //For example you can add: "C:\\Users\\.m2"
            //With the row below the search will be executed on runtime Classpaths
            pathHelper.getMainClassPaths()
        ).byMembers(
            methodCriteria
        ).useClasses(
            Date.class,
            Object.class
        );

        SearchResult searchResult = classHunter.findBy(criteria);

        //If you need all found methods unconment this
        //searchResult.getMembersFoundFlatMap().values();

        return searchResult.getItemsFound();
    }

}
```