
# iOS Application structure: #
In order to share CoreData between `2*n` applications, we have some impediments.

In iOS, each application is totally isolated from other applications through a Sandbox.
This was intentionally done by Apple for security reasons.
The limits are interprocess communication and accessing directories/files between applications.
Normally you do not have access to the other applications directory structure, outside of the application running process.

# Application directory structure with iCloud: #
 ![alt tag](https://github.com/vadeara/CDShare/blob/master/screenshots/AppStructure2.png)

# Application directory structure without iCloud: #
 ![alt tag](https://github.com/vadeara/CDShare/blob/master/screenshots/AppStructure1.png)