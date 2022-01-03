# How can I move to another directory?
Just as you can move around in a file browser by double-clicking on folders, you can move around in the filesystem using the command cd (which stands for "change directory").

If you type cd seasonal and then type `pwd`, the shell will tell you that you are now in `/home/repl/seasonal`. If you then run ls on its own, it shows you the contents of `/home/repl/seasonal`, because that's where you are. If you want to get back to your home directory `/home/repl`, you can use the command `cd /home/repl`.


# How can I move up a directory?
The parent of a directory is the directory above it. For example, `/home` is the parent of `/home/repl`, and `/home/repl `is the parent of `/home/repl/seasonal`. You can always give the absolute path of your parent directory to commands like `cd` and `ls`. More often, though, you will take advantage of the fact that the special path `..` (two dots with no spaces) means "the directory above the one I'm currently in". If you are in `/home/repl/seasonal`, then `cd ..` moves you up to `/home/repl`. If you use `cd ..` once again, it puts you in `/home`. One more `cd ..` puts you in the root directory `/`, which is the very top of the filesystem. (Remember to put a space between `cd` and `..` - it is a command and a path, not a single four-letter command.)

A single dot on its own, `.`, always means "the current directory", so ls on its own and `ls .` do the same thing, while `cd .` has no effect (because it moves you into the directory you're currently in).

One final special path is ~ (the tilde character), which means "your home directory", such as `/home/repl`. No matter where you are, `ls ~` will always list the contents of your home directory, and `cd ~` will always take you home.


# How can I copy files?
You will often want to copy files, move them into other directories to organize them, or rename them. One command to do this is `cp`, which is short for "copy". If `original.txt` is an existing file, then:

`cp original.txt duplicate.txt`  
creates a copy of `original.txt` called `duplicate.txt`. If there already was a file called `duplicate.txt`, it is overwritten. If the last parameter to `cp` is an existing directory, then a command like:

`cp seasonal/autumn.csv seasonal/winter.csv backup`  
copies all of the files into that directory.


# How can I move a file?
While `cp` copies a file, `mv` moves it from one directory to another, just as if you had dragged it in a graphical file browser. It handles its parameters the same way as `cp`, so the command:

`mv autumn.csv winter.csv ..`  
moves the files `autumn.csv` and `winter.csv` from the current working directory up one level to its parent directory (because `..` always refers to the directory above your current location).


# How can I rename files?
`mv` can also be used to rename files. If you run:

`mv course.txt old-course.txt`  
then the file `course.txt` in the current working directory is "moved" to the file `old-course.txt`. This is different from the way file browsers work, but is often handy.

One warning: just like `cp`, `mv` will overwrite existing files. If, for example, you already have a file called `old-course.txt`, then the command shown above will replace it with whatever is in `course.txt`.


# How can I delete files?
We can copy files and move them around; to delete them, we use `rm`, which stands for "remove". As with `cp` and `mv`, you can give `rm` the names of as many files as you'd like, so:

`rm thesis.txt backup/thesis-2017-08.txt`  
removes both `thesis.txt` and `backup/thesis-2017-08.txt`

`rm` does exactly what its name says, and it does it right away: unlike graphical file browsers, the shell doesn't have a trash can, so when you type the command above, your thesis is gone for good.


# How can I create and delete directories?
`mv` treats directories the same way it treats files: if you are in your home directory and run `mv` seasonal by-season, for example, mv changes the name of the seasonal directory to by-season. However, `rm` works differently.

If you try to `rm` a directory, the shell prints an error message telling you it can't do that, primarily to stop you from accidentally deleting an entire directory full of work. Instead, you can use a separate command called `rmdir`. For added safety, it only works when the directory is empty, so you must delete the files in a directory before you delete the directory. (Experienced users can use the `-r` option to rm to get the same effect)


# How can I view a file's contents?
Before you rename or delete files, you may want to have a look at their contents. The simplest way to do this is with `cat`, which just prints the contents of files onto the screen. (Its name is short for "concatenate", meaning "to link things together", since it will print all the files whose names you give it, one after the other.)

`cat agarwal.txt`  

`name: Agarwal, Jasmine`  
`position: RCT2`  
`start: 2017-04-01`  
`benefits: full`  


# How can I list everything below a directory?
In order to see everything underneath a directory, no matter how deeply nested it is, you can give ls the flag `-R` (which means "recursive"). If you use `ls -R` in your home directory

# How can I select columns from a file?
head and tail let you select rows from a text file. If you want to select columns, you can use the command cut. It has several options (use man cut to explore them), but the most common is something like:

`cut -f 2-5,8 -d , values.csv`

which means "select columns 2 through 5 and columns 8, using comma as the separator". `cut` uses `-f` (meaning "fields") to specify columns and `-d`(meaning "delimiter") to specify the separator. You need to specify the latter because some files may use spaces, tabs, or colons to separate columns.

# What can't cut do?
`cut` is a simple-minded command. In particular, it doesn't understand quoted strings. If, for example, your file is:

`Name,Age`  
`"Johel,Ranjit",28`  
`"Sharma,Rupinder",26`  

then:  

`cut -f 2 -d , everyone.csv`  

will produce:  

`Age`  
`Ranjit"`  
`Rupinder"`  

rather than everyone's age, because it will think the comma between last and first names is a column separator.


# How can I view a file's contents piece by piece?
You can use `cat` to print large files and then scroll through the output, but it is usually more convenient to page the output. The original command for doing this was called more, but it has been superseded by a more powerful command called less. (This kind of naming is what passes for humor in the Unix world.) When you less a file, one page is displayed at a time; you can press spacebar to page down or type q to quit.

If you give less the names of several files, you can type `:n` (colon and a lower-case 'n') to move to the next file, :p to go back to the previous one, or `:q` to quit.

Note: If you view solutions to exercises that use less, you will see an extra command at the end that turns paging off so that we can test your solutions efficiently.


# How can I control what commands do?
You won't always want to look at the first 10 lines of a file, so the shell lets you change head's behavior by giving it a command-line flag (or just "flag" for short). If you run the command:

`head -n 3 seasonal/summer.csv`  
`head` will only display the first three lines of the file. If you run `head -n 100`, it will display the first 100 (assuming there are that many), and so on.

A flag's name usually indicates its purpose (for example, `-n` is meant to signal "number of lines"). Command flags don't have to be a - followed by a single letter, but it's a widely-used convention.

Note: it's considered good style to put all flags before any filenames, so in this course, we only accept answers that do that.


# How can I select lines containing specific values?
`head` and `tail `select rows, `cut` selects columns, and `grep` selects lines according to what they contain. In its simplest form, `grep` takes a piece of text followed by one or more filenames and prints all of the lines in those files that contain that text. For example, `grep bicuspid seasonal/winter.csv` prints lines from winter.csv that contain "bicuspid".

`grep` can search for patterns as well; we will explore those in the next course. What's more important right now is some of grep's more common flags:

`-c: print a count of matching lines rather than the lines themselves`  
`-h: do not print the names of files when searching multiple files`  
`-i: ignore case (e.g., treat "Regression" and "regression" as matches)`  
`-l: print the names of files that contain matches, not the matches`  
`-n: print line numbers for matching lines`  
`-v: invert the match, i.e., only show lines that don't match`  

# How can I repeat commands?
One of the biggest advantages of using the shell is that it makes it easy for you to do things over again. If you run some commands, you can then press the up-arrow key to cycle back through them. You can also use the left and right arrow keys and the delete key to edit them. Pressing return will then run the modified command.

Even better, history will print a list of commands you have run recently. Each one is preceded by a serial number to make it easy to re-run particular commands: just type `!55` to re-run the 55th command in your history (if you have that many). You can also re-run a command by typing an exclamation mark followed by the command's name, such as `!head` or `!cut`, which will re-run the most recent use of that command.

# What's a better way to combine commands?
Using redirection to combine commands has two drawbacks:

It leaves a lot of intermediate files lying around (like top.csv).
The commands to produce your final result are scattered across several lines of history.
The shell provides another tool that solves both of these problems at once called a pipe. Once again, start by running head:

`head -n 5 seasonal/summer.csv`  
Instead of sending head's output to a file, add a vertical bar and the tail command without a filename:

`head -n 5 seasonal/summer.csv | tail -n 3`  
The pipe symbol tells the shell to use the output of the command on the left as the input to the command on the right.

# How can I combine many commands?
You can chain any number of commands together. For example, this command:

`cut -d , -f 1 seasonal/spring.csv | grep -v Date | head -n 10`  
will:

select the first column from the spring data;  
remove the header line containing the word "Date"; and  
select the first 10 lines of actual data.

# How can I count the records in a file?
The command `wc` (short for "word count") prints the number of characters, words, and lines in a file. You can make it print only one of these using `-c`, `-w`, or `-l` respectively.


# How can I specify many files at once?
Most shell commands will work on multiple files if you give them multiple filenames. For example, you can get the first column from all of the seasonal data files at once like this:

`cut -d , -f 1 seasonal/winter.csv seasonal/spring.csv seasonal/summer.csv seasonal/autumn.csv`  
But typing the names of many files over and over is a bad idea: it wastes time, and sooner or later you will either leave a file out or repeat a file's name. To make your life better, the shell allows you to use wildcards to specify a list of files with a single expression. The most common wildcard is `*`, which means "match zero or more characters". Using it, we can shorten the cut command above to this:

> `cut -d , -f 1 seasonal/*`  
or:  
> `cut -d , -f 1 seasonal/*.csv`

### The shell has other wildcards as well, though they are less commonly used:

`?` matches a single character, so `201?.txt` will match `2017.txt` or `2018.txt`, but not `2017-01.txt`.
`[...]` matches any one of the characters inside the square brackets, so `201[78].txt` matches `2017.txt` or `2018.txt`, but not `2016.txt`.
`{...}` matches any of the comma-separated patterns inside the curly brackets, so `{*.txt, *.csv}` matches any file whose name ends with `.txt` or `.csv`, but not files whose names end with `.pdf`.

# How can I sort lines of text?
As its name suggests, `sort` puts data in order. By default it does this in ascending alphabetical order, but the flags `-n` and `-r` can be used to sort numerically and reverse the order of its output, while `-b` tells it to ignore leading blanks and `-f` tells it to fold case (i.e., be case-insensitive). Pipelines often use `grep` to get rid of unwanted records and then sort to put the remaining records in order.

# How can I remove duplicate lines?
Another command that is often used with `sort` is `uniq`, whose job is to remove duplicated lines. More specifically, it removes _adjacent_ duplicated lines. If a file contains:

> `2017-07-03`
> `2017-07-03`
> `2017-08-03`
> `2017-08-03`  

then uniq will produce:

> `2017-07-03`
> `2017-08-03`

but if it contains:

> `2017-07-03`
> `2017-08-03`
> `2017-07-03`
> `2017-08-03`

then `uniq` will print all four lines. The reason is that `uniq` is built to work with very large files. In order to remove non-adjacent lines from a file, it would have to keep the whole file in memory (or at least, all the unique lines seen so far). By only removing adjacent duplicates, it only has to keep the most recent unique line in memory.

# How else does the shell store information?
The other kind of variable is called a shell variable, which is like a local variable in a programming language.

To create a shell variable, you simply assign a value to a name:
> `training=seasonal/summer.csv`  
without any spaces before or after the = sign.

# How can I repeat a command many times?
Shell variables are also used in loops, which repeat commands many times. If we run this command:

> `for filetype in gif jpg png; do echo $filetype; done`  
it produces:  
> `gif`  
> `jpg`  
> `png`    
Notice these things about the loop:

The structure is `for …variable… in …list… ; do …body… ; done`
The list of things the loop is to process (in our case, the words `gif, jpg, and png`).
The variable that keeps track of which thing the loop is currently processing (in our case, `filetype`).
The body of the loop that does the processing (in our case, echo $filetype).
Notice that the body uses `$filetype` to get the variable's value instead of just filetype, just like it does with any other shell variable. Also notice where the semi-colons go: the first one comes between the list and the keyword `do`, and the second comes between the body and the keyword `done`.

# How can I repeat a command once for each file?
You can always type in the names of the files you want to process when writing the loop, but it's usually better to use wildcards. Try running this loop in the console:

`for filename in seasonal/*.csv; do echo $filename; done`    
It prints:

> `seasonal/autumn.csv`  
> `seasonal/spring.csv`  
> `seasonal/summer.csv`  
> `seasonal/winter.csv` 
 
because the shell expands `seasonal/*.csv` to be a list of four filenames before it runs the loop.

# How can I do many things in a single loop?
The loops you have seen so far all have a single command or pipeline in their body, but a loop can contain any number of commands. To tell the shell where one ends and the next begins, you must separate them with semi-colons:

`for f in seasonal/*.csv; do echo $f; head -n 2 $f | tail -n 1; done`  

> `seasonal/autumn.csv`  
> `2017-01-05,canine`  
> `seasonal/spring.csv`  
> `2017-01-25,wisdom`  
> `seasonal/summer.csv`  
> `2017-01-11,canine`  
> `seasonal/winter.csv`  
> `2017-01-03,bicuspid`  

# How can I edit a file?
Unix has a bewildering variety of text editors. For this course, we will use a simple one called Nano. If you type nano filename, it will open filename for editing (or create it if it doesn't already exist). You can move around with the arrow keys, delete characters using backspace, and do other operations with control-key combinations:

> `Ctrl + K`: delete a line.  
> `Ctrl + U`: un-delete a line.  
> `Ctrl + O`: save the file ('O' stands for 'output'). You will also need to press Enter to confirm the filename!  
> `Ctrl + X`: exit the editor.  

# How can I record what I just did?
When you are doing a complex analysis, you will often want to keep a record of the commands you used. You can do this with the tools you have already seen:
  
> 1. Run history.  
> 2. Pipe its output to tail -n 10 (or however many recent steps you want to save).  
> 3. Redirect that to a file called something like figure-5.history.  

This is better than writing things down in a lab notebook because it is guaranteed not to miss any steps. It also illustrates the central idea of the shell: simple tools that produce and consume lines of text can be combined in a wide variety of ways to solve a broad range of problems.

# How can I save commands to re-run later?
You have been using the shell interactively so far. But since the commands you type in are just text, you can store them in files for the shell to run over and over again. To start exploring this powerful capability, put the following command in a file called `headers.sh`:

> `head -n 1 seasonal/*.csv`  

This command selects the first row from each of the CSV files in the seasonal directory. Once you have created this file, you can run it by typing:

> `bash headers.sh`  

This tells the shell (which is just a program called bash) to run the commands contained in the file `headers.sh`, which produces the same output as running the commands directly.


# How can I re-use pipes?
A file full of shell commands is called a *shell script, or sometimes just a "script" for short. Scripts don't have to have names ending in `.sh`, but this lesson will use that convention to help you keep track of which files are scripts.

Scripts can also contain pipes. For example, if all-dates.sh contains this line:

> `cut -d , -f 1 seasonal/*.csv | grep -v Date | sort | uniq`

then:

> `bash all-dates.sh > dates.out`

will extract the unique dates from the seasonal data files and save them in `dates.out`.

# How can I pass filenames to scripts?
A script that processes specific files is useful as a record of what you did, but one that allows you to process any files you want is more useful. To support this, you can use the special expression `$@` (dollar sign immediately followed by at-sign) to mean "all of the command-line parameters given to the script".

For example, if `unique-lines.sh` contains `sort $@ | uniq`, when you run:
 
> `bash unique-lines.sh seasonal/summer.csv`  

the shell replaces `$@` with `seasonal/summer.csv` and processes one file. If you run this:

> `bash unique-lines.sh seasonal/summer.csv seasonal/autumn.csv`

it processes two data files, and so on. 

# How can I process a single argument?
As well as `$@`, the shell lets you use `$1`, `$2`, and so on to refer to specific command-line parameters. You can use this to write commands that feel simpler or more natural than the shell's. For example, you can create a script called `column.sh` that selects a single column from a CSV file when the user provides the filename as the first parameter and the column as the second:

`cut -d , -f $2 $1`

and then run it using:

`bash column.sh seasonal/autumn.csv 1`

Notice how the script uses the two parameters in reverse order.


# How can I write loops in a shell script?
Shell scripts can also contain loops. You can write them using semi-colons, or split them across lines without semi-colons to make them more readable:

`# Print the first and last data records of each file.`  
`for filename in $@`  
`do`  
    `head -n 2 $filename | tail -n 1`  
    `tail -n 1 $filename`  
`done`  

(You don't have to indent the commands inside the loop, but doing so makes things clearer.)

# What happens when I don't provide filenames?
A common mistake in shell scripts (and interactive commands) is to put filenames in the wrong place. If you type:

`tail -n 3`

then since `tail` hasn't been given any filenames, it waits to read input from your keyboard. This means that if you type:

`head -n 5 | tail -n 3 somefile.txt`

then tail goes ahead and prints the last three lines of somefile.txt, but `head` waits forever for keyboard input, since it wasn't given a filename and there isn't anything ahead of it in the pipeline.