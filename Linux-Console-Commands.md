**all commands are written for a bash terminal**

## Table of contents
1. [Must know](#1-Must-know)


## 1. Must know
| Type | Command | Usecase | usefull flags | Vulnerabilities |
| --- | --- | --- | --- | --- |
| **Manual** | **man `<command>`** | understanding other commands |  | Unknown |
| Navigation | ls | listing all files in the current directory | -a -l | Unknown |
| Navigation | cd `<dir name>` | changing directory |  | Unknown |
| Files | mkdir `<dirname>` | creating a directory |  | Unknown |
| Files | touch `<filename>` | creating a file |  | Unknown |
| Files | cp `<file1>` `<file2>` | copy a file |  | Unknown |
| Files | rm  `<filename>` | deleting a file or folder | -- -f -r | if **rm -rf /** is run with elevated privilages it will delete everything in the root directory|
| Files | chmod `<permissions>` `<file>` | changing file permissions, r-read, w-write, x-execute, + to add, - to remove |  | Unknown |
| History | history | see what commands were run in the terminal |  | Unknown |


## 2. Navigation and direction commands
| Command | What it does | Example |
| --- | --- | --- |
| ls | lists files and directories | ls -la |