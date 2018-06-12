Brick Rewrite is written in Java 8 and with that installed, it can be run from the /dist folder in a terminal with the following command:

java − jar Rewrite.jar /filepath/filename.ifc

Some options might be set when running the application. When large IFC files are handled, it should be started with increased memory, using the - Xmx flag as follows:

java − jarXms512m − Xmx3000m Rewrite.jar /filepath/filename.ifc

The -Xmx flag is the maximum memory allocation and -Xms is the initially allocated memory. Both are given in MB as noted by the m after the number.
The first parameter after the application name, is the path to the IFC file that should be translated. The resulting Turtle file will be put in the same location and have the same file name, except from the file extension, which is changed from .ifc to .ttl.
The second parameter can be set as a flag if the application should stay open after execution. This is intended to use for finishing ongoing system measures before termination. Real-time spent on translation is printed when the application finishes and it will terminate when a user presses the enter key. 
Type halt to wait for user input before closing the application:

Example: java − jar Rewrite.jar /filepath/filename.ifc halt