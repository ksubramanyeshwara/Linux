# User Management

- Linux is a multi-user operating system, meaning multiple users (or services) can operate on a system simultaneously.
- User management is the process of controlling who can access the system, what they can do, and where they can do it.
- User management in linux involves
  - Creating, modifying, securing, deleting user accounts and groups.
  - Controlling authentication and authorization.
  - Managing user and group permissions.
- Proper user management ensures security, controlled access, separation of user data and privileges.
- In linux, every process and file owned by the user and every user belong to one or more groups.

- `whoami`: Prints the current user name.
- Each user is identified by a unique **User ID (UID)** and **Group ID (GID)** not just by their username. Use `id -u username` to check UID and use `id -g username` for GID.

## What is a Linux user?

A Linux user is an identity that the OS uses to identify a person, process, or service.

## Types of Users

1. **Root User**: Full system control. UID is always 0.
2. **System Users**: Users created by the system for services and applications. UID ranges from 1 to 999. `/sbin/nologin` or `/sbin/false` basically it prevents anyone opening a terminal.
3. **Regular Users**: Users created by the administrator for daily tasks. UID starts from 1000 and above. First user created during installation typically gets UID 1000. `/bin/bash`

### Why separate system users?

1. **Least Privilege**
   - Each service runs as its own restricted user instead of root.
   - If the service is compromised, the attacker only gets that user's privileges — not full root access.
   - Example: If a web server (`www-data`) is hacked, the attacker cannot read `/etc/shadow` or install software.

2. **Isolation**
   - Each service has its own user, so its files and processes are separated from other services.
   - One compromised/broken service cannot interfere with another's files or processes.
   - Example: `postgres` data files can only be accessed by the `postgres` user, not by the web server user.

3. **Auditability**
   - System logs record which user each process/action belongs to.
   - Easy to trace which service did what (`ps -u www-data`, `journalctl _UID=<uid>`).

> Principle: Run services with the minimum privileges needed, never as root unless absolutely required.

## Types of Identity Files

1. `/etc/passwd`: Stores all user accounts information (username, uid, gid, home directory, login shell, etc.)
2. `/etc/shadow`: stores hashed password and password aging information. (Only root user and in debian/ubuntu shadow group members can read it)
3. `/etc/group`: stores group information (group name, gid, group members, etc.)

## Checking the existing users

- `ls -l /home`: prints all the users in the home directory.
- `cat /etc/passwd`: prints all the users information.
- `sudo cat /etc/shadow`: prints all the users with their hashed password.
- `cat /etc/group`: prints all the groups information.
- `id username`: prints the UID, GID and groups of the user.

```
root:x:0:0:root:/root:/bin/bash

username:link-to-/etc/shadow:user-id:group-id:user-info:user-home-directory:login-shell
This line defines the root user (UID 0), whose password is in /etc/shadow, belongs to group 0, has a home directory at /root, and uses Bash as the default shell.

k-subramanyeshwara:x:1000:1000:K Subramanyeshwara:/home/k-subramanyeshwara:/bin/bash

First linux user that is created during the installation of the system will have the user id as 1000 and group id as 1000.
```

## Creating a user:

### Without a Home Directory

```bash
# creates regular account
useradd username
```

- Creates a user entry in the system but does not create a home directory (`/home/username`).
- Does not set a password.
- Used mostly in scripts or automation.

```bash
cat /etc/default/useradd
```

- It has the default settings for the useradd command.
- When you run `useradd username` without additional options, the system applies these default values automatically.
- You can modify this file to change default behavior system-wide, rather than specifying options every time they create a user.

### 6 Most Essential Options

- `-m` or `--create-home`: Creates the user's home directory. `useradd -m username`
- `-s` or `--shell`: Specifies the user's login shell. `useradd -m -s /bin/bash username`
- `-c` or `--comment`: Adds user's full name or description. `useradd -m -c "John Doe" username`
- `-G` or `--groups`: Adds the user to supplementary groups. `useradd -m -G sudo,developers username`
- `-p` or `--password`: Sets the user's password (use with caution). `useradd -m -p $(openssl passwd -6 "password") username`
- `-u` or `--uid`: Assigns a specific user ID. `useradd -m -u 1001 username`

## Check Created User:

```bash
id username
```

- Displays the user's UID, GID, and groups.

![New user](image.png)

## Add Password for the User

- Passwords are stored in `/etc/shadow` file.
- Passwords are stored in hashed form.
- Only root user can see the hashed password.

```bash
$ passwd
```

- Sets or updates the current user’s password.
- Asks for the current password and then the new password. If root running it then old password is not asked.

```bash
passwd username
```

- Sets or updates the user’s password.
- Stores user passwords in hashed form.

![Add Password](image-5.png)

## Check Hashed Password

```bash
$ sudo cat /etc/shadow
```

- You can see the hashed password.
- Even root users cannot restore the original password, they can only reset it.

## Delete a User

```bash
userdel username
```

- Removes the user account.
- Does not delete the home directory.

```bash
userdel -r username
```

- Removes the user account and their home directory.
- Use `-r` to delete the home directory and mail spool.

## Create a User with Home Directory

```bash
adduser username
```

- Creates a user and automatically sets up:
  - /home/username
  - User password
  - Default shell
- Recommended for manual user creation.

![alt text](image-1.png)

## Verify User's Home Directory

```bash
ls /home
```

![alt text](image-2.png)

## Switch to a New User

```bash
su - username
```

- Switches to another user account.
- The `-` (hyphen) loads that user’s full environment and home directory.
- Asks for the **target user's password** (need to know their password or use sudo).

## Bare `$` Prompt After Switching — Why It Happens

- If the prompt shows only `$` after switching users, the user was switched correctly, but their **shell environment isn't initialized**.
- Most common cause: the user's login shell is `/bin/sh` (dash) instead of `/bin/bash` — plain `useradd username` on Debian/Ubuntu defaults to `/bin/sh`, and dash reads no `.bashrc` and sets no PS1.
- Check the shell of a user:

```bash
getent passwd username | cut -d: -f7   # shows the login shell field
echo $SHELL                             # shell currently running
```

- Fix it as root, then `exit` and `su - username` again (the running shell won't pick the change up automatically):

```bash
sudo usermod -s /bin/bash username
```

- Other causes: no home directory (`useradd` without `-m` → no `~/.bashrc` copied from `/etc/skel`) or a missing/overwritten `.bashrc`.
- Tip: `su -` requires the target user's password. If you don't know it (e.g., a freshly created user), switch with sudo instead:

```bash
sudo -iu username
```

## Difference between `useradd` vs `adduser`?

- `useradd`
  - It is used when you are writing the shell script.
  - It doesn't take any information and it doesn't create any `/home/user`.
- `adduser`
  - It is used when you create a user manually.
  - It takes lot of info about user and also creates `/home/user.`

# Group Management

- Group is a collection of users.
- Groups are used to manage permissions for multiple users at once.
- Instead of giving permissions one-by-one to 10 users, you:
  - Create a group (e.g., devops)
  - Add users to that group
  - Assign permissions to the group
- Now all users inside the group inherit that access.
- Each user has one primary group and can be part of multiple secondary groups.

## Types of Groups

1. **Primary Group**
   - Every user has one primary group.
   - Created automatically when a user is added.
   - Matches the user’s name (e.g., user `john` has primary group `john`).

2. **Secondary Groups**
   - Users can be added to multiple secondary groups.
   - Used for managing permissions for multiple users at once.

3. **System Groups**
   - Used by services and applications.
   - Not for human users.

## Creating a Group

```
# groupadd groupname
```

- Creates a new group.

## Check Existing Group

```
# cat /etc/group
# getent group
```

- Checks and Lists all groups and their member users.

### Delete a group

`$sudo groupdel groupname`

### Add a User to a Group

```
# usermod -aG groupname username
```

- a stands for "append." This adds the new group to the user's list.
- G specifies the "secondary group."

> Warning: If you forget the -a flag (e.g., usermod -G ...), you will remove the user from all other secondary groups and add them only to this one.

### Remove a User from a Group

```
# gpasswd -d username groupname
```

### List all Groups for a User

```
# groups username
$ sudo id username # UID, Primary GID, All group IDs
```

- Lists the groups that a specific user is part of

### List all Users in a Group

```
# getent group groupname
```

- Lists all users in a specific group.

## SSH (Secure Shell)

- It is an highly secure tunnel for accessing and managing a machine over an unsecured network(internet).
- It allow you to login to another machine, interact with it, and execute commands remotely, as if you were sitting infront of it.
- It encrypts all communication between your local machine and remote machine.
- This prevents eavesdropping, connection hijacking, and other attacks.
- When you use the `ssh` command on your laptop, you are using the SSH client.

## SSHD (Secure Shell Daemon)

- It is a sever side of SSH.
- It is an background service that runs constantly on the remote machine.
- It listens to incoming SSH connection request over a specific network port.
  - When request comes in, it authenticates using password or cryptographic keys and then starts a shell session for them.

## How do you login to Linux OS created in Cloud provider (AWS)?

### On the AWS side

- You launch an EC2 instance (a vertual server), i.e., a Linux Server.
- This linux server comes with pre installed `sshd` and is configured to start automatically when the system boots.
- During instance creation, you generate an SSH key-pair
  - Private key: (.pem or .ppk) → kept securely on your local machine.
  - Public key: Automatically stored in the server under the user's `~/.ssh/authorized_keys` file.
  - The public IP address of the instance.

### On the Local machine side

- You have the private .pem key
- You use the SSH client to securly login to your EC2 linux server
- `ssh -i mykey.pem ec2-user@<YOUR_EC2_PUBLIC_IP>`

## The connection process

- You run the SSH command on your local system.
- The `SSH` client sends a connection request to the instance's public IP on port 22.
- The `SSHD` daemon on the server receives the request.
- `SSHD` checks your public key in `~/.ssh/authorized_keys`.
- If it matches your private key, authentication succeeds.
- `SSHD` opens an interactive shell session → you now control the remote Linux OS.
