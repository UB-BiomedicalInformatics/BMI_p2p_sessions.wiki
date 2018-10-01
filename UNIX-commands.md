Show pathname of current directory
<pre>someone@srv-p22-12:~ > pwd</pre>

List files:
<pre>$ ls</pre>

Make a directory:
<pre>mkdir directory-name</pre>

Change directory:
<pre>cd directory-name</pre>

Change directory back to home directory:
<pre>cd</pre>

Copy a file:
<pre>cp old-filename new-filename</pre>

View a file:
<pre>cat filename</pre>

Edit a file:
<pre>vi filename</pre>

Delete a file:
<pre>rm filename</pre>

Delete a directory (recursively):
<pre>rm -R directory-name</pre>
*All files and subdirectories are deleted

Move a file:
<pre>mv old-filename new-filename</pre>

Change permissions:
<pre>chmod</pre>

Arguments to chmod command: ugo+-rwx

ugo are user, group and other; rwx are read, write and execute

Add execute permission for yourself:
<pre>chmod u+x filename</pre>

Remove read, write and execute for group and other from a directory and its contents:
<pre>chmod -R go-rwx directory-name</pre>

Man Pages:

The man command will give usage information for any UNIX command.
Press space bar or enter to page through man page.
Type q to quit.

Example: 
<pre>$ man ls</pre>

