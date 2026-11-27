# File Management

- File Management refers to creating, viewing, editing and managing files and directories.
- Everything in Linux is treated as a file, including regular files, directories, hardware devices and even processes.
- Any file or directory whose name begins with a dot (.) is hidden (e.g., .bashrc).

## Types of files

- Regular files (`-`): contain text, binary data, or program code.
- Directory files (`d`): contain other files and directories.
- Special files:
  - Character devices (`c`): Keyboard, Mouse.
  - Block devices (`b`): Hard drives.
  - Symbolic links (`l`): Shortcut/reference to another file.
  - Sockets (`s`): For inter process communication.
  - Named pipes (`p`): allow data transfer between processes.

## Navigation and Listing

- `pwd` (print working directory): Shows the current location in the filesystem
- `ls` (List): Lists the contents of a directory. It can print files of present working directory and it can take arguments to print files from another directory.
  - `ls /etc`
  - `ls /home/user/Documents`
  - `ls ../`: parent directory
  - `ls -l`: Long format with details (shows permissions, owner, size, etc.)
  - `ls -a`: Lists all files, including hidden ones.
  - `ls -lh`: Shows file sizes in a human-readable format (e.g., KB, MB).
  - `ls -lt`: Sorts files by modification time, newest first.

```bash
drwxr-xr-x 16 user user 4096 Feb 9 15:05 Documents
-rwxr--r-- 1 user user 1024 Feb 11 10:25 README.md

# File Type (Directory or Regular File)
# permissions (Read, Write, Execute for user, group and others)
# link count (number of hard links to the file)
# owner
# group
# size
# last modified date
# Directory or file name
```

![Long Listing Format](./longlistformat.png)

- `cd` (Change Directory):
  - `cd /path/to/directory`: Go to an absolute path.
  - `cd directory_name`: Go to a subdirectory.
  - `cd ..`: Move up or come back one directory level.
  - `cd` or `cd ~`: Go to your home directory.
  - `cd -`: Move to your previous directory.

## Creation of File and Directory

- `touch filename`: Creates an empty file.
- `mkdir directory_name`: Creates a new empty directory.
  - `mkdir -p path/to/nested/folder`: Creates parent directories if they don't exist. So it creates `path`, `to`, `nested`, `folder` if they don't exist.
   `-p` stands for parent. It tells the command to create any missing parent directories along the way. If the parent exists it doesn't create it again.

## Deletion of File and Directory

- `rm filename`: Remove(delete) a file.
  - `rm -f filename`: Forcefully deletes a file without confirmation.
- `rmdir directory_name`: Remove(delete) an empty directory.
  - `rm -r directory_name`: Recursively remove(delete) a directory and all its contents (use with caution).

## Viewing Files

- `cat filename`: Display the entire file content to the screen.

#### head

- `head` view the start of the file.
- `head README.md`: By default it shows the first 10 lines of the file.
- `head -n 5 filename`: `-n` lets you choose the number of lines. `head -5 filename` shorthand version.
- `head -n -5 filename`: Prints everything except last 5 lines.

#### tail

- `tail` view the end of the file.
- `tail filename`: By default it shows the last 10 lines of a file.
- `tail -n 5 filename`: `-n` lets you choose the number of lines. `tail -5 filename` shorthand version.
- `tail -n +15 filename`: Prints everything from 15th line onwards.
- `tail -f filename`: Follows the file and prints new lines as they are added.

#### Less

- `less` is similar to `cat` but it is more efficient for large files. It allows you to scroll through the file.
- `less filename`: View the contents of a file.

### Copying Files

- `cp` (copy): Copies files or directories.
  - `cp source-filename destination-filename`: Copies the source-filename to destination-filename. If the destination-filename exists, it will be overwritten.
  - `cp file1.txt /path/to/destination`: Copies the file to a destination directory. `cp file1.txt file2.txt /path/to/destination`: Copies the files to a destination directory.
  - `cp -r source_dir/ destination_dir/`: Copies all the files and folder recursively.
  - `cp -i file1.txt file2.txt`: Interactive copy. Prompts before overwriting an existing file.
    - `cp -ri source-directory destination-directory`: Prompts before overwriting an existing file.
  - `cp -v file1.txt file2.txt`: Verbose copy. Shows the files as they are copied.
    - `cp -rv source-directory destination-directory`: Shows the files as they are copied.

## Moving and Renaming Files

- `mv` (move): Moves or renames files and directories.
  - `mv old-dir new-dir`: Renames a directory.
  - `mv oldname.txt newname.txt`: Renames a file.
  - `mv source-dir dest-dir/`: Moves source-dir to dest-dir.
  - `mv source-dir/* dest-dir/`: Moves all the visible files and sub-directories from source-dir to dest-dir.
  - `mv file.txt /path/to/destination`: Moves the file.
  - `mv -i file.txt file2.txt`: Interactive move. Prompts before overwriting an existing file.
  - `mv -v file.txt file2.txt`: Verbose move. Shows the files as they are moved.