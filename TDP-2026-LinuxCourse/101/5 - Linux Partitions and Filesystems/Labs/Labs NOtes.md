# Lab – First Steps with the Linux Console

Lab link: [First Steps with the Linux Console](https://app.qa.com/lab/first-steps-linux-console/session-page/?context_id=8&context_resource=lp&program=7f18f7cf-ddca-4ad9-b615-5d6178b01496#)

**Steps**

1. [Introduction to the Linux Command Line Interface (CLI)](#step-1--introduction-to-the-linux-command-line-interface-cli)
2. [Listing Files, Navigating Directories, and Displaying File Content](#step-2--listing-files-navigating-directories-and-displaying-file-content)
3. [Managing Files, Directories, and Permissions](#step-3--managing-files-directories-and-permissions)
4. [Monitoring and Managing Processes](#step-4--monitoring-and-managing-processes)

---

## Step 1 – Introduction to the Linux Command Line Interface (CLI)

### Introduction

![Terminal](https://assets.platform.qa.com/bakery/media/uploads/lab-step/terminal-eb9a467d-1c6e-4ca9-81cc-0764b0554e1e.png)

Linux is an Operating System that is widely used on servers. When Linux is distributed for use on servers it usually does not include a Graphical User Interface (GUI), instead, it provides a Command-Line Interface (CLI). Most tasks that can be done with a GUI can also be accomplished with a CLI.

Command-line interfaces have a long history. When computing was very new, in the 1970s and early 1980s, most Unix-like operating systems did not have GUIs available.

A command-line interface is a tool into which you can type textual commands to perform specific tasks. Often when controlling a computer by typing, tasks can be performed more quickly and more efficiently than when using a GUI. In addition, tasks implemented by textual commands can often easily be automated by using tools and loops, and other CLI features.

The application that accepts your typed commands and displays data on your screen is called a Shell. There are many different varieties of shell that you can choose from, but the most common one, the one you are most likely to encounter, is called Bash. Bash is short for Bourne Again Shell, it is an enhanced version of the original Unix shell program sh, written by Steve Bourne.

In this lab, you will get familiar with basic Linux shell commands.

### Instructions

1. Wait for the Environment to load:

   ![Environment loading](https://assets.platform.qa.com/bakery/media/uploads/blobid1-c12b36f7-834e-4121-9ad9-14730e93cde5.png)

2. To log in, enter _ca_ and press enter.

   You will be placed at the command-line:

   ![Command line](https://assets.platform.qa.com/bakery/media/uploads/content_engine/image-2b9a5683-f355-4f69-ba8d-0e1f837a9adc.png)

---

## Step 2 – Listing Files, Navigating Directories, and Displaying File Content

### Introduction

In this lab step, you will learn how to list files in different ways, move between directories on the file system, and you will see how to display the contents of a file.

### Instructions

1. To view the current directory you are in, type `pwd`, and press enter.

   You will see the name of a directory printed in response.

   `pwd` is an acronym for "present working directory".

2. To view a manual for the `pwd` command, enter `man pwd` and press enter.

   This command will open a manual page, often shortened and referred to as a "manpage". A manpage documents the behavior and usage of a specific command.

   If a manpage is larger than terminal size, you can navigate up or down using the arrow keys to move one line at a time, or using the PageUp and PageDown keys to move a page at a time.

3. To exit the manpage, press `q`.

   You will see the command-line again.

   If you have a question about what a command does or how to use it, the command's manpage can provide the answer. All of the commands you will enter in this lab have manpages available.

   Feel free to view the manpage of each command by typing `man <name of command>` as you progress through this lab.

4. To list the contents of this directory, enter `ls`.

   You will not see any files or directories listed. This directory is empty.

   `ls` is an abbreviation of "list". Commands are often abbreviated or use an acronym to reduce the amount of typing needed.

5. To create a file, enter `touch lab-file`.

   You will not see any response after entering this command. Often, a Linux command will only print a response if it is unsuccessful.

   The `touch` command's primary purpose is to update the timestamp of a file. If the file to be updated doesn't exist, as is the case here, the `touch` command will create an empty file.

6. List the contents of the directory again by entering `ls`.

   This time you will see the file you created with the `touch` command.

7. To see the size of the file, enter `ls --size`.

   Because the file is empty, you will see zero displayed:

   ![ls --size output](https://assets.platform.qa.com/bakery/media/uploads/blobid1-34631f7a-7436-460a-b584-f458ef05ff9f.png)

   > _Tip_: `--size` can be shortened to `-s`, many command options have a short form. They are documented in the command's manpage.

8. To create a "hidden" file, enter `touch .hidden-lab-file`.

9. List the contents of the directory again with `ls`.

   You will not see the file you just created.

   Most operating systems support hiding files and directories. You may be familiar with the concept in macOS or Windows.

   In Linux, any file or directory that begins with a period character is hidden. Hiding files and directories is commonly used to protect sensitive or system filesystem objects from accidental changes.

10. To list hidden files, enter `ls --all`.

    You will see a number of files listed, including the .hidden-lab-file and lab-file files you created:

    ![ls --all output](https://assets.platform.qa.com/bakery/media/uploads/blobid2-17c3d6bf-292d-440e-9f3c-fc896403fef4.png)

    There are two directories named `.` and `..` and they are colored blue because they are directories and not files. These are special filesystem objects that exist in every directory.

    The single period is a shorthand for the current directory, and the double period is a shorthand for the parent directory. You will use these again later in the lab.

    The other files are created by default by the Bash shell and contain shell configuration data.

    > _Note_: `--all` is commonly shortened to `-a`.

11. To see more information about all the files, enter `ls -l --all`.

    You will see each filesystem object displayed on one line with the following information:

    ![ls -l --all output](https://assets.platform.qa.com/bakery/media/uploads/blobid5-4d1747fa-4a42-4623-9a6a-e3ef5f41d00b.png)

    - Permissions (these will be explained in detail later in the lab)
    - The user and group that owns the file
    - The size of the file or directory in bytes
    - A timestamp showing when the directory or file was last modified
    - The name of the file or directory

    The `-l` option tells the `ls` command to print the filesystem objects in "long format".

    The `ls` command has many more options, view the manpage to see them all.

    Next, you will see how to move between directories.

12. To move to the root directory of the filesystem, enter `cd /`.

    By default, when you open a terminal, you will be in the "home" directory of your user (in this case "/home/ca"). By issuing this command, you have moved to the root directory.

    `cd` is short for "change directory".

13. To see all the top-level directories and filesystem objects, enter `ls` again.

    You will see a number of directories listed:

    ![Top-level directories](https://assets.platform.qa.com/bakery/media/uploads/blobid6-9ea68439-ec09-4a08-acfa-fe98ac48b5f6.png)

    The details and purposes of these directories are beyond the scope of this lab. But at a high level, you should know that these contain all the files required for the operating system to function.

    As you change directories in this lab, feel free to issue the `ls` command to inspect the contents of each directory.

14. To return the previous directory (your user's home directory), enter `cd`.

    You can also enter `cd ~` to achieve the same thing. The tilde symbol is a shortcut for your user's home directory.

15. To navigate to the parent directory of the directory you are currently in, enter `cd ..` in the terminal.

    The double period is the directory you saw earlier when you listed hidden files in your home directory.

16. To navigate back to the previous directory you were in, enter `cd -`.

    When you change directory, the shell keeps track of the directory you were previously in. This command is making use of this feature.

17. To navigate through multiple directory levels at once, enter `cd /var/log`.

    This is an example of specifying a full path to change to a directory under the `/var` directory.

18. To return to your home directory enter `cd`.

    Next, you will create a file containing some text and display its contents.

19. To create a file containing a line of text, enter the following command:

    ```bash
    echo "Lorem ipsum dolor sit amet, consectetur adipiscing elit." > text-file
    ```

    There are two parts to this command.

    The first is the `echo` statement, this simply outputs whatever argument you give it.

    The second part is `> text-file`. This is called a redirect. The output of the echo statement is being redirected into a file called `text-file`. In this case, because the file doesn't exist, it is created by the redirect.

    Because redirects are a feature of the Bash shell, the documentation for them can be found in the bash manpage (enter `man bash`) in the REDIRECTION section.

    > _Optional_: Try issuing the echo statement without the redirect.

    > _Note_: In the Windows operating system, files usually have an extension at the end of the filename, such as `.txt` for a text file or `.exe` for an executable file. In Linux, the convention is to not use a file extension in the filename. Though you should know that there is nothing preventing you from using one when you create files.

20. To display the contents of the file in the terminal, issue `cat text-file` in the terminal.

    You will see the line of text from the previous instruction displayed.

    `cat` was originally created to join (concatenate) files together. It can still be used for this purpose. Commonly though, it is used to display the contents of a single file in the terminal.

    > _Optional_: To see an example of concatenating the contents of two files, issue `cat .bash_profile text-file`. You will see the contents of the hidden configuration file and then the contents of the file you created. The output of this command could be redirected into a new file if desired.

21. To add ten lines to the text file, enter the following command:

    ```bash
    for i in {1..10}
    do
       echo "$i. Lorem ipsum dolor sit amet, consectetur adipiscing elit." >> text-file
    done
    ```

    This command is using a for loop to run the same command multiple times. It is also using a Bash variable to number each line that is added to the text file.

    For loops are beyond the scope of this lab, however, if you want to read more about them, they are documented in the Bash manpage. They are also covered in the [LPIC-1 102 Linux certification - Linux shells, scripting, and databases (1 of 6)](https://app.qa.com/course/lpic1-linux-shells-scripting-and-databases/linux-scripts-control-structures-1/) Cloud Academy course.

    This command is also using a different type of redirect from the previous instruction. `>>` means append (add) to the end of the file if it already exists. Whereas a single `>` redirect will overwrite the contents of the existing file.

22. To view the contents of the text file, enter `cat text-file` again.

    You will see eleven lines of text, the first unnumbered and the proceeding ten lines:

    ![cat text-file output](https://assets.platform.qa.com/bakery/media/uploads/blobid7-2c3ce588-41e9-4f56-8e62-3ba1db3b7019.png)

23. To view the last three lines of the file, enter `tail --lines=3 text-file`.

    The `tail` command displays a specified number of lines from the end of a file. By default, it will display the last ten lines if no `--lines` option is provided.

    `tail` is commonly used with the `--follow` option to monitor a file that is frequently being updated. This option will keep displaying new lines as they are added. Usually, the follow option is used on a log file that is constantly being written to.

    > _Note_: The `--lines=3` option can be shortened to `-n 3`.

    > _Optional_: The opposite of the `tail` command is the `head` command. Try displaying the first three lines of the text file using it.

---

## Step 3 – Managing Files, Directories, and Permissions

### Introduction

In this lab step, you will see how to copy and move files, delete files and directories, and you will see how to change the permissions of files and directories.

### Instructions

1. To create a copy of the lab-file, enter `cp lab-file lab-file-copy`.

   This command creates an exact copy of the file and does not change or affect the original file.

2. To be prompted before overwriting an existing file, enter `cp --interactive lab-file lab-file-copy`.

   The `--interactive` option can be shortened to `-i`.

3. Press `y` to confirm that you want to overwrite the file.

   The `cp` command also has the `--no-clobber` option (can be shortened to `-n`) which will prevent overwriting an existing file without prompting or notifying you.

4. To create a directory, enter `mkdir lab-directory`.

   `mkdir` is short for "make directory".

5. To create some files in the directory, enter the following commands:

   ```bash
   touch lab-directory/file1
   touch lab-directory/file2
   touch lab-directory/file3
   ```

6. To try copying the directory, enter `cp lab-directory lab-directory-copy`.

   You will see a message telling you that the directory has not been copied:

   ![cp omitting directory](https://assets.platform.qa.com/bakery/media/uploads/blobid1-cce60959-7d55-4921-98f8-e9f11ae9a580.png)

   With no options specified, the `cp` command will only copy files and omit directories.

7. To copy the directory enter `cp --recursive lab-directory lab-directory-copy`.

   The command will succeed and the directory will be copied. You can Issue the `ls lab-directory-copy` command to verify.

   Next, you will see how to rename a file or directory.

8. To rename a file, enter `mv lab-file lab-file-2`.

   `mv` is short for "move".

   If you issue the `ls` command now, you will see `lab-file` is not listed, and a file with the new name is present.

9. To move a file into a directory, enter `mv lab-file-2 lab-directory`.

   You can issue `ls lab-directory` to verify that the file has been moved into the directory.

   Next, you will learn how to remove files and directories.

10. To remove a single file, enter the following command `rm lab-file-copy`.

    You will not see any response, this means the command succeeded.

    > _Optional_: Try removing a file that doesn't exist to see what happens.

11. To try and remove a directory, enter `rmdir lab-directory`.

    You will see a message that the directory is not empty, and the directory won't be removed:

    ![rmdir directory not empty](https://assets.platform.qa.com/bakery/media/uploads/blobid2-e657cc00-1532-4ee8-89c0-7119da905ff7.png)

12. To empty the directory, enter `rm lab-directory/*`.

    Again, no response will be displayed, meaning the command was successful.

    The asterisk at the end of the command is a wildcard. It means delete all files inside that directory.

13. To remove the empty directory, re-issue the `rmdir lab-directory` command.

    The directory will be successfully removed now that it is empty.

    Next, you will learn about managing permissions for files and directories.

14. To see the permissions of the text file, enter `ls -l text-file`.

    Permissions can be represented in two different ways, in octal format or alphabetically. The `ls` command displays them alphabetically.

    The text file will have the permissions alphabetically displayed as `-rw-rw-r--`. This permission format has two parts:

    - The first character shows whether the filesystem object is a file or directory
      - For a file, this character will be a `-`, for a directory, it will be a `d`
    - Then there is a string of characters like `rw-rw-r--`
      - This is three groups of three characters
      - Each group of characters shows the permissions for:
        - User (the user that owns the file)
        - Group (the group that owns the file)
        - Other (other users and groups)

    In a group of three characters, the characters correspond to the following:

    | Character | Permission |
    |---|---|
    | `r` | Read |
    | `w` | Write |
    | `x` | Execute |

    If any of the above is a dash, then that permission is denied.

15. To display the permissions in octal format, enter `stat -c '%a' text-file`.

    You will see 664 displayed. The stat command is used to display the status of a file or the file system.

    The octal permission of a file is determined in the following way:

    Each permission (read, write, execute) is represented with the binary representation of the initial letter:

    | Permission | Value |
    |---|---|
    | `r` | 4 |
    | `w` | 2 |
    | `x` | 1 |

    To get the octal permission, you add the numbers together. For example:

    | Combination | Octal |
    |---|---|
    | r+w+x | 7 |
    | r+w | 6 |
    | r+x | 5 |
    | r | 4 |

    If you want a file to have the following permissions:

    - Read, Write, and Execute for the user
    - Read and Execute for the user's group
    - Read for other users and groups

    The octal permission would be 754.

    The permission of text-file is 664, which means:

    - The user and user's group has Read and Write permission (66)
    - Other users and groups have Read permission (4)

16. To change the permission of the text-file, enter `chmod 764 text-file`.

    You have changed the permission of the file so that your user can execute the file as well as read it and write to it.

    You can verify the octal format by entering `stat -c '%a' text-file` and you can see the alphabetic representation by entering `ls -l text-file`.

    > _Tip_: You can easily re-issue a command by pressing the up arrow key to cycle through previously entered commands.

17. Try executing the file by entering `./text-file`.

    You will see the following output:

    ![Executing text-file](https://assets.platform.qa.com/bakery/media/uploads/blobid6-4fe83803-a784-42bd-aa03-eb8739e84bbe.png)

    Each line of the file has been interpreted by the shell. Because the lines are not valid commands, the shell reports command not found for each line.

    If the file contained valid commands, they would be executed one by one.

    > _Optional_: Try removing the execute permission from the file for your user using the `chmod` command, and then executing the text-file again.

    You can also set, add, or remove file permissions using the alphabetic syntax.

18. To remove write permission from the group, enter `chmod g-w text-file`.

    You have removed the write permission from the group. Feel free to use the stat command to verify the octal permissions have changed.

19. To change the permissions back, enter `chmod g+w text-file`.

    When using the alphabetical representation of file permissions, the syntax is `chmod (u/g/o/a)(+/-)(r/w/x) filename`.

    `a` means all. So `chmod a+w text-file` will add the write permission to the user, group, and other users and groups.

    This method of changing a file's permissions does not require you to know the octal representation of the read, write, and execute permissions.

    Next, you will learn how to change the owner of a file.

20. To change the file to owned by the root user, enter `sudo chown root text-file`.

    `sudo` is a command that lets you execute another command as another user. By default, without another user specified, it will execute the second command as a superuser. In most Linux distributions, the superuser will be the root user.

    The root user has full permissions over a system. It can read, change, and delete any file. Because the root user is so powerful, it's a good security practice to use a non-privileged user normally and use `sudo` only when you need full permissions.

    `chown` is an abbreviation of "change owner".

21. To verify the change of ownership, enter `ls -l text-file`.

    You will see root as the owner.

    Notice that after root, ca is displayed. A file is owned by both a user and a group.

22. To change both the user and the group, enter `sudo chown root:root text-file`.

    Now, if you re-issue `ls -l text-file`, you will see the group has changed to root as well.

---

## Step 4 – Monitoring and Managing Processes

### Introduction

In this lab step, you will see how to inspect a Linux system's free memory, list running processes, and you will learn how to find out how much disk space is being used.

### Instructions

1. To see details about the system's memory, enter `free`.

   This command displays the amount of free and used memory. This information is useful when troubleshooting or capacity planning.

   By default, the memory is displayed in bytes. These days, now computers have many more times the memory they had thirty for forty years ago, bytes can be hard to interpret.

2. To see the memory in human-readable units, enter `free --human`.

   This option automatically picks the most suitable units depending upon the amount of memory for each field. Most of them will be gigabytes (G). The used swap memory will be displayed in megabytes (M).

   > _Optional_: You can also tell `free` which units you want. Look at the manpage to see how.

3. To see information about the processes running, enter `top`.

   This command displays system information along the top of the screen, and then a list of processes below. This list is in order of CPU usage by default and will update every few seconds.

   Notice the load averages in the system information area. These are three numbers that represent the average system load over the last one, five, and fifteen minutes.

   Load averages are calculated based on a combination of CPU usage, and how many system threads are waiting to use the CPU. You can think of them as a measure of system contention.

   It's often not useful to compare load averages across different computers, as many factors will contribute to the number being different. The most important factor is how many cores the CPU has as this determines how many processes can run simultaneously.

   If the one-minute load is higher than the fifteen-minute load, then this indicates that the load is increasing. If the opposite is true, that indicates that the load is decreasing.

4. To order the processes by the amount of memory used, press `M`.

5. To exit top, press `q`.

6. To start a process that will run in the background and sleep for ten minutes, enter the following command:

   ```bash
   bash -c 'sleep 600' &
   ```

   This command starts a new Bash shell and executes the sleep command for six hundred seconds (ten minutes). The ampersand at the end of the command tells Bash to run the command as a background job.

7. To list running processes for your user, enter `ps`.

   Unlike top, `ps` returns you to the shell after displaying a snapshot of the running processes.

   Notice the fields listed for each process:

   | Field | Meaning |
   |---|---|
   | **PID** | This is the Process Id, each process running is given a unique Id when it starts |
   | **TTY** | This is the terminal that started the command. It is possible for a system to have multiple users with different terminals, or one user with multiple terminals open |
   | **TIME** | This is the amount of CPU time being used by the process |
   | **CMD** | The name of the command |

8. To stop the sleep process, type `kill <PID>` replacing `<PID>` with the PID of the sleep process in the ps output.

   The kill command terminates a process. This command should be used with care, if used on a real workload it has the potential to lead to system instability and data corruption.

   Different types of kill signal can be sent to processes, applications can listen for different signals and respond in different ways. Type `kill -l` to see the full list.

   To verify that the sleep process is no longer running, re-issue `ps`.

9. To see disk usage, enter `df`.

   You will see a list of partitions, used and available disk space, percentage used, and the mount point for the partition.

   As with free, the numbers are in bytes.

10. To see the disk usage in more human-friendly units, enter `df --human-readable`.

    `--human-readable` can be shortened to `-h`.

11. To see an estimate of disk usage for a particular directory, enter `du --human-readable`.

    This will show the usage for the current directory.

    > _Optional_: To see how much space the system log files are using, enter `du -h /var/log`.
