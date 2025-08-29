# Linux-Commands


## Aim:

To study the execution of various Linux operating system commands.

## Linux:

Linux is an open-source operating system. The kernel is the heart of Linux OS which
 
helps the communication between hardware and software. The main advantage of Linux was that programmers can use Linux kernel to design their own custom OS.

Linux Commands:
All basic and advanced tasks can be done by executing commands. The commands are executed on Linux terminal. Linux commands are case sensitive.


## Commands:

### 1)	ls Command

The ls command is used to display a list of content of a directory.

 Syntax: ls

<img width="1021" height="114" alt="1" src="https://github.com/user-attachments/assets/b25e7ab3-fdab-4718-842c-274d7b7129ae" />


### 2)	pwd Command

The pwd command is used to display the location of the current working directory.

Syntax: pwd

<img width="205" height="60" alt="2" src="https://github.com/user-attachments/assets/7b83c37b-ffd4-4ea0-9a85-d690b60b3664" />


 
### 3)	mkdir Command

The mkdir command is used to create a new directory under any directory.

Syntax: mkdir <directory name>

<img width="583" height="129" alt="3" src="https://github.com/user-attachments/assets/e4ef1dee-5855-43b0-a619-bbccd2405d04" />


### 4)	rmdir Command

The rmdir command is used to delete a directory.

Syntax: rmdir <directory name>

<img width="581" height="125" alt="4" src="https://github.com/user-attachments/assets/f84462af-afd8-45b7-a05f-5ce03447e8c1" />


### 5)	cd Command

The cd command is used to change the current directory.

Syntax: cd <directory name>

<img width="231" height="144" alt="5" src="https://github.com/user-attachments/assets/91975e72-d62f-49d1-9791-ca1bb2707b7e" />


### 6)	cat Command

The cat command is a multi-purpose utility in the Linux system. It can be used to create a file, display content of the file, copy the content of one file to another file, and more.

Syntax: cat [OPTION]... [FILE]..

<img width="248" height="77" alt="image" src="https://github.com/user-attachments/assets/d75ef4cf-c762-475a-b0cf-078bb95a694e" />

 
### 7)	cp Command

The cp command is used to copy a file or directory.

Syntax: cp <existing file name> <new file name>

<img width="709" height="192" alt="image" src="https://github.com/user-attachments/assets/aa4046fd-d3a6-461e-b129-4290a5d80b8b" />



### 8)	su Command

The su command provides administrative access to another user. In other words, it allows access of the Linux shell to another user.

Syntax: su <user name>

<img width="223" height="99" alt="9" src="https://github.com/user-attachments/assets/f72d8f3b-811c-4f81-9626-44780f0b01c8" />


### 9)	mv Command

The mv command is used to move a file or a directory form one location to another location.

Syntax: mv <file name> <directory path>

<img width="663" height="362" alt="10" src="https://github.com/user-attachments/assets/82815e43-a404-4051-a711-0b938e2a712a" />


 
## 10)	rename Command

The rename command is used to rename files. It is useful for renaming a large group of files.

Syntax: rename 's/old-name/new-name/' files

<img width="308" height="227" alt="11" src="https://github.com/user-attachments/assets/f3fb669f-ed0e-42ef-afda-5412212b577a" />



### 11)	head Command

The head command is used to display the content of a file. It displays the first 10 lines of a file.

Syntax: head <file name>

<img width="328" height="445" alt="image" src="https://github.com/user-attachments/assets/d1a4148e-4cec-4ee4-a9a8-7f5d0cf9de6e" />


### 12)	tail Command

The tail command is similar to the head command. The difference between both commands is that it displays the last ten lines of the file content. It is useful for reading the error message.

Syntax: tail <file name>

<img width="305" height="209" alt="13" src="https://github.com/user-attachments/assets/57357f6b-730e-4c38-ae15-25831259b388" />

 
### 13)	id Command

The id command is used to display the user ID (UID) and group ID (GID).

Syntax: id

<img width="924" height="97" alt="14" src="https://github.com/user-attachments/assets/9224a729-0fcf-4b4a-98ab-ca9307cf69a4" />


### 14)	grep Command

The grep is the most powerful and used filter in a Linux system. The 'grep' stands for "global regular expression print." It is useful for searching the content from a file. Generally, it is used with the pipe.

Syntax: command | grep <search word>

<img width="303" height="69" alt="15" src="https://github.com/user-attachments/assets/c4846a29-3149-43d9-ad80-31584d1682e5" />


### 15)	tr Command

The tr command is used to translate the file content like from lower case to upper case.

Syntax: command | tr <'old'> <'new'>

<img width="311" height="438" alt="16" src="https://github.com/user-attachments/assets/a5851b55-1000-499b-b140-2165237e3431" />


### 16)	chmod Command

The chmod command is used to change the access mode of a file (i.e., read, write or execute)

Syntax: chmod<options><permissions><file_name>

<img width="392" height="114" alt="17" src="https://github.com/user-attachments/assets/18fefa74-14bd-44ae-ac4b-331bf3146d1b" />


### 17)	tar Command

The tar command is used for creating Archieve and extracting the archieve files.

Syntax: tar[options][archieve-file] [file to be archieved]

 $tar xvzf file.tar *.c

<img width="498" height="204" alt="18" src="https://github.com/user-attachments/assets/66b1a555-b2ff-4df4-b785-4d8bb29d28bf" />

 
### 18)	chown Command

The chown command is used to change ownership.

Syntax: chown owner_name file_name

<img width="370" height="130" alt="19" src="https://github.com/user-attachments/assets/406817aa-ece9-4c46-b64e-7b9eef969860" />


### 19)	make Command

The make command is used for building and maintaining group of program.

Syntax: make [-f makefile][options]…….[targets]….

<img width="302" height="244" alt="20" src="https://github.com/user-attachments/assets/2ecd0032-b4ea-454f-9a8e-6cff5e2d35a7" />


### 20)	ifconfig Command

The ifconfig command is used to configure kernel-resident network interface.

Syntax: ifconfig[options][interface]

<img width="702" height="91" alt="image" src="https://github.com/user-attachments/assets/4b96b00b-4b91-473b-8260-52897567ab2f" />

### 21)	chmod 777 Command

The chmod 777 command gives read, write and execute permission to the owner, group and public.

Syntax: chmod 777 file_name

 $chmod -R 777 /path/to/file/or/folder

<img width="370" height="110" alt="22" src="https://github.com/user-attachments/assets/9fb58577-5902-41f4-8894-dafd3bc9af5a" />


### 22)	host Command

The host command is used to display the IP address for a given domain name and vice versa. It performs the DNS lookups for the DNS Query.

Syntax: host <domain name> or <ip address>

<img width="445" height="126" alt="23" src="https://github.com/user-attachments/assets/7ce59e68-29cc-43c9-9bdd-cb0245eb83f0" />

### 23)	gzip Command

The gzip command is used to truncate the file size. It is a compressing tool. It replaces the original file by the compressed file having '.gz' extension.

Syntax: gzip <file1> <file2> <file3>..

<img width="358" height="176" alt="24" src="https://github.com/user-attachments/assets/8054a396-3779-4f86-afd4-adedd9827870" />

### 24)	sort Command

The sort command is used to sort files in alphabetical order.

Syntax:sort <file name>

<img width="308" height="444" alt="25" src="https://github.com/user-attachments/assets/28017a70-550b-442a-87f5-4644b1d90099" />

### 25)	cal Command

The cal command is used to display the current month's calendar with the current date highlighted.

Syntax: cal

<img width="323" height="188" alt="26" src="https://github.com/user-attachments/assets/fc5c96c0-3287-47ec-a6e0-0872d551b305" />


## Result:

Thus, the execution of various Linux commands is executed successfully using Ubuntu OS.
