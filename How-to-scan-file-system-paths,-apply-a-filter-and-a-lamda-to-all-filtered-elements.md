This task can be accomplished by using the **FileSystemScanner**. You can realize this in two different ways:
1. a simple way, by using extending the **FileScanConfig** and
* overriding the methods **getFileNameCheckerForFileSystemEntry** and **getFileNameCheckerForZipEntry** if you use a filter based on file name check (in this case you must call the method **checkFileOptions** method with **FileScanConfigAbst.CHECK_FILE_NAME** parameter

<center>
or
</center>

* overriding the methods **getFileContentCheckerForFileSystemEntry** and **getFileContentCheckerForZipEntry** if you use a filter based on file name check (in this case you must call the method **checkFileOptions** method with **FileScanConfigAbst.CHECK_FILE_SIGNATURE** parameter

than calling the method **toScanConfiguration** with the lambda that will be applied to all filtered items