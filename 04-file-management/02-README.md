# Searching Files

- `find` searches files based on conditions and performs actions on the results.
- `find` has 3 parts.
  - path: Where to start searching.
  - conditions: Search criteria.
  - action: What to do with the found files.

```bash
find [path...] [conditions...] [action...]
```

## Common Conditions

| Condition         | Description                              |
| ----------------- | ---------------------------------------- |
| `-name "pattern"` | Search by filename (glob).               |
| `-type [d/f/l]`   | Search by type (directory/file/symlink). |
| `-size [+\|-]N`   | Search by size.                          |
| `-mtime [+\|-]N`  | Search by modification time.             |
| `-atime [+\|-]N`  | Search by access time.                   |
| `-user name`      | Search by owner.                         |
| `-group name`     | Search by group.                         |
| `-perm mode`      | Search by permissions.                   |

## Common Actions

| Action            | Description                                                                 |
| ----------------- | --------------------------------------------------------------------------- |
| `-print`          | Print matching file paths, one per line (default if omitted).               |
| `-ls`             | Print detailed file info (permissions, owner, size, date), like `ls -l`.    |
| `-delete`         | Delete matching files or empty directories (always place after conditions). |
| `-exec cmd {} \;` | Run `cmd` once per matched file (`{}` is replaced by the file path).        |
| `-exec cmd {} +`  | Run `cmd` passing many matched files at once (faster).                      |
| `-ok cmd {} \;`   | Like `-exec`, but prompts (`y/n`) before running on each file.              |

> Always quote the pattern.

#### Searching by Name and Type

1. Find a specic file by name inside /home directory
   - `$find /home -name "notes.txt"`
2. Find all JPG files in current directory
   - `$find . -name "*.jpg"`
3. Find all directories name start with "conf" under /etc
   - `$find /etc -type d -name "conf*"`
4. Find only files whose names ends with .log inside /var directory
   - `$find /var -type f -name "*.log"`

#### Searching by Size, Date, and Permissions

1. Find all files larger than 10 KB in the current directory
   - `$find . -SIZE +10k`
2. Find all files modified in the last 7 days
   - `$find /log -mtime -7`
3. Modified in the last 24 hours:
   - `$find /var/www -mtime -1`
4. Accessed more than 30 days ago:
   - `$find . -atime +30`
     > -atime File was read or accessed. -ctime File metadata (like permissions) was changed.

#### Searching by Permissions and Ownership

1. Find all files owned by user "john" in /home
   - `$find /home -user john`
2. Find all files owned by group "developers" in /projects
   - `$find /projects -group developers`
3. Find all files with permission 774 in the current directory
   - `$find . -perm 774`

#### Combining Logic

- -and / -a: (Default) Both conditions must be true.
- -or / -o: Either condition can be true.
- -not / !: Finds files that do not match the criteria.

## Searching inside files

- `grep`: Global Regular Expression Print.
- Searches for text patterns inside files.

```bash
grep [options] [pattern] [file...]

# A file
# Multiple files
# A directory (with -r)
# Standard input (pipe)

# [options]: modify the behavior
# pattern: text or regex you want to search for.
# file: one or more files to search. If no file is given, grep reads from standard input (e.g., piped data).
```

> While combining options order doesn't matter. but it must be before pattern.
> When grep searches for something, it prints the entire line that contains the match

**Why does it show the whole line?**

- Because grep works in a line-by-line manner:
- Read one line
- Check if pattern exists
- If yes → print that line
- Move to next line
- It does NOT print partial content by default.

### grep Options

| Option | Description                                             |
| ------ | ------------------------------------------------------- |
| -i     | Ignore case (case-insensitive search)                   |
| -r     | Recursively search directories                          |
| -n     | Show line numbers                                       |
| -c     | Count the number of matching lines                      |
| -l     | Only list filenames with matches                        |
| -w     | Match whole words only                                  |
| -v     | Invert match (show lines that do not match the pattern) |
| -A NUM | Show NUM lines after the match                          |
| -B NUM | Show NUM lines before the match                         |
| -C NUM | Show NUM lines before and after the match               |

### Examples

- `grep "root" /etc/passwd`: Searches for the word **root** inside `/etc/passwd`.
- `grep "error" *.log`: Searches for “error” in all .log files in the current directory.
- `grep -i "error" server.log`: Finds error in server.log in the current directory irrespective of case.
- `grep -n "error" app.log`: It shows the line number of the match.
- `grep -c "error" app.log`: Counts the number of lines that contain the word “error” in app.log.
- `grep -v "error" app.log`: Shows lines that do not contain the word “error”.
- `grep -r "error" /var/log`: Recursively searches for “error” in all files under the /var/log directory.
- `grep -w "error" app.log`: Matches the whole word “error” (not substrings like “terror”).
- `grep -A 3 "error" app.log`: Shows 3 lines after each match.
- `grep -B 2 "error" app.log`: Shows 2 lines before each match.
- `grep -C 1 "error" app.log`: Shows 1 line before and after each match.

#### Real-world Examples

- Check container logs
  - `$docker logs container_name | grep ERRORCheck container logs`
- Lists all processes and filters for those containing “nginx”.
  - `ps aux | grep "nginx"`
- Displays all lines containing “error” (case-insensitive) from syslog.
  - `cat /var/log/syslog | grep -i "error"`

### grep with Regular Expressions

- `grep "^root" /etc/passwd`: Finds lines starting with “root” in `/etc/passwd`.
- `grep "root$" /etc/passwd`: Finds lines ending with “root” in `/etc/passwd`.
- `grep "r[ao]t" /etc/passwd`: Finds lines containing “rat” or “rot” in `/etc/passwd`.
- `grep "r.t" /etc/passwd`: Finds lines containing “rat”, “rot”, “rut”, etc. (any single character in place of the dot).
- `grep "r.*t" /etc/passwd`: Finds lines containing “rat”, “root”, “rtt”, etc. (any sequence of characters between “r” and “t”).

### When to use `find` vs `grep`

- Use `find` when you need to search for file.
- Use `grep` when you need to search inside file.
- You will use both when you need to search for file and inside file.
  - example: `find /etc -name "*.conf" | xargs grep "error"`
