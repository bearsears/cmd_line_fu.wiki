Welcome to the cmd_line_fu wiki!

# Introduction
This project is completed by Steven Suh and Young Lee for ACIT 4421. We compiled commands we found impressive from the commandlinefu website and put them on github. 

# What commandlinufu.com is 
It is an website that hosts creative ways that people use command line to solve a problem.

On the top right there are four options 
* Latest
* All time greats
* Hot this month
* The wicked
* Random

Feel free to browse around this very nerdy website.

You will find a trivial and time (life) saving command

That will change your life :p 

# Steven's Commands

# Young's Commands
## awk

    process and manipulate data and produce formatted reports

**Remove duplicate entries in a file without sorting.**

    awk '!x[$0]++' <file>

   - Finds duplicates in a file without soring, which reorders the contents
   - awk will not reorder the content, and still finds and removes duplicates which can be redirected into another file

## tar

    write files to or retrieve files from an archive storage</p>

**Simple tar command**

    tar -cvzf file.tar.gz path

    - Simple command to a tar path

## kali

**Make Kali Linux look less suspicious by making the desktop look more like a Windows machine**

    kali-undercover

    - To revert back to Kali's original desktop, redo the same command with no options

## netstat

    generates displays that show network status and protocol statistics

**Show tcp connections sorted by Host / Most connections**

    netstat -ntu|awk '{print $5}'|cut -d: -f1 -s|sort|uniq -c|sort -nk1 -r

## mkdir

    make directory

**Apply a command on files with different names**

    mkdir -p -v /home/user/tmp/{dir1,anotherdir,similardir}

# Conclusion