
## Exploring the shell
### Where am I?
current directory – working directory

```bash
pwd # "print working directory”
#Returns the absolute path of the directory you are currently located in.
```

### What are here?
```bash
ls # “list”
#Tell you all directories and files in your current directory.

#Optional flags:
ls – l # output information in long-form
ls –a # lists all files, including hidden files
```

### How to move around?
```bash
cd # “change directory”
# move to any directory
	
## cd path (absolute or relative)
## ./ (or just .) means current directory
## ../ means parent directory (upward in the hierarchy or ‘backwards’)
## “/” before the path name will look for the file in the root directory
	
### CASE SENSITIVE!!!
```

- Go to the top-level directory (root):
```bash	
cd /
```

- List the content of the folder:
```bash
ls
```
All files, devices, directories, or applications are located under this directory.<br>
> bin      data  home   localscratch  mnt   root  srv  usr<br>
> boot     dev   lib    lost+found    opt   run   sys  var<br>
> cluster  etc   lib64  media   proc  sbin  tmp


- Go back to your HOME directory:

Tip:<br>
No matter where you are on the system, for referring to your home directory, just type?
```
cd
cd $HOME
cd ~ # (“tilde”)
```

### Adding and removing directories
- Make a directory
```bash
mkdir #  
```
Make a new directory in your home directory called NGScourse
```
mkdir NGScourse
```
Check if it is in your home directory
```bash
ls
```

- remove directory
```bash
rmdir 
```

Remove the directory NGScourse
```bash
rmdir NGScourse
```
Check if it worked:
```bash
ls
```

### Adding new files

- change file timestamps
```
touch # (Update the access and modification times of each FILE to the current time)
```

Create the file new_test.txt
```
touch new_test.txt
```

Check if it worked:
```
ls
```

- Vi, a programmer's text editor
```
vi
```
- Create the file new_test2.txt
```
vi new_test2.txt
```

[[https://github.com/gsilvaarias/genomica-SIEES/blob/main/images/Picture1.png|vi1]]

- Change to editor mode

> Press “i” (insert) and add text
[[https://github.com/gsilvaarias/genomica-SIEES/blob/main/images/Picture2.png|vi2]]

- Exit the editor mode

Press “esc” key
Type “:wq”
	 (w – white) or save
	(q – quit)

-Check if it worked:
```bash
ls
```







