## Basic Commands

### Show pathname of current directory:
<pre>$ pwd</pre>

### List files:
<pre>$ ls</pre>

### Make a directory:
<pre>$ mkdir directory-name</pre>

### Change directory:
<pre>$ cd directory-name</pre>

### Change directory back to home directory:
<pre>$ cd</pre>

### Copy a file:
<pre>$ cp old-filename new-filename</pre>

### View a file:
<pre>$ cat filename</pre>

### Edit a file:
<pre>$ vi filename</pre>

### Delete a file:
<pre>$ rm filename</pre>

### Delete a directory (recursively):
<pre>$ rm -R directory-name</pre>
*All files and subdirectories are deleted

### Move a file:
<pre>$ mv old-filename new-filename</pre>


## Help with Commands

### Man Pages:
The man command will give usage information for any UNIX command.
Press space bar or enter to page through man page.
Type q to quit.

<pre>$ man ls</pre>

<pre>LS(1)                                                      User Commands                                                      LS(1)

NAME
       ls - list directory contents

SYNOPSIS
       ls [OPTION]... [FILE]...

DESCRIPTION
       List  information  about the FILEs (the current directory by default).  Sort entries alphabetically if none of -cftuvSUX nor
       --sort is specified.

       Mandatory arguments to long options are mandatory for short options too.

       -a, --all
              do not ignore entries starting with .

       -A, --almost-all
              do not list implied . and ..

       --author
              with -l, print the author of each file

       -b, --escape
              print C-style escapes for nongraphic characters

       --block-size=SIZE
              scale sizes by SIZE before printing them; e.g., '--block-size=M' prints sizes in units of 1,048,576 bytes;  see  SIZE
              format below

       -B, --ignore-backups
              do not list implied entries ending with ~

       -c     with  -lt:  sort  by, and show, ctime (time of last modification of file status information); with -l: show ctime and
              sort by name; otherwise: sort by ctime, newest first
...

Manual page ls(1) line 1 (press h for help or q to quit)
</pre>

### Unix command help:
Most commands offer a quick help (as opposed to the full man page from above).

<pre>$ ls --help</pre>

<pre>Usage: ls [OPTION]... [FILE]...
List information about the FILEs (the current directory by default).
Sort entries alphabetically if none of -cftuvSUX nor --sort is specified.

Mandatory arguments to long options are mandatory for short options too.
  -a, --all                  do not ignore entries starting with .
  -A, --almost-all           do not list implied . and ..
      --author               with -l, print the author of each file
  -b, --escape               print C-style escapes for nongraphic characters
      --block-size=SIZE      scale sizes by SIZE before printing them; e.g.,
                               '--block-size=M' prints sizes in units of
                               1,048,576 bytes; see SIZE format below
  -B, --ignore-backups       do not list implied entries ending with ~
  -c                         with -lt: sort by, and show, ctime (time of last
                               modification of file status information);
                               with -l: show ctime and sort by name;
                               otherwise: sort by ctime, newest first
...
</pre>

## Permissions

### Change permissions:
<pre>$ chmod</pre>

Arguments to chmod command: ugo+-rwx

ugo are user, group and other; rwx are read, write and execute

### Add execute permission for yourself:
<pre>$ chmod u+x filename</pre>

### Remove read, write and execute for group and other from a directory and its contents:
<pre>$ chmod -R go-rwx directory-name</pre>