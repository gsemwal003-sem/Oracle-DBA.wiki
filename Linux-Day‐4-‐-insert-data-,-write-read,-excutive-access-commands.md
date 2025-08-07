
🔹 1. File Listing and Counting

ls -l | cat > f10010

Lists all files/directories in long format (ls -l) and saves the output to a file named f10010.


ls | wc -l

Lists files and pipes the output to wc -l to count the total number of files and directories.



---

🔹 2. Directory Identification

ls -p

Appends / to directory names to distinguish them from files.


ls -p | grep /

Filters only directories from the list using grep /.



---

🔹 3. File Permissions Structure

Permissions are divided into 3 sets:

User (Owner) – e.g., rwx

Group – e.g., rwx

Others (Public) – e.g., rwx


Symbol	Meaning

r	Read
w	Write
x	Execute


Example:
-rwxr-xr-- means:

User: rwx → read, write, execute

Group: r-x → read, execute

Others: r-- → read only



---

🔹 4. View File Permissions

ls -l f10010

Shows the permissions of file f10010.



---

🔹 5. Changing Permissions with chmod

chmod 765 f10010

Sets:

User: 7 → rwx

Group: 6 → rw-

Others: 5 → r-x



chmod 700 f10010

Only the owner has rwx (read, write, execute) permissions.


chmod -R 760 u001

Recursively (-R) sets permissions on directory u001:

User: 7 → rwx

Group: 6 → rw-

Others: 0 → ---




---

🔹 6. View Running Applications

ps -ef

Shows all currently running processes with full details.



---

🔹 ✅ Additional Useful Commands

Command	Description

ls -lh	Lists files with human-readable sizes (e.g., KB, MB)
chmod +x script.sh	Adds execute permission to a script
chown user:group file	Changes the owner and group of a file
stat filename	Displays detailed file stats including permissions
ps aux	Another way to list all processes
top / htop	Interactive real-time view of running processes
kill <PID>	Terminates a running process by PID
chmod --help	Shows help and explanation for chmod
find . -type f -perm 777	Finds files with 777 permissions
umask	Shows or sets default permission mask for new files
