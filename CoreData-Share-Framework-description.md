
# CDShare Logic #
A folder will be created in the Shared Container, in that folder the `SQLite` files will be saved and for each application will be created a sub-folder, the sub-folder name will be the bundle ID of each application. 
In these folders, we will save files with a unique name in which they will contain the payload received in the notification with the name `.CoreDataSaveNotification`.

`FolderWatcher` is one of the key components in the `CDShare.framework`.
For each application, we will have a `FolderWatcher`, the `readingEndpoint` we will receive events from each application each time one of the application will write anything in that folder.
For each event will we will process all the files that we did write in that folder.
For each application, we will handle CoreData notification `.CoreDataSaveNotification`, 
if notification contain any changes of the models that we are interest with `.sharedInScopeEntityNames` then,
that notification will be saved in the `writing` folders as a file with a unique name, The writing event will fire a reading event in each other applications.
After reading and merging in the applications the new changes the files are deleted.
 <span style="display:block;text-align:center">![alt tag](https://github.com/vadeara/CDShare/blob/master/screenshots/FrameworkState.png)</span>


# iOS Application states #
Applications in IOS have 5 states, these states are shown in the schematic below:
<br>
 <span style="display:block;text-align:center">![alt tag](https://github.com/vadeara/CDShare/blob/master/screenshots/iOSState.png)</span>
<br>
`FolderWatcher` will work as long as the application is active when it enters the background, `fileDescriptor EventHandler` is put in a queue when the application will come in the active state, events from the queue will be fired.
The `fileDescriptor ` does it automatically you do not have to make any extra handlers.