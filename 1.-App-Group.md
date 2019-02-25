
# App Group #

You do have the support of accessing and communicate between applications if the applications are in the same App Group.

Each application when is running in a separate process, even if the applications are part of the same App Group, 
they do not access each other's directories, but they have access to the Shared Container that has a Sandbox-like directory structure.


# Process structure between Applications #
 ![alt tag](https://github.com/vadeara/CDShare/blob/master/screenshots/ProcessState.png)

First of all, you need to create App Group for your application. Go to <a href="https://developer.apple.com/membercenter/">Apple Developer Member Center</a> and register App Group. Fill the description and identifier and follow the instructions.

![alt tag](https://github.com/vadeara/CDShare/blob/master/screenshots/1.png)
![alt tag](https://github.com/vadeara/CDShare/blob/master/screenshots/2.png)
![alt tag](https://github.com/vadeara/CDShare/blob/master/screenshots/3.png)

After that when you will create an identifier for an application or an extension, don’t forget to enable the service <i>App Groups</i>.

![alt tag](https://github.com/vadeara/CDShare/blob/master/screenshots/4.png)

Then go to the application or the extension and edit services. It’s really simple, see the next screenshots:

![alt tag](https://github.com/vadeara/CDShare/blob/master/screenshots/5.png)
![alt tag](https://github.com/vadeara/CDShare/blob/master/screenshots/6.png)
![alt tag](https://github.com/vadeara/CDShare/blob/master/screenshots/7.png)
![alt tag](https://github.com/vadeara/CDShare/blob/master/screenshots/8.png)
![alt tag](https://github.com/vadeara/CDShare/blob/master/screenshots/9.png)
![alt tag](https://github.com/vadeara/CDShare/blob/master/screenshots/10.png)
![alt tag](https://github.com/vadeara/CDShare/blob/master/screenshots/11.png)
![alt tag](https://github.com/vadeara/CDShare/blob/master/screenshots/12.png)

It’s all settings, now open the Xcode and let’s go to write code.
In the Xcode for the each target enable <i>App Groups</i> in target settings.

![alt tag](https://github.com/vadeara/CDShare/blob/master/screenshots/13.png)
![alt tag](https://github.com/vadeara/CDShare/blob/master/screenshots/14.png)

And please, perform this procedure for all applications or extensions of the App Group. 