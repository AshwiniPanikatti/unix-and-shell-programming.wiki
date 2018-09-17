  A

Displays only files with the specified file attributes. Attributes is a series of letters, each representing an attribute as shown below.
Displays only the names of those directories and files with the attributes that you specify. If you omit /a, dir displays the names of all files except hidden and system files. 
If you use /a without specifying Attributes, dir displays the names of all files, including hidden and system files.
The following list describes each of the values that you can use for Attributes. Using a colon (:) is optional. Use any combination of these values, and do not separate the values with spaces.

D : Directories.
R : Read-only files.
H : Hidden files.
A : Files marked ready for archiving.
S : System files.
I : Non-indexed files.
L : Reparse points.
- : Prefix meaning "not".

For example, the option "/A:R-A" would match only files whose attributes (/A:) are read-only (R) and not (-) ready to be archived (A).
   
   SORT

/O:SortOrder	
Sort the list of files by SortOrder, a series of letters representing sort criteria.
sort1. Sort is a term used to describe the process of organizing data in a particular order allowing for information to be found easier.
 For example, names and contact information may be sorted in alphabetical order to allow the person looking for a name to see if it is available.
Sorts the output according to SortOrder, which can be any combination of the following values:
n By name (alphabetical)
e By extension (alphabetical)
g Group directories first
s By size (smallest first)
d By date/time (oldest first)
- Prefix to reverse order
Note: Using a colon is optional. Multiple values are processed in the order in which you list them. Do not separate multiple values with spaces.
If SortOrder is not specified, dir /o lists the directories in alphabetic order, followed by the files, which are also sorted in alphabetic order.
