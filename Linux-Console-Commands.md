**all commands are written for a bash terminal**

## Table of contents
1. [Must know](#1-Must-know)
2. [Navigation and direction commands](#2-Navigation-and-direction-commands)
3. [[Reading and viewing files]](#3-Reading-and-viewing-files)
4. [[Searching and organizing information]](#4-Searching-and-organizing-information)
5. [[Text processing and manipulation]](#5-Text-processing-and-manipulation)
6. [[Command and user information]](#6-Command-and-user-information)
7. [[Processes and system monitoring]](#7-Processes-and-system monitoring)
8. [[Privileges and permissions]](#8-Privileges-and-permissions)
9. [[File management]](#9-File-management)
10. [[Specialised tools useful for cybersecurity]](#10-Specialised-tools-useful-for-cybersecurity)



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

Example use of cut:

``` cut -d: -f1 /etc/passwd ```

-d: means the colon is the delimiter

-f1 means extract the first field

Useful to extract usernames from /files/passwrd

Example use of tr:

``` echo "hello" | tr 'a-z' 'A-Z' ```

Converts lower case letters into upper case

Example use of sed:

``` sed 's/error/warning/g' logfile.txt ```

Replaces every occurrence of error with warning in the output

Example use of awk:

``` awk '{print $1}' access.log ```

Prints the first whitespace-separated field of every line

Useful to extract usernames, filtering logs, manipulating text and analysing network traffic records

## 6. Command and user information

| Command | What it does | Example |
| --- | --- | --- |
| xargs | Converts input into arguments for another command | cat files.txt \| xargs ls |
| which | Shows the location of an executable | which python |
| id | Displays user and group IDs |id |
| whoami |Shows the current username | whoami |

which: Useful for investigating PATH hijacking. It shows which executable will be found through your current PATH

id: Helps identify your privileges and group memberships

whoami: Identifies current user

xargs: Helps process large lists of files or other command output

## 7. Processes and system monitoring

| Command | What it does | Example |
| --- | --- | --- |
| ps |Displays running process | ps aux |
| kill | Sends a signal to a process, often to terminate it | kill 1234 |
| dmesg | Displays kernel messages | dmesg |

``` ps aux ``` 

Lists running processes, including their users and resource usage 

``` kill 1234 ``` 

Sends the default termination signal (SIGTERM) to process 1234

``` dmesg | tail ``` 

Displays latest kernel messages

Can be used to investigate suspicious processes, monitoring system activity, and troubleshooting possible security incidents 

## 8. Privileges and permissions

| Command | What it does | Example |
| --- | --- | --- |
| sudo | Runs a command with elevated privileges, subject to authorization | sudo apt update | 
| chmod | Changes file permissions | chmod 755 script.sh |

Linux permissions determine who can read, write or execute files

## 9. File management

| Command | What it does | Example |
| --- | --- | --- |
| cp |copies files or directories | cp usernames.txt backup.txt |
| mv | Moves or rename files | mv oldname.txt newname.txt |
| rm | Removes files or directories | rm passwrds.txt | 
| touch | Creates an empty file or updates timestamps | touch mynotes.txt |

Can be used to manage evidence, organising investigation files and examine file timestamps 

IMPORTANT: Be careful when using rm, and recursive delete (rm -r). AKA it deletes a directory and everything inside it, including files and subdirectories. Accidentally specifying the wrong directory can cause serious data loss, generally cannot easily be restored


## 10. Specialised tools useful for cybersecurity


| Command | What it does | Example |
| --- | --- | --- |
| jq | Reads and processes JSON data | jq '.users' data.json |
| file | identifies a file's actual type | file totally_not_suspicious_file! |
| strings | Extracts readable text from binary files | strings program.exe |

Examples of commands:

jq

``` cat data.json | jq '.username' ```

Extracts the value of the username field from JSON data

file

``` file totally_not_suspicious_file! ```

Identifies whether a file, for example, is an executable, PDF, image or text file

strings

``` strings suspicious.exe ```

Extracts readable text from an executable. This can reveal URLs, filenames, error messages, or other clues about potentially malicious software

In terms of cybersecurity, these commands can do malware analysis, examine suspicious files and analysing API responses. 