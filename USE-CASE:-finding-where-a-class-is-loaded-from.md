**Here the solution**:
```java
import java.io.File;
import java.util.Collection;

import org.burningwave.core.assembler.ComponentContainer;
import org.burningwave.core.classes.hunter.ClassPathHunter;
import org.burningwave.core.classes.hunter.SearchCriteria;
import org.burningwave.core.classes.hunter.SearchForPathCriteria;
import org.burningwave.core.classes.hunter.SearchResult;
import org.burningwave.core.io.PathHelper;

public class Finder {

    public Collection<File> find() {
        ComponentContainer componentConatiner = ComponentContainer.getInstance();
        PathHelper pathHelper = componentConatiner.getPathHelper();
        ClassPathHunter classPathHunter = componentConatiner.getClassPathHunter();

        SearchForPathCriteria criteria = SearchCriteria.forPaths(
            //Here you can add all absolute path you want:
            //both folders, zip and jar will be recursively scanned.
            //For example you can add: "C:\\Users\\.m2"
            //With the row below the search will be executed on runtime Classpaths
            pathHelper.getMainClassPaths()
        ).allThat(
            cls -> cls.getName().equals("Finder")       
        );        

        SearchResult<Class<?>, File> searchResult = classPathHunter.findBy(criteria);
        return searchResult.getItemsFound();
    }

}
```