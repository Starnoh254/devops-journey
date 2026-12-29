# Commands I used 
- `ls` - to list directories
- `cat` - to show contents of a file , I used it specifically to get the password for level 1
- `ssh user@host -p <your port>` - I used this command to ssh into the server at the specific port
- `cat ./-`  - I used this command to read the contents of a 'dashed filename' . In linux , commands treat anything starting with a '-' as a flag or option ( like ls -l ) rather than a filename
- `file` - I used this command to check the type of data inside a file
- `cat --` -  I used this command to get file contents of a filename with spaces . Use with quotes.
- `ls -a` - I used this command to get a hidden file
- `find` -  I used the find command to search for a specific file  i.e `find . -type f -size 1033c ! -executable` . I used this command to search my current folder and every subfolder inside it for a non-executable file that is exactly 1,033 bytes in size
