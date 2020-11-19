# GGEZ

## Images

Images need to be in a `resources` folder in the same directory as the executable. For easier development we can create a symbolic link to the resources directory in each of the target folders.

Open a `Command Prompt as an administrator` then run this command

```
c:\Users\scgry\Documents\code\brooks_builds\jungle\target\debug>mklink /D resources ..\..\resources

symbolic link created for resources <<===>> ..\..\resources

c:\Users\scgry\Documents\code\brooks_builds\jungle\target\debug>
```
