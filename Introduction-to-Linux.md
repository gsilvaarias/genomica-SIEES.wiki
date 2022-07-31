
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
- Make a directory `mkdir`

Make a new directory in your home directory called NGScourse
```bash
mkdir NGScourse
```
Check if it is in your home directory
```bash
ls
```

- remove directory `rmdir `

Remove the directory NGScourse
```bash
rmdir NGScourse
```
Check if it worked:
```bash
ls
```

### Adding new files

- change file timestamps `touch `<br>
(Update the access and modification times of each FILE to the current time)

Create the file new_test.txt
```bash
touch new_test.txt
```

Check if it worked:
```bash
ls
```

- Vi, a programmer's text editor - `vi`

Create the file new_test2.txt
```
vi new_test2.txt
```

[[https://github.com/gsilvaarias/genomica-SIEES/blob/main/images/Picture1.png|vi1]]

Change to editor mode
Press `i` (insert) and add text

[[https://github.com/gsilvaarias/genomica-SIEES/blob/main/images/Picture2.png|vi2]]

Save changes and exit the editor mode
Press `esc` key
Type `:wq`
> (w – white) or save<br>
> (q – quit)

[[https://github.com/gsilvaarias/genomica-SIEES/blob/main/images/Picture3.png|vi3]]

Check if it worked:
```bash
ls
```

### Naming folders and files
**Reserved characters and words**

It is not possible to create a file and directory entries with the same name in a single directory.

[[https://github.com/gsilvaarias/genomica-SIEES/blob/main/images/Picture4.png|vi4]]
Source: [Wikipedia](https://en.wikipedia.org/wiki/File_name)

Avoid commands names (e.g. cat, ls ...)<br>
Avoid space


### Display and merge files

- Concatenate files and print on the standard output  `cat`
	
Using cat to check file content. Check the content of your file new_test2.txt
```bash
cat new_test2.txt
```

- Using cat to merge(or concatenate) files and redirect the output to a new file
Go to the `example1` folder and type:
```bash
cd example1
cat seq1.fasta # (you will see a sequence file in fasta format)
```
Now create the file `all_sequences.fasta` that contains all data of all files in the folder:
```bash
cat *.fasta > all_sequences.fasta
```
`*` is a quantifier that matches all files with the specified characters.

Check the new file 
```bash
cat all_sequences.fasta
```

- Try another command with cat
**Match **only files ending with `1.fasta`
```bash
cat *1.fasta > few_sequences.fasta
```

**Appending **more data from different files to `few_sequences.fasta`
```bash
cat *2.seq >> few_sequences.fasta
```

> Use `>>` to append at the end of the file

Check the content of your file `few_sequences.fasta`
```bash
cat few_sequences.fasta
```

### Displaying huge files
Show contents of a file, page by page with `less`
	
Check the content of the file `all_sequences.fasta` you already created
```bash
less all_sequences.fasta
```
Controls in `less`		
> **space **– next page
> **b **– back page
> type **/seq86** – search for text `seq86`
> **q** - quit

### Copying files
- Copy with `cp`

Copying files in the same directory:

Return to the home directory
```bash
cd
cp new_test2.txt new_test2_copy.txt
```

Copying files in different directories (keeping the original filename)
```bash
mkdir bk
cp new_test2.txt  bk/
```

Copying all files in a directory
```bash
cp example1/*.fasta  bk/
```
Check if it worked:
```bash
ls bk/
```

### Moving files
move (rename) files with `mv`. Like ‘cut and paste’ (much faster than cp)
> But be careful!!! Command interruption can lead to data loss

Rename the `sequences.fasta` file
```bash
mv example1/all_sequences.fasta  my_seq.fas
```

Make a directory called `old_data` and move all fasta files into it
```bash
mkdir old_data
mv example1/*.fasta  old_data/
```
Check if it worked
```bash
ls example1/
ls old_data/
```
### Extracting specific rows from a file
Search for string in a file and show matching lines with `grep`

Go to the `example2` folder and explore the file `data_set.csv`
```bash
cd ~/example2
less data_set.csv
```

Let’s make a file that only contains information about the species _Solanum pennellii_
```bash
grep "pennellii" data_set.csv 
grep "pennellii" data_set.csv > S_pennellii_data.csv
```

How many records for _Solanum pennellii_ do we have?
```bash
grep -c "pennellii" data_set.csv
```

Let's make a new file exclude all _Solanum pennellii_ records
```bash
grep -v "pennellii" data_set.csv > data_set_wo_Spenn.csv
```

### Extracting lines

`head` – shows the first lines of a file
```bash
head -n 5 data_set.csv # returns the first 5 lines 
```

`tail` – shows the last lines of a file
```bash
tail -n 10 data_set.csv
```

`cut` – show columns of a file
```bash
cut –f1,3 data_set.csv # returns columns 1 and 3 delimited by tabs (default)
```
```bash
cut -d " " -f 1,3 data_set.csv #(delimited by space)
```

### Shortcuts

`Up` and `Down` arrow buttons: moves back and forward through your previous command history.

`Right` and `Left` arrow buttons: to move along your command line

`TAB` key: auto-complete files, directories and command names

`Ctrl + c` – terminate (kill) a running process
`Ctrl + l` – clear the screen
Ending your session: type `exit`

`man program_name` – display information about the program 
For example
```bash
man grep
```




