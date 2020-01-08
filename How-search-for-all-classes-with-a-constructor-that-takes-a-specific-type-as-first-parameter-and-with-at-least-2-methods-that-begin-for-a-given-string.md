**Here the solution**:
```java
import java.lang.reflect.Modifier;
import java.util.Collection;
import java.util.Date;

import org.burningwave.core.assembler.ComponentContainer;
import org.burningwave.core.classes.FieldCriteria;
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

        FieldCriteria fieldCriteria = FieldCriteria.create().allThat((field) -> {
            return Modifier.isProtected(field.getModifiers());
        }).result((foundFields) -> {
            return foundFields.size() >= 2;
        });
        
        SearchForPathCriteria criteria = SearchCriteria.forPaths(
            //Here you can add all absolute path you want:
            //both folders, zip and jar will be recursively scanned.
            //For example you can add: "C:\\Users\\.m2"
            //With the row below the search will be executed on runtime Classpaths
            pathHelper.getMainClassPaths()
        ).byMembers(
            fieldCriteria
        ).useClasses(
            Date.class,
            Object.class
        );

        SearchResult searchResult = classHunter.findBy(criteria);

        //If you need all found fields unconment this
        //searchResult.getMembersFoundFlatMap().values();

        return searchResult.getItemsFound();
    }

}
```