Welcome to the CubeOS wiki!

CubeOS is a shell simulation in which you can create and edit files.


Here are some special features of CubeOS:

## No directories
Currently CubeOS does not have directories.

## .int and .js files
You can create and edit files. You can use any name, but some file types are special:

### .int files
A .int file can only contain numbers. To edit them, you use the `[[INT]]` command.

### .js files
You can write any text into a .js file. But you can run JavaScript in the file with the `[[RUN]]` command.

## HTTP parameters
You can set the http parameter `command` to set a command that gets executed when opening the link.
Example: `?command=echo/Hello`

> [!IMPORTANT]
> In the http parameters the command parameters are seperated by /

## Seperating parameters
Command parameters are seperated by & because when a paramter contains a space it would be counted as 2 parameters.
But sometimes no parameters contain any spaces and then it would be possible to seperate them by space (https://github.com/CleverLemming1337/CubeOS/issues/5)