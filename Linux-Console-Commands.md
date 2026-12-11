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
| ls | Lists files and directories | ls -la |
| cd | Changes the current directory | cd /home/user |
| pwd | Shows current directory | pwd |
|mkdir | Creates a new directory | mkdir logs |

## 3. Reading and viewing files
| Command | What it does | Example |
| --- | --- | --- |
| cat | Displays entire content of a file | cat passwords.txt |
| less | Display a file one page at a time | less logfile.txt |
| more | Displays a file one screen at a time | more logfile.txt |
| head | Displays the first 10 lines by default | head logfile.txt |
| tail | Displays the last 10 lines by default | tail logfile.txt |

Useful options:
``` 
head -n 5 logfile.txt
tail -n 20 logfile.txt
tail -f logfile.txt 
```
head -n 5: Shows the first 5 lines

tail -n 20: Shows the last 20 lines

-f: Continuously displays new lines as they are added

## 4. Searching and organizing information
| Command | What it does | Example |
| --- | --- | --- |
| grep | Searches text for specific word or pattern | grep "failed" logfile.txt |
| find | Searches for files and directories | find /home -name "*.txt" |
| sort | Sorts lines alphabetically or numerically | sort names.txt |
| uniq | Removes or identifies consecutive duplicate lines | uniq names.txt |

Useful commands for finding suspicious files, searching logs for failed login attempts and identifying repeated IP addresses or events:

``` grep -i "error" logfile.txt ```
Searches for "error", ignoring uppercase/lowercase differences.

``` find / -name "passwords.txt" 2>/dev/null ```
Searches the filesystem for a file called passwords.txt, suppressing permission errors.

``` sort names.txt | uniq ```
Sorts the lines and removes consecutive duplicates, effectively removing duplicates from the output. 

## 5. Text processing and manipulation

Useful when analysing large amounts of information

| Command | What it does | Example |
| --- | --- | --- |
| cut | Extracts specific columns or characters | cut -d: -f1 /user/passwrd |
| tr | Replaces or deletes characters | tr 'a-z' 'A-Z' |
| sed | Searches and modifies text | sed 's/old/new/g' users.txt |
| awk | Processes text using fields and patterns | awk'{print $1}' users.txt |
