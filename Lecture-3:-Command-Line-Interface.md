## lecture 3:

### Command Line Interface (CLI):
CLI is a text-based interface where users interact with the operating system by writing commands instead of using a Graphical User Interface (GUI).

There are several reasons to use CLI:
1. Composition: Multiple commands can be combined.
2. Completeness: Access to features and configurations that are not available through GUI.
3. Repeatability: Tasks can be repeated automatically using scripts.
4. Remote Access: Remote machines can be managed through SSH.
5. Stability: Many commands have remained relatively unchanged for decades.

Headless servers are servers that run without a GUI.

### Different Shells:
- Bash: A commonly used shell in Linux.
- Zsh: Similar to Bash and the default shell on macOS.
- PowerShell: A shell that works with .NET objects.
- CMD: An older command line interface for Windows.
- WSL: Allows users to run a Linux environment within Windows.

The main difference between Bash and PowerShell is that Bash pipelines transfer text or bytes, while PowerShell pipelines mainly transfer objects.

### Basic Linux Commands:

| Command | Description |
|---------|-------------|
| pwd | Displays the current working directory |
| ls | Lists files and directories |
| ls -a | Also displays hidden files |
| ls -l | Displays detailed information about files |
| cd | Changes the current directory |
| touch | Creates a file or updates its timestamp |
| mkdir | Creates a directory |
| cp | Copies files |
| mv | Moves or renames files |
| rm | Removes files |
| rm -rf | Recursively removes files and directories without confirmation |
| man | Displays documentation for a command |
| history | Displays previously executed commands |

### Reading and Searching Files:
- cat: Displays the entire contents of a file.
- less: Allows users to navigate through a file without displaying everything at once.
- head: Displays the first lines of a file.
- tail: Displays the last lines of a file.
- tail -f: Monitors new lines being added to a file, useful for logging.
- grep: Searches for specific text or patterns inside files.
- find: Searches for files based on their name, size, permissions or other properties.

The difference between grep and find is that grep searches the contents of files while find searches for the files themselves.

### Pipes:
Pipes allow the output of one command to be used as the input of another command.

1. ls -l: Lists files and their information.
2. sort -nk5: Sorts numerically by the fifth column.
3. tail -n3: Displays the last three lines.

This is a simplified way of finding the three largest entries in a directory.

### Standard Streams:
There are 3 standard streams that a process uses:
- stdin (0): Input received by the process.
- stdout (1): Normal output from the process.
- stderr (2): Error messages from the process.

### Redirection:
Redirection is used to control where output goes or where input comes from.

| Operator | Description |
|----------|-------------|
| `>` | Writes output to a file and overwrites its contents |
| `>>` | Appends output to a file |
| `<` | Uses the contents of a file as input |
| `2>` | Redirects error messages to a file |
| `2>/dev/null` | Discards error messages |
| `tee` | Writes output to a file while also forwarding it |
| `\|` | Sends output as input to the next command |

### Text Processing:
There are several commands used to process text and extract information from files.

- cut: Extracts specific fields or columns from text.
- awk: Works with columns and performs more advanced text processing.
- sort: Sorts lines.
- uniq: Removes adjacent duplicate lines.
- comm: Compares two sorted files.
- sed: Modifies text or replaces specific patterns.
- tr: Replaces or removes individual characters.
- jq: Processes JSON data.

uniq is often used with sort because uniq only compares adjacent lines.

### Globs vs Regular Expressions:
Globs and Regular Expressions are both used to find specific patterns but work differently.

- Globs: Used by the shell to match filenames.
- Regular Expressions (Regex): Used by programs such as grep and sed to find patterns within text.

| Symbol | Glob | Regex (ERE) |
|--------|------|-------|
| `*` | Zero or more characters | Zero or more of the preceding element |
| `?` | Any single character | Zero or one of the preceding element |
| `[a-z]` | One character from a-z | One character from a-z |

### Regular Expressions:

| Symbol | Description |
|--------|-------------|
| `.` | Any single character |
| `^` | Beginning of a line |
| `$` | End of a line |
| `[a-z]` | A character between a and z |
| `[0-9]` | A numerical digit |
| `x*` | Zero or more occurrences of x |
| `x+` | One or more occurrences of x |
| `x?` | Zero or one occurrence of x |
| `(x\|y)` | Either x or y |
| `x{2,4}` | Between two and four occurrences of x |

grep and sed use Basic Regular Expressions (BRE) by default, but the -E flag allows them to use Extended Regular Expressions (ERE).

This finds lines that start with Error: followed by zero or more spaces and one or more digits.

### Quoting:
Quoting is important when working with variables and filenames in Bash.


- `rm $filename`: The shell can interpret this as two arguments, my and file.txt.
- `rm "$filename"`: The shell interprets this as one argument, my file.txt.
- `rm '$filename'`: The shell interprets this literally as $filename.

Double quotes allow variable expansion but prevent word splitting and pathname expansion.

Single quotes also prevent variable expansion.

### JSON Processing:
jq is a command line tool used to read, filter and process JSON data.

| Command | Description |
|---------|-------------|
| `jq . file.json` | Displays JSON in a readable format |
| `jq '.items[]' file.json` | Retrieves all elements from items |
| `jq '.items[].name' file.json` | Retrieves all name values |
| `jq -r '.items[].name' file.json` | Retrieves string values without quotation marks |


This returns all objects from items where the status is failed.

### Hashing:
Hash functions take input and produce a hash value of a fixed length.

Hashing can be used to verify the integrity of data.

- The same input always produces the same hash when using the same hash function.
- A small change in the input usually produces a completely different hash.
- Hashing is not encryption.
- Hash functions operate on exact bytes.


These commands produce different hashes because the first command adds a newline to the input while the second does not.

### Bash Scripts:
Bash scripts allow users to execute multiple commands automatically.

A Shebang tells the operating system which interpreter should be used to execute the script.

To execute the script directly, the file needs execute permission.

This adds .bak to the filenames of all .txt files in the current directory, assuming matching files exist.

### Exit Status:
When a command finishes executing, it returns an exit status.

- 0: The command completed successfully.
- Non-zero: The command returned another status, usually indicating failure.
- `echo $?`: Displays the exit status of the previous command.
- `&&`: Executes the next command if the previous command succeeded.
- `||`: Executes the next command if the previous command returned a non-zero status.
- `$(command)`: Executes a command and uses its stdout as a value.
- `$1`, `$2`: The first and second arguments received by a script or function.

### Bash vs PowerShell:

| Features | Bash | PowerShell |
|----------|------|------------|
| Pipeline | Text streams | Object streams |
| File extension | .sh | .ps1 |
| Text filtering | grep | Where-Object / Select-String |
| Text replacement | sed | -replace |
| Field or property selection | cut / awk | Select-Object |
| Variables | $variable | $variable |

PowerShell has aliases for some Linux commands such as ls, cp and rm, but they do not necessarily support the same flags.

For example, ls -a is used to display hidden files in Linux, while Get-ChildItem -Force is used in PowerShell.

### Command Line Security Vulnerabilities:

- Unquoted Variable Expansion: If a variable is not surrounded by quotation marks, the shell can interpret it as multiple arguments or unexpected flags.

- Curl | Bash Anti-Pattern: Downloading a script from the internet and immediately executing it without inspecting its contents or verifying its source. The script could contain malicious code.

- History File Leaks: If passwords or secrets are written directly into commands, they can be stored in history files such as .bash_history.

- Path Hijacking: The PATH variable tells the shell where to search for executable files. If an untrusted directory appears earlier in PATH, a malicious executable could be executed instead of the legitimate program.

- Permission Laziness: Giving excessive permissions, such as chmod 777, allows everyone to read, modify and execute a file.

- Running as Root: If a process runs as root, a vulnerability within that process can have a much greater impact on the entire system.

- Wildcard Injection: Filenames can be interpreted as command line flags when wildcards are expanded.

- PowerShell Obfuscation: Encoding methods such as Base64 can make malicious commands harder to detect using simple text scanning. Base64 is encoding, not encryption.