# Comand line 
There are many different commands available in the command line, each of which is a small program that executes and often manipulates the filesystem or the operating system. Many of the common commands that we will look at moving and copying files, managing ownership of files, and checking your system's resources. 

Download this zip file and open this to a command line. 
mac and linux: Terminal 
<details>
<summary>If you are on Windows</summary>
wsl follow this link.  ??File system access??(maybe yuse wget)
</details>

Broken Command examples

``echo "Hello``


## File system (observing)
* What files are in my folder `ls`. This program has lots of useful command-line arguments try `man ls` to see them all. one useful one is `ls -alh` The `a` means show me all files present including hidden files,`l` outputs them as a list, and `h` converts the file size from bytes to a **h**uman readable format like 15GB or 600MB.
* Read a file `cat`
*  Read the top of a file `head`
*  Read the bottom of a file `tail` (A neat trick here is using the `-f` command-line argument. It will keep showing changes to the file as its being written to it. Great for looking at log-files of running programs. 
* 

## File system (manipulating)


## File system (advanced)
download a file ``wget``
verify the source ``sha256``
run the code ``./``
It doesn't work, try changing permissions , read a file that you don't have permissions for.. what is the number system means: 777 you helper in need and something you should neverdo!!!   chmod on a downloaded file?? 




## Operating system resources
CPU load(Find the runaway thread). python starting a thread 
python example streaming vs. loading a file completely (performance example) 
